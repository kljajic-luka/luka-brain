---
id: 2026-12-06-voice-input
topic: Voice Input
topic_slug: voice-input
date: 2026-12-06
status: current
supersedes: null
superseded_by: null
change_summary: null
source: adr-0007
---

# Decision: Voice Input

## Decision
Local English-only whisper.cpp (medium.en, Metal) via on-demand whisper-server on a unix socket; transcript fills the composer without auto-send.

## Why
$0 extra spend, zero cloud audio leakage, and Luka reviews transcript before sending (ADR 0007).
