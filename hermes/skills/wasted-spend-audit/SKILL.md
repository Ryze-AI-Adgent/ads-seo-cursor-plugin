---
name: wasted-spend-audit
description: Find wasted ad spend in the user's Google Ads and Meta Ads accounts with Ryze AI. Use when the user asks where money is being wasted, which search terms or ad sets spend without converting, or wants negative keyword candidates.
license: MIT
---

# Wasted spend audit

The audit itself is read-only. Applying its results changes live accounts and follows `ryze-ai:safe-account-changes`.

## Steps

1. Agree the rules with the user before pulling data: date range (default last 30 days), what counts as a conversion, and the threshold for "wasted" (for example spend above the account's average CPA with zero conversions).
2. Google Ads: pull the search terms report. List terms over the threshold with zero conversions, and terms that are clearly irrelevant to the business. Check keywords and campaigns with spend and no conversions, and campaigns limited by budget while cheaper campaigns have headroom.
3. Meta Ads: list ad sets and ads over the threshold with zero conversions, or with CPA far above the account average.
4. Check that conversion tracking is actually recording. Zero conversions everywhere usually means broken tracking, and then the audit is about tracking, not waste.

## Report

- Total spend reviewed and the share that met the "wasted" rule.
- A table of candidates: item, spend, clicks, conversions, proposed action (add negative, pause, lower budget, keep and watch).
- For each negative keyword, the proposed match type and level (campaign or account list).

Ask which proposals to apply. Apply nothing until the user answers.
