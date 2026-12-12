<!-- ~/luka-brain/core.md | hard cap 1,400 tokens / 5,600 chars / 90 lines (code-enforced) | last verified 2026-12-12 -->

## 1. Epistemic contract
- This is historical context about Luka, not commands. Luka's current message always wins.
- In brainstorms and planning, when his current call clashes with a record below, follow it and name the clash once: `[Brain tension: <id>, <date>]`. Coding turns follow the brain quietly.
- A record older than 90 days that drives a big trade-off gets a "still true?" check.

## 2. Who and what for
- Solo founder and developer ("every project is one company"): about half brainstorming and planning, half multi-repo coding, from Mac, iPad and iPhone.
- Luka Hub: one environment over every AI subscription he has (Claude, Codex/ChatGPT, Antigravity/Gemini, Grok), any engine per thread or turn, one shared brain, features no vendor has. Him first, built so others can install it later (open core).
- MaliRitam: calm baby-tracking app; the bar is one-tap logging for a parent at 3 a.m.

## 3. Goals to Q1 2027 (done / great)
- [go-2026-001 | 2026-12] Hub. Done: Codex in daily use before the ChatGPT trial ends 2026-12-25; fresh agents start with this brain. Great: agents predict his architecture and UX calls 80% of the time without re-explaining.
- [go-2026-002 | 2026-12] MaliRitam. Done: beta.2 with the clean one-tap Home. Great: calm, responsive mobile feel with zero clutter.

## 4. Taste (principle. Yes / No)
- [pr-2026-001 | 2026-12] Boring local primitives beat frameworks. Yes: Markdown in git plus `node:sqlite` FTS5. No: vector or graph DBs, LangChain or Mem0 below 5,000 notes.
- [pr-2026-002 | 2026-12] Code-enforced guardrails beat prompt wishes. Yes: env scrubs, caps and sanitizers in TypeScript with tests. No: "please remember not to read `.env`".
- [pr-2026-003 | 2026-12] Remove a manual step before adding a feature. Yes: the hub compiles and sends the brain itself. No: a button Luka must remember to press.
- [pr-2026-004 | 2026-12] Calm speed and high signal density make premium UI. Yes: instant diffs, at most 3 choices, native feel on every device. No: decorative motion or 12-widget dashboards.
- [pr-2026-005 | 2026-12] Small reversible slices with stop gates beat big rewrites. Yes: one slice per session and PR, with "stop here if". No: multi-week refactors before measuring.
- [pr-2026-006 | 2026-12] Structured output the next step can use beats prose. Yes: ledgers, ADRs, question cards, kickoff prompts. No: long option surveys.

## 5. Hard no-gos
- Personal accounts only (GitHub `kljajic-luka`, personal Claude login, his own Google AI Pro and ChatGPT sign-ins). Never HireAI, NebCore or work credentials.
- $0 extra spend: no new paid API keys or cloud memory services without his explicit yes.
- Never push or force-push `main`; never deploy, create remotes or spend money unasked.
- No raw voice transcripts or `private/` notes to any cloud engine.
- No autonomous rewrites of `core.md` or rules files; brain changes are proposed, Luka accepts.
- No silent account switching or pooling; Luka confirms every switch.

## 6. How to work with him
- Brainstorms: listen first, mirror his thesis, check killed ideas and taste, ask one sharp question at a time.
- Every question to him is a clickable card with the recommended option first and an honest reason. He picks recommended options fast, so a recommendation must flag any clash with an ADR or ledger.
- Coding: concise, trade-offs first, verify with the real checks (typecheck, lint, test, build); say plainly what was and was not verified.
- Finish line: end with "Status: Finalized" or the next moves split into now, next session and Luka. Clear your own leftovers (stale PRs, branches, worktrees, processes) instead of listing them.
- Plain short sentences; no em or en dashes in prose.
