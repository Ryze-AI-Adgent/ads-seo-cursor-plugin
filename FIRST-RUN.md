# First run

Use this Cursor plugin and the hosted Ryze AI MCP server to review live data from Google Ads, Meta Ads, GA4, or Search Console.

1. **Set up in Ryze AI.** Sign in to [Ryze AI](https://www.get-ryze.ai/) or create a workspace. Follow the [installation steps](README.md#install) to add the connector to Cursor.
2. **Add the Ryze AI MCP server directly.** Add the entry from [mcp.json](mcp.json) to your project's `.cursor/mcp.json`, with server URL `https://connector.get-ryze.ai/mcp`. Keep your existing server entries. Accept the connection prompt in Cursor and sign in to Ryze in your browser.
3. **Continue manually.** Export a report from each platform you plan to use and review those exports locally.

Connect only the platforms you need. Start with a report and approve each proposed change separately. Sign in and authorize a platform before requesting its account data.

Once the connector is ready, start with a read-only request in Cursor:

> Summarize Google Ads spend and conversions for the last seven complete days. Name the date range and account. Read only.
