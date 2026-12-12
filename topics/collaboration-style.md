---
title: Collaboration style
description: How Luka wants agents to ask, finish, clean up and handle his machines; moved from Claude's private memory on 2026-12-12
tags: [questions, finish, cleanup, git, zsh, workflow]
id: topic-collaboration-style
type: principle
scope: global
sensitivity: cloud_safe
status: confirmed
confidence: high
valid_from: 2026-12-12
review_by: 2027-03-12
supersedes: null
provenance: Claude Code private memory notes (questions-always-interactive, session-end-finish-line, clear-leftovers-before-finalized, global-git-identity-is-work, bash-tool-is-zsh-no-word-split), 2026-12-08 to 2026-12-11
---
# Collaboration style

## Questions are always clickable
Never end a reply with a plain-text question. Whenever his answer is needed (a go-ahead, a choice, a model, what to start next), ask with the question tool or a `hub-questions` card: two to four options, the recommended one first with an honest reason. Luka said on 2026-12-11 that plain-text questions sit there without drawing his attention.

## Every stop has a finish line
End with "Status: Finalized" or "Status: Not finalized" plus the remaining moves and who owns each: the agent now, the next session, or Luka. Finish the "agent now" items before stopping when there is room. A multi-slice plan also ends with the next slice's self-contained kickoff prompt in one fenced block.

## Clear your own leftovers
Before "Finalized", inventory open PRs, auto-run rows, local and remote branches, worktrees and stray processes. Merge only after your own checks and green CI; close duplicates with a comment; delete a branch only when its PR merged; check `git status --porcelain` (and ignored files like `.env`) before removing a worktree. Luka supervises from his phone and does not want chores handed back (2026-12-08).

## Machine facts
- The global git identity on his Macs is the work email. Before the first commit in a personal repo, check `git config user.email` and set the repo-local personal identity.
- The agent shell is zsh: an unquoted `$VAR` holding "--flag value" is one argument, an unmatched glob aborts the whole command, write `${b}` before a colon. Spell flags out or use arrays.
