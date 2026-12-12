---
title: Product taste
description: UX and product Taste Triplets with examples, the why behind them, and what would change Luka's mind
tags: [ux, product, design, premium, calm, taste]
id: topic-product-taste
type: principle
scope: global
sensitivity: cloud_safe
status: confirmed
confidence: high
valid_from: 2026-12-10
review_by: 2027-03-10
supersedes: null
provenance: docs/ideas/2026-12-10-second-brain.md (dogfood seed notes 1-6), ADR 0048 (premium craft), ADR 0050 (north star)
---
# Product taste

## pr-2026-001 Boring local primitives beat heavy frameworks
- Yes, like this: a 60-line `brain_fts` table inside Node's own `node:sqlite`, rebuilt on compile.
- No, not this: a local Qdrant, Chroma or Neo4j server "for future semantic scale".
- Why: below about 1,000 single-author notes, BM25 matches dense retrieval, and plain Markdown stays readable in git. Vector search and nightly memory daemons were turned down twice (S15, S16).
- Falsifier: over 5,000 active records, or FTS5 misses over 10% across 30 logged queries.

## pr-2026-003 Remove a manual step before adding a feature
- Yes, like this: the hub compiles the brain before each turn, so an edit to `core.md` reaches the next turn with no command.
- No, not this: a "Sync brain" button, or a copy-paste prompt Luka has to carry between tools.
- Why: he runs the company from his phone; every manual step is one he will skip on a walk.
- Falsifier: an automatic step that surprises him or acts without his say on something that matters.

## pr-2026-004 Calm speed and high signal density make premium UI
- Yes, like this: instant diffs, at most three choices, one live status line per running turn, native sheets and menus.
- No, not this: decorative animation, loading spinners for things that could be instant, dashboards with a dozen widgets.
- Why: the craft bar (ADR 0048) is that the app feels native on Mac and iPhone, and attention is the scarce resource.
- Falsifier: real use shows he misses information that a denser view would have hidden.

## pr-2026-006 Structured output the next step can use beats prose
- Yes, like this: research ledgers, ADRs, clickable question cards, copy-paste kickoff prompts, PR bodies written to outputs.
- No, not this: a long survey of options at the end of a reply, or a plain-text question he can miss.
- Why: the hub is a product accelerator; output should feed the next step directly (north star, ADR 0050).
