---
name: search-performance-review
description: Review organic search performance with Ryze AI using the user's connected Google Search Console and GA4. Use for questions about lost or gained clicks, ranking changes, which pages or queries dropped, indexing problems, or traffic from AI assistants.
license: MIT
---

# Search performance review

Read-only workflow on the Search Console and GA4 tools of the `ryze-ai` MCP server.

## Steps

1. Confirm the site property and the two periods to compare. Default to the last 28 days against the 28 days before. Search Console data lags by a few days; say which dates you used.
2. Pull clicks, impressions, CTR and average position by page for both periods. Rank pages by clicks lost and clicks gained.
3. For the top losing pages, pull their queries for both periods and separate three causes: position dropped, impressions dropped (demand), CTR dropped at the same position.
4. If a page fell out entirely, inspect its indexing status before drawing conclusions about content.
5. If GA4 is connected, add sessions and conversions for the same landing pages, and referral traffic from AI assistants when the user asks about it.

## Report

- Site totals for both periods.
- Top losing and top gaining pages with the queries that moved.
- The likely cause for each loser, marked as verified (the data shows it) or as a hypothesis.
- A short list of fixes in priority order.

Publishing or changing content on the user's site is an account change: follow `ryze-ai:safe-account-changes`.
