# Grok Bot

Dated 2027-01-01. Grok Bot runs on a Cursor cloud computer. This plugin is the connector for **Arcas Bot** by ArcasyaAI. There is one MCP server: `https://app.arcas.bot/api/mcp/mcp`.

1. Add **Arcas Bot** from the marketplace, or install this repo. Submit the listing at [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin).
2. Or in Grok Bot: **Connect apps** → find **Arcas Bot** → **Add** → complete OAuth at `https://app.arcas.bot`.
3. Finish OAuth in the browser. The token stays on Cursor's connector backend. The Bot does not see it.
4. Type `@` to attach the connector.
5. Type `/` and choose `arcas-bot` or `arcas-bot-approvals`.

On grok.com, add a custom connector at [grok.com/connectors](https://grok.com/connectors) with the same URL. Grok runs OAuth. Pick the workspace on the consent screen.

Installed connectors are account-wide. Every Bot on that computer shares them.

Team admins allow or block plugins from Dashboard → Plugins. Enterprise can enforce an MCP allowlist. Auto Review evaluates a plugin call before it runs and can allow, ask, or deny.

`mcp.json` and `.mcp.json` are URL only: `https://app.arcas.bot/api/mcp/mcp`. No API key.

An owner or admin can connect Grok Bot as an AI employee on the consent screen. It then holds only what that AI employee's role grants.
