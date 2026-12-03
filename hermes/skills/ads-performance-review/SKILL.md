---
name: ads-performance-review
description: Review paid ads performance across the user's connected Google Ads and Meta Ads accounts with Ryze AI. Use for questions like how did my ads perform, compare campaigns, or what changed in spend, conversions, CPA or ROAS over a period.
license: MIT
---

# Ads performance review

Read-only workflow. It uses the reporting tools of the `ryze-ai` MCP server for the platforms the user has connected.

## Steps

1. Confirm scope: which workspace and ad accounts, which date range, and which goal metric matters (purchases, leads, ROAS, CPA). Default to the last 30 days against the 30 days before if the user gives no range.
2. Pull campaign-level results per platform for both periods: spend, impressions, clicks, conversions, conversion value.
3. Compute CPA and ROAS yourself from the returned numbers and state the attribution window and currency each platform reported. Do not add up conversions from different platforms as if they were the same event.
4. Go one level down only where it explains a change: ad sets or ad groups, ads, keywords, search terms.
5. If GA4 is connected, check the same period there, so the user sees platform-reported and analytics-reported results side by side.

## Report

- One table per platform: campaign, spend, conversions, CPA, ROAS, change against the previous period.
- Three to five findings, each with the number behind it.
- Proposed next actions, listed as proposals. Do not change anything in this workflow; changes go through `ryze-ai:safe-account-changes`.

Say plainly when data is missing (no conversion tracking, a platform not connected, a period with no spend).
