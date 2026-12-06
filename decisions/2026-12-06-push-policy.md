---
id: 2026-12-06-push-policy
topic: Git Push Policy
topic_slug: git-push-policy
date: 2026-12-06
status: current
supersedes: null
superseded_by: null
change_summary: null
source: adr-0007
---

# Decision: Git Push Policy

## Decision
Local hub agents never push; future cloud agents may push only their own claude/* or agy/* branches with main protected by GitHub rulesets.

## Why
Keep main under Luka's explicit merge control (ADR 0007).
