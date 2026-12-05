# Ryze AI for Hermes Agent

Analyze and manage Google Ads, Meta Ads, GA4, Search Console, SEO and store data from [Hermes Agent](https://hermes-agent.nousresearch.com) through the hosted [Ryze AI](https://www.get-ryze.ai/) MCP server.

This directory is a portable [Agent Plugins v1](https://agent-plugins.org) package: `plugin.json`, `mcp.json` and five skills. It ships no code and installs no dependencies.

## Install

From the Hermes plugin catalog:

```bash
hermes plugins install ryze-ai
hermes plugins enable ryze-ai
hermes mcp login ryze-ai
```

Or straight from this repository:

```bash
hermes plugins install Ryze-AI-Adgent/ads-seo-cursor-plugin#hermes
```

`hermes mcp login ryze-ai` opens the Ryze AI sign-in in your browser (OAuth 2.1 with PKCE and dynamic client registration; no API keys). Sign in, pick the workspaces Hermes may use, then start a new session or run `/reload mcp`.

## Requirements

A Ryze AI account with an active plan or free trial, and at least one platform connected. The tools you see depend on what is connected in the workspaces you selected. Without a plan the server can list workspaces and connect platforms; other tools answer that a subscription is required.

## What it adds

| Skill | Role |
|---|---|
| `ryze-get-started` | Check connected workspaces and platforms, connect a new one |
| `ads-performance-review` | Google Ads and Meta Ads results for a period, by campaign |
| `wasted-spend-audit` | Search terms, keywords, ad sets and ads that spend without converting |
| `search-performance-review` | Search Console and GA4: pages and queries that gained or lost clicks |
| `safe-account-changes` | Confirmation rules for anything that changes a live account |

Load any of them with `skill_view("ryze-ai:<skill>")`.

The MCP server provides the live tools: reporting for the ad platforms you connected, campaign management (budgets, bids, statuses, negative keywords, new campaigns and ads), GA4 and Search Console reports, SEO research and content publishing, and store data.

## Disclosure

- Write tools create and edit real ad campaigns and site content in the accounts you connected. They can spend your ad budget. Tools carry read-only and destructive annotations and the skills tell the agent to confirm every change with you first; the package also declares the server `untrusted`, so Hermes asks before each write-capable tool call and refuses them in unattended runs unless you choose to always allow a tool.
- Tool arguments and the data of the accounts you authorized are sent to Ryze AI's server. Platform API calls (Google, Meta and others) happen on Ryze AI's side.
- Tool calls need a Ryze AI plan or trial. Ad spend is billed by the ad platforms, not by Ryze AI.

## Network and credentials

- Endpoint: `https://connector.get-ryze.ai/mcp` only.
- Credentials: your Ryze AI account through OAuth. Hermes stores the OAuth token. Platform connections (Google Ads, Meta and others) are authorized inside Ryze AI and never pass through Hermes.

## Remove

```bash
hermes plugins disable ryze-ai
hermes plugins remove ryze-ai
hermes mcp remove ryze-ai
```

Privacy: <https://www.get-ryze.ai/privacy> · Support: <hello@get-ryze.ai>
