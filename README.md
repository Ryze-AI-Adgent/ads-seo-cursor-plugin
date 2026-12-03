<!-- ryze-readme-header-v7 -->

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-ads-seo-cursor-plugin&amp;utm_content=readme_logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/ryze-wordmark-dark.png">
      <img alt="Ryze AI" src="assets/ryze-wordmark-light.png" width="270">
    </picture>
  </a>
</p>

<h1 align="center">Ryze AI: Google Ads, Meta Ads, SEO - Cursor Plugin</h1>

<p align="center">Product pages: <a href="https://www.get-ryze.ai/google-ads-mcp?utm_source=github&amp;utm_content=cursor-plugin">Google Ads MCP</a> · <a href="https://www.get-ryze.ai/meta-ads-mcp?utm_source=github&amp;utm_content=cursor-plugin">Meta Ads MCP</a></p>

<p align="center"><a href="#workflow-preview">Workflow preview</a> · <a href="#install">Install</a> · <a href="#related-ryze-repositories">Related repositories</a> · <a href="#license">License</a></p>

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-ads-seo-cursor-plugin&amp;utm_content=readme_badge"><img alt="Ryze AI" src="https://img.shields.io/badge/Ryze_AI-FF6B35"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-16a34a"></a>
</p>

## Workflow preview

<p align="center"><img src="assets/features/skill-and-ryze.gif" width="1280" height="640" alt="Ryze AI: Google Ads, Meta Ads, SEO - Cursor Plugin workflow comparison"></p>

| Capability | Without [Ryze](https://www.get-ryze.ai/) | With [Ryze](https://www.get-ryze.ai/) |
| --- | :---: | :---: |
| Review spend and conversions | ✅ | ✅ |
| Compare campaign performance over time | ✅ | ✅ |
| Read authorized Google Ads and Meta Ads reports in the same Cursor chat | ❌ | ✅ |
| Pull authorized Search Console and GA4 data into the same Cursor chat | ❌ | ✅ |
| Run a GAQL report from Cursor through the connected account | ❌ | ✅ |

You can review performance in each ad platform, or [connect Ryze in Cursor](https://www.get-ryze.ai/developers) to pull reports from connected accounts in one chat.

## Install

**In Grok Bot:** [Ryze AI](https://www.get-ryze.ai/) is a built-in connector. Open **Connect Apps**, search `Ryze AI`, click **Add**, sign in and pick your workspaces. No custom MCP server needed. [Grok Bot guide →](https://www.get-ryze.ai/grok?utm_source=github&utm_content=cursor-plugin) · [Step-by-step with screenshots →](https://help.get-ryze.ai/grok/connect)

**In Hermes Agent:** `hermes plugins install Ryze-AI-Adgent/ads-seo-cursor-plugin#hermes`, then `hermes plugins enable ryze-ai` and `hermes mcp login ryze-ai`. [Hermes package and skills →](hermes/README.md)

**In Cursor:**

Open **Cursor › Settings › MCP › Add new MCP server**. Select `http` and enter this URL:

```
https://connector.get-ryze.ai/mcp
```

You can also add this entry to your project's `.cursor/mcp.json`. It matches the included [mcp.json](mcp.json):

```json
{ "mcpServers": { "ryze-ai": { "url": "https://connector.get-ryze.ai/mcp" } } }
```

Cursor opens a browser tab; sign in with the Google or Facebook account that owns the ads. Free, no API keys. Also works in Claude Code: `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`.

[Ryze AI](https://www.get-ryze.ai/) is the MCP connector for paid ads and SEO. Connect Google Ads, Meta Ads (Facebook & Instagram Ads), Google Analytics 4, Google Search Console, Google Merchant Center, Shopify, HubSpot, PostHog, Webflow and OpenAI (ChatGPT) Ads to one [Ryze](https://www.get-ryze.ai/) workspace, then run audits, build reports, and manage those accounts from one Cursor chat.

## Requirements

A [Ryze AI](https://www.get-ryze.ai/) account (free trial at [get-ryze.ai](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=cursor-plugin) with at least one platform connected. Tools shown depend on what your workspace has connected. On first use, Cursor opens the [Ryze](https://www.get-ryze.ai/) sign-in (OAuth) to link your workspace.

## What you can do

- **Google Ads**: audit accounts for wasted spend, search terms, budget pacing, disapproved ads and conversion tracking; run GAQL reports; keyword research with search volume, competition and CPC; apply or dismiss recommendations; pause campaigns, change bids and budgets, add keywords and negatives; create custom audiences; upload Performance Max image assets.
- **Meta Ads**: Facebook and Instagram campaign performance, ad creatives, lead forms, Ad Library competitor research, Graph API reads and writes.
- **SEO / GEO / AEO**: Search Console queries and pages, click and ranking changes, indexation summary, URL inspection, sitemap submission, plus GA4 AI-referral traffic (ChatGPT, Perplexity, Gemini, Claude) by engine and landing page.
- **Analytics and reporting**: GA4 standard, realtime and pivot reports; cross-platform Google + Meta + GA4 tables with true CPA/ROAS; write results to Google Sheets and Docs; schedule recurring reports delivered by email or Slack.
- **Ecommerce and CRM**: Shopify products and orders, HubSpot contacts and deals, Merchant Center product issues, PostHog analytics, Webflow CMS.

## Safety

Read-only tools leave your accounts unchanged. Destructive actions are flagged and require individual approval. Every action runs under the permissions of the accounts you connected in [Ryze](https://www.get-ryze.ai/).

## Links

- [Website](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=cursor-plugin)
- [Setup guide](https://help.get-ryze.ai/grok/connect)
- [Privacy policy](https://www.get-ryze.ai/privacy?utm_source=github&utm_content=cursor-plugin)
- Support: hello@get-ryze.ai

[First run](FIRST-RUN.md)

## Related [Ryze](https://www.get-ryze.ai/) repositories

- [Meta Ad Library by Ryze AI - Cursor Plugin](https://github.com/Ryze-AI-Adgent/ryze-meta-ad-library-cursor-plugin): [Ryze AI](https://www.get-ryze.ai/) for Cursor: research competitors in the public Meta Ad Library and manage your own Google Ads and Meta Ads accounts.
- [Local SEO by Ryze AI - Cursor Plugin](https://github.com/Ryze-AI-Adgent/ryze-local-seo-cursor-plugin): [Ryze AI](https://www.get-ryze.ai/) Cursor plugin for local SEO: review Google Business Profile, Google Maps rankings, and local competitors.
- [Social Media Posting by Ryze AI - Cursor Plugin](https://github.com/Ryze-AI-Adgent/ryze-social-media-cursor-plugin): [Ryze AI](https://www.get-ryze.ai/) Cursor plugin for publishing, scheduling, and analyzing posts across Instagram, Facebook, TikTok, YouTube, LinkedIn, and Threads.

## License

[MIT](LICENSE)

---

<p align="center"><a href="https://www.get-ryze.ai/">Ryze AI</a> · <a href="https://help.get-ryze.ai/">Help Center</a></p>
