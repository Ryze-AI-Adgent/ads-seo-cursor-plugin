---
name: safe-account-changes
description: Rules for any Ryze AI action that changes a live account - pausing or enabling campaigns, changing budgets or bids, adding negative keywords, creating campaigns or ads, publishing content. Load before making any write call through the ryze-ai MCP server.
license: MIT
---

# Safe account changes

Write tools on the `ryze-ai` MCP server act on the user's real ad accounts and sites. Changes can spend money and are visible to their customers. Follow every rule below.

## Before the change

1. Read the current state of the exact objects you are about to change (ids, names, status, current budget or bid).
2. Show the user a plain list: object, current value, new value. Include the account name, so a change never lands in the wrong account.
3. Wait for an explicit yes for this list. Approval for one list does not cover the next one. A request like "find wasted spend" is not approval to pause anything.

## Making the change

- Create new campaigns, ad sets and ads paused, unless the user asked for them to go live.
- Change only what was approved. If a tool call would touch more objects than the list, stop and ask.
- Budget increases and anything that raises spend need the new daily or lifetime amount stated in the approval request.

## After the change

1. Read the objects back and report what actually changed, including anything that failed.
2. If a write call times out or errors, do not repeat it blindly. Read the object first to see whether the change was applied.

## Unattended runs

In cron jobs and other runs where nobody can answer, do not make write calls. Report the proposed changes and stop.
