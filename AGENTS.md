# Global Personal Rules (`AGENTS.md`)

This directory (`BRAIN_DIR`, `~/luka-brain`) is Luka's personal Global Brain. It holds only lessons and preferences that apply to every repo. Project and hub decisions, state and lessons live in each repo (`docs/adr`, its state file, `docs/LESSONS.md`).

## Boundaries
- Personal accounts only: GitHub `kljajic-luka`, Luka's personal Claude login (`CLAUDE_CONFIG_DIR=~/.claude-personal`), and up to three of Luka's own Google AI Pro accounts for `agy`, each signed in once in its own hub folder.
- Google accounts: the hub suggests a switch when one runs low and Luka confirms it with one click. No silent pooling or automatic rotation. Luka accepts the Google ToS risk.
- Never use HireAI/company logins, NebCore, NebGuard, or work credentials.
- `$0` extra API spend; no paid `GEMINI_API_KEY`.
- One exception (hub ADR 0042): a research-only `HUB_DEEP_RESEARCH_API_KEY` that draws only on one Google AI Pro account's included monthly Gemini API credits, under a spend cap at that amount. Only the hub uses it, to run Gemini Deep Research when Luka says to send.
- Git: work on a `<type>/<slug>` branch, commit logical Conventional Commits, push feature branches, open PRs, wait for checks/CI to pass, and squash-merge + delete the branch on personal `kljajic-luka` repos. Never commit on, push to, or force-push `main`; never use HireAI/company GitHub or work logins.
- Never create remotes, deploy, or spend money without explicit confirmation.

## Knowledge Layout
- `PROFILE.md`: Working style and agent split.
- `lessons/`: Cross-project lessons (mistake → rule).
- `decisions/`: Cross-project decisions only.
- `ideas/`: Cross-project ideas (`YYYY-MM-DD-slug.md`).
- `adr/`: Cross-project Architecture Decision Records (`NNNN-slug.md`).
- `personas/`: Reusable company-role personas (`@grok-pm`, `@grok-critic`, `@grok-ops`).
