---
id: 2026-12-06-desktop-app
topic: Desktop App
topic_slug: desktop-app
date: 2026-12-06
status: current
supersedes: 2026-12-06-desktop-app-adr-0007
superseded_by: null
change_summary: Supersedes ADR 0007 launchd-on-MacBook setup with manual start/stop.
source: one-brain-rhythm
---

# Decision: Desktop App

## Decision
Safari Add to Dock on http://127.0.0.1:3001, started and stopped by hand on the MacBook (no launchd service on the laptop).

## Why
Keep the MacBook clean without background daemons while deferring a native menu-bar wrapper (One Brain brainstorm + ADR 0009).

## What Changed
Supersedes ADR 0007 launchd-on-MacBook setup with manual start/stop.
