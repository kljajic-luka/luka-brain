---
id: 2026-12-06-memory-model
topic: Memory Model
topic_slug: memory-model
date: 2026-12-06
status: current
supersedes: null
superseded_by: null
change_summary: null
source: one-brain-rhythm
---

# Decision: Memory Model

## Decision
Store decisions as YAML-frontmatter Markdown records (current vs superseded) with bidirectional links; inject only current decisions into agent context.

## Why
Prevent stale or contradictory decisions from polluting prompts while preserving why decisions changed (ADR 0009).
