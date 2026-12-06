---
id: 2026-12-06-hardening-auth-guards
topic: "Auth & Agent Guards"
topic_slug: auth-agent-guards
date: 2026-12-06
status: current
supersedes: null
superseded_by: null
change_summary: null
source: adr-0006
---

# Decision: Auth & Agent Guards

## Decision
No wildcard CORS; Host allowlist + cross-site Origin block; Claude isolated to CLAUDE_CONFIG_DIR (~/.claude-personal); git push/gh/Cloudflare blocked for local agents; detached server-side RunManager.

## Why
Prevent DNS rebinding/CSRF, protect HireAI company credentials, prevent accidental pushes, and survive iPhone lock-screen disconnects (ADR 0006).
