# Architecture overview

> Human-maintained. AI agents: read only.

## Purpose

Bale userbot adapter (Shape C) for PlayTalk's **shared company Bale account**.
Runs on the staging VPS `5.42.223.209` as `bale-platform.service`.

Whether `nexa-backend` also runs on this host is unconfirmed. Dify moves to the
new `playtalk-stage` server (`5.57.39.179`) when it activates; the adapter stays
on the staging VPS until Erfan decides otherwise.

## VPS layout

```
/opt/bale-adapter/
├── .session/session.bale      # aiobale session (0600) — never in git
├── data/support_inbox.sqlite  # per-agent inbox cache — never in git
├── venv/
├── bale_platform/             # adapter + CLI modules
├── kb/learn.py                # structured fact extraction
├── scripts/support_cli.py     # AI-facing CLI
├── scripts/login.py           # one-time OTP login (console only)
└── .env                       # BALE_* paths
```

## Local dev layout

Same structure under the git clone; `venv/` managed by `uv` via `pyproject.toml`.

## Key processes

| Process | Entry | Role |
|---------|-------|------|
| Listener | `python -m bale_platform.runner` | Real-time observe + store |
| Support CLI | `python scripts/support_cli.py` | Agent-driven inbox/send/analyze |
| Login | `python scripts/login.py` | Human-only OTP |
