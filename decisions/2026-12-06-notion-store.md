---
id: 2026-12-06-notion-store
topic: Notion Store
topic_slug: notion-store
date: 2026-12-06
status: current
supersedes: null
superseded_by: null
change_summary: null
source: adr-0002
---

# Decision: Notion Store

## Decision
Keep NotionStore as a typed stub pointing to the official Notion MCP (https://mcp.notion.com/mcp).

## Why
Local Markdown + SQLite is the source of truth in v1; Notion sync can plug into ContextStore later without coupling (ADR 0002).
