---
title: Killed ideas (global)
description: Ideas Luka turned down across projects, why, and what would reopen them; repo-level ones stay in each repo's research ledgers
tags: [killed, rejected, parked, ollama, vector, accounts]
id: topic-killed-ideas
type: killed_idea
scope: global
sensitivity: cloud_safe
status: confirmed
confidence: high
valid_from: 2026-12-10
review_by: 2027-03-10
supersedes: null
provenance: ADR 0024, ADR 0042, ADR 0050, ADR 0051, ADR 0053 in the luka-ai-hub repo
---
# Killed ideas (global)

Project ideas a repo turned down are in that repo's `docs/research/*/ledger.md` (`rejected` rows); the hub shows them in every bundle.

## ki-2026-001 Ollama as the local model runtime
- Killed because: hidden cache memory, a structured-output hang and security flaws (ADR 0024, M16).
- Use instead: `llama-server` or `mlx-lm`, serialized with `whisper-server`.
- Reopen when: both fail structured JSON extraction on the Mac mini and an audited Ollama release fixes the hangs.

## ki-2026-002 Vector databases, knowledge graphs, memory frameworks
- Killed because: Markdown plus FTS5 is enough at this size and stays auditable (ADR 0042 decision 10, ADR 0051 decision 5).
- Reopen when: over 5,000 active records, or FTS5 misses over 10% across 30 logged queries.

## ki-2026-003 Autonomous nightly rewrites of the brain
- Killed because: silent rewrites drift from what Luka said; changes are proposed and he accepts them (ADR 0042 decision 10).

## ki-2026-004 Shared or pooled subscriptions between people
- Killed because: every vendor's terms allow one owner's own use only (ADR 0050, S44). Each person brings their own sign-ins.

## ki-2026-005 A trained or model-based router
- Killed because: deterministic routing by mode, quota and explicit picks is predictable and free (B26, A09 open for the scoreboard).

## ki-2026-006 Paid API keys as the default path
- Killed because: $0 extra spend; subscriptions through each vendor's unmodified CLI. The Claude API-key fallback stays on paper until the `--bare` alarm fires (ADR 0051 decision 4b).
