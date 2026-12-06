---
id: 2026-12-06-hub-architecture
topic: Hub Architecture
topic_slug: hub-architecture
date: 2026-12-06
status: current
supersedes: 2026-12-06-hub-architecture-adr-0001
superseded_by: null
change_summary: Supersedes ADR 0001 draft defaults with concrete v1 stack and two-layer brain.
source: adr-0003
---

# Decision: Hub Architecture

## Decision
Hono + Node 22 built-in node:sqlite + Tailscale Serve auth + two-layer Global Brain (~/luka-brain) and per-project repos.

## Why
Single-user personal hub across Mac, iPad, and iPhone with $0 extra API spend and clean separation between Global Brain and project code (ADR 0003).

## What Changed
Supersedes ADR 0001 draft defaults with concrete v1 stack and two-layer brain.
