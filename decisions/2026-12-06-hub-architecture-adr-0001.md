---
id: 2026-12-06-hub-architecture-adr-0001
topic: Hub Architecture
topic_slug: hub-architecture
date: 2026-12-06
status: superseded
supersedes: null
superseded_by: 2026-12-06-hub-architecture
change_summary: null
source: adr-0001
---

# Decision: Hub Architecture

## Decision
Monorepo hub (packages/core, apps/server, apps/web) with repo-as-hub Markdown store.

## Why
Keep all agent state local, inspectable, and decoupled from vendor lock-in (ADR 0001).
