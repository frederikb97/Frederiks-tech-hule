# Jarvis ↔ Claude Code Bridge — Implementation Plan

Phone call → ElevenLabs agent (Jarvis) → webhook tool → **bridge on the Raspberry Pi** → headless Claude Code → result back to Jarvis.

## 1. Goal

Let me phone my DIDWW number, talk to Jarvis, and have real work (code changes, server checks, file tasks) done by Claude Code running headless on my Pi — without the call stalling while Claude Code works.

## 2. Architecture

```
 Phone ──► DIDWW DID ──SIP/TCP──► ElevenLabs (Jarvis, fast LLM)
                                        │  server tools (HTTPS webhooks)
                                        ▼
                          Cloudflare Tunnel / Tailscale Funnel
                                        │
                                        ▼
                    Raspberry Pi ── bridge (FastAPI, 127.0.0.1:8787)
                                        │  job queue (SQLite, 1 worker)
                                        ▼
                         claude -p "<task>" --output-format json
                                   (in an allowlisted project folder)
```

Key idea: Jarvis stays conversational and fast; Claude Code runs **asynchronously**. The bridge returns a job ID immediately and Jarvis checks back or notifies later.

## 3. Components

| Component | Tech | Notes |
|---|---|---|
| Bridge API | Python 3.11+, FastAPI, Uvicorn | Binds to `127.0.0.1` only |
| Job store | SQLite (`/var/lib/jarvis-bridge/jobs.db`) | Survives reboots |
| Worker | asyncio background task | **One job at a time** (Pi resources, avoids file conflicts) |
| Claude Code | `claude` CLI, headless (`-p`) | Runs as the same Linux user that is logged in to Claude Code |
| Public ingress | Cloudflare Tunnel (`cloudflared`) — alt: Tailscale Funnel | No router port forwarding |
| Service mgmt | systemd units for bridge + tunnel | Auto-start on boot, restart on crash |
| Notifications (phase 2) | SMS / push / ElevenLabs outbound call | Tells me when a long job finishes |

## 4. API design

All endpoints require header `X-Bridge-Secret: <shared secret>` (set in the ElevenLabs tool config). Reject anything else with `401`.

### `POST /jobs` — start a task
Request:
```json
{ "task": "Fix the failing test in the api project", "project": "api", "caller_id": "+45..." }
```
Response (immediate):
```json
{ "job_id": "j_7f3a", "status": "queued", "position": 0, "message": "Started. I'll have it shortly." }
```

### `GET /jobs/{job_id}` — status / result
```json
{ "job_id": "j_7f3a", "status": "done", "summary": "Fixed the off-by-one in pagination; 42 tests pass.", "duration_s": 312 }
```
Statuses: `queued`, `running`, `done`, `failed`, `timeout`, `cancelled`.

### `GET /jobs?latest=1` — "how's my last job going?"
Lets Jarvis answer without remembering the ID.

### `POST /jobs/{job_id}/cancel`
Kills the Claude Code process.

### `GET /health`
For monitoring; no secret required, returns no data.

## 5. Running Claude Code

Worker command (per job):

```bash
cd /home/pi/projects/<project>
claude -p "<task + voice-summary instruction>" \
  --output-format json \
  --allowedTools "Read,Edit,Write,Grep,Glob,Bash(git status:*),Bash(git diff:*),Bash(npm test:*)" \
  --max-turns 40
```

- Append to every task: *"When finished, give a 1–3 sentence plain-language summary suitable for reading aloud on a phone call."*
- Parse the JSON `result` field → store as `summary`; keep full output in a log file per job.
- Timeout: 20 min (configurable). On timeout, kill process group → status `timeout`.
- Projects are an **allowlist** in config (`project name → absolute path`). Unknown project → reject.

## 6. ElevenLabs (Jarvis) configuration

1. **LLM**: switch from Qwen to a fast Claude model in the LLM dropdown.
2. **Server tools** (Agent → Tools → Add tool → Webhook):
   - `run_claude_code` → `POST https://<tunnel-host>/jobs`
     - params: `task` (string, required), `project` (enum of allowlisted projects)
     - header: `X-Bridge-Secret` (stored as a secret)
   - `check_claude_job` → `GET https://<tunnel-host>/jobs/{job_id}` (or `?latest=1`)
   - `cancel_claude_job` → `POST https://<tunnel-host>/jobs/{job_id}/cancel`
3. **System prompt additions** (also rename "Aura" → "Jarvis"):
   - Use `run_claude_code` for any task touching code, files or servers.
   - After starting a job, say it has started and offer to check back — never wait silently.
   - **Read the task back and get a spoken "yes" before running anything that deletes, deploys, pushes or sends.**
4. **Phone number settings**: enable *Allowed Numbers* → only my mobile number.

## 7. Security checklist

- [ ] Bridge listens on `127.0.0.1` only; tunnel is the sole entry point
- [ ] Shared secret header on every call; secret stored in `/etc/jarvis-bridge/env` (mode 600), never in git
- [ ] ElevenLabs *Allowed Numbers* restricted to my mobile
- [ ] Optional spoken PIN for risky actions (caller ID can be spoofed)
- [ ] Claude Code `--allowedTools` allowlist; no blanket `Bash`
- [ ] Project folder allowlist; bridge never accepts raw paths
- [ ] Dedicated Linux user for bridge + Claude Code, no sudo
- [ ] Rate limit: max N jobs/hour
- [ ] Log every request (time, caller, task, result) to `/var/log/jarvis-bridge/`
- [ ] Cloudflare Access / IP filtering on the tunnel host if possible

## 8. Deployment on the Pi

```
/opt/jarvis-bridge/
├── bridge/
│   ├── main.py          # FastAPI app + routes
│   ├── worker.py        # queue + claude subprocess runner
│   ├── db.py            # SQLite helpers
│   └── config.py        # loads env + projects.yaml
├── projects.yaml        # project allowlist
├── requirements.txt     # fastapi, uvicorn, pydantic, pyyaml
└── systemd/
    ├── jarvis-bridge.service
    └── cloudflared.service (or tailscale funnel)
```

Steps:
1. Create venv, install requirements.
2. Write `/etc/jarvis-bridge/env` (`BRIDGE_SECRET`, `JOB_TIMEOUT_S`, `MAX_JOBS_PER_HOUR`).
3. Install + enable `jarvis-bridge.service` (runs as the Claude Code user).
4. Set up Cloudflare Tunnel → `jarvis.<domain>` → `http://127.0.0.1:8787` (or `tailscale funnel 8787`).
5. Smoke test with `curl` from outside, then add tools in ElevenLabs.

## 9. Milestones

1. **MVP** — `POST /jobs`, `GET /jobs/{id}`, single worker, secret header, one project. Test via curl.
2. **Voice loop** — tunnel + ElevenLabs tools + prompt changes. Test a real call end to end.
3. **Hardening** — allowlists, rate limit, timeouts, cancel, logging, Allowed Numbers.
4. **Notifications** — SMS/push or outbound callback when a job finishes.
5. **Nice to have** — multiple projects by voice, "what did you change?" diff summaries, daily job report.

## 10. Prerequisites / open items

- [ ] DIDWW number verification approved (calls currently fail with "DID Blocked")
- [ ] Pi model confirmed (Pi 4/5, 64-bit OS recommended)
- [ ] Tunnel choice: Cloudflare (domain on Cloudflare) or Tailscale Funnel
- [ ] Claude Code logged in on the Pi and working headless (`claude -p "hello"`)
- [ ] Decide which projects Jarvis may touch
