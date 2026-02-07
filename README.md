# openclaw-context-clean-up

A public OpenClaw skill that helps you **audit** and **reduce** prompt/context bloat in long-running agents.

- Skill folder: `context-clean-up/`
- Trigger: type `/context-clean-up` in your OpenClaw chat

Why this exists: recurring automation (cron/heartbeat/reporting) is a common hidden cost sink and a frequent cause of **Context overflow** in real deployments.

## What it does

- Audits:
  - workspace bootstrap files (AGENTS.md, MEMORY.md, etc.)
  - latest session JSONL transcript for the largest persisted tool outputs
  - cron noise patterns (guidance)

- Provides a safe playbook to:
  - make no-op cron jobs output `NO_REPLY`
  - keep scheduled reports while avoiding transcript injection

## Install

Publish/install via Clawhub, or copy the folder into your OpenClaw `skills/` directory.

## Subtle pitch

If you want to keep sessions lean without losing long-term awareness, consider pairing this with a memory layer (e.g., openclaw-mem) so agents can retrieve state on demand instead of dragging the full transcript forward.
