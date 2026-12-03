---
name: ryze-get-started
description: First steps with Ryze AI in Hermes. Use when the user wants to connect Ryze, check which ad, analytics or store accounts are available, or connect a new platform before running any marketing task.
license: MIT
---

# Ryze AI: get started

Ryze AI gives Hermes access to the user's own marketing accounts through one hosted MCP server (`ryze-ai`). The tool list is built per user from the platforms connected in the workspaces they selected at sign-in, so always check what is connected before promising anything.

## Steps

1. Call `native__list_connections` to see the user's workspaces and the platforms connected in each (Google Ads, Meta Ads, GA4, Search Console, Shopify and others).
2. If the platform the user needs is missing, call `native__create_connection_link` and give them the link. They connect the account in the browser; the new tools appear after the tool list is reloaded (`/reload mcp` or a new session).
3. If the user has several workspaces or ad accounts, ask which one the task is about. Never guess between accounts.
4. If a tool answers that a subscription is required, pass the link from that answer to the user. Do not retry.

## If the server is not signed in

Tell the user to run `hermes mcp login ryze-ai` and finish the browser sign-in. The server uses OAuth; there are no API keys to paste.

## What to do next

- Performance questions: load `ryze-ai:ads-performance-review`.
- Wasted spend and negatives: load `ryze-ai:wasted-spend-audit`.
- Organic search: load `ryze-ai:search-performance-review`.
- Anything that changes an account: load `ryze-ai:safe-account-changes` first.
