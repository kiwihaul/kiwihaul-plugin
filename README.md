# Kiwihaul plugin

Ask your AI assistant about your marketing and commerce data. Kiwihaul pulls Google Ads, Meta Ads, GA4, Shopify, WooCommerce, Razorpay, Shiprocket and IndiaMART into one place and works out true ROAS after RTO and cash on delivery, built for Indian D2C brands and agencies.

## What's inside

- **MCP server**: `https://mcp.kiwihaul.com/mcp` (remote, OAuth sign-in). Eight read-only tools: `list_sources`, `list_fields`, `get_performance`, `compare_periods`, `get_orders_summary`, `get_leads_summary`, `find_waste`, `run_query`.
- **Skills**: `kiwihaul-analyst`, `morning-report`, `wasted-spend`, `true-roas`, `weekly-review`.

## Requirements

A Kiwihaul account (free plan works) with at least one source connected: https://app.kiwihaul.com

## Install

**Claude Code**

```
/plugin marketplace add kiwihaul/kiwihaul-plugin
/plugin install kiwihaul@kiwihaul
```

Then run `/mcp`, pick `kiwihaul` and sign in.

**Claude (web, desktop, mobile)**: Settings → Connectors → Add custom connector → paste `https://mcp.kiwihaul.com/mcp` → Connect and sign in.

**ChatGPT**: Settings → Apps → Advanced settings → turn on Developer mode → Create app → paste `https://mcp.kiwihaul.com/mcp` → choose OAuth and sign in.

**Cursor**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=kiwihaul&config=eyJ1cmwiOiJodHRwczovL21jcC5raXdpaGF1bC5jb20vbWNwIn0=), or put this in `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project), then click Connect and sign in:

```json
{ "mcpServers": { "kiwihaul": { "url": "https://mcp.kiwihaul.com/mcp" } } }
```

**VS Code**: `code --add-mcp '{"name":"kiwihaul","type":"http","url":"https://mcp.kiwihaul.com/mcp"}'`

**Scripts and clients without sign-in**: send `Authorization: Bearer zs_live_...` (create a key in Kiwihaul → Settings → API keys).

## Example prompts

- "Give me the morning report."
- "What was my true ROAS last month after RTO?"
- "Which campaigns wasted money in the last two weeks?"
- "Weekly review for client Acme."

## Data and privacy

The plugin sends your questions' tool calls to `mcp.kiwihaul.com` over HTTPS. Access uses OAuth; you choose the workspace at sign-in and can revoke it any time in Kiwihaul settings. All tools are read-only: nothing in your ad accounts or store can be changed. Kiwihaul does not use your data to train models.

Privacy policy: https://kiwihaul.com/privacy · Terms: https://kiwihaul.com/terms · Docs: https://kiwihaul.com/docs#mcp

## Support

support@kiwihaul.com
