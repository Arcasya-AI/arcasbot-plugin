# Live well-known (hosted)

This repository is the public connector. Discovery metadata is published on the hosted MCP origin.

| Resource | Live URL |
| --- | --- |
| MCP endpoint | https://app.arcas.bot/api/mcp/mcp |
| OAuth issuer | https://app.arcas.bot |
| OAuth authorize | https://app.arcas.bot/oauth/authorize |
| OAuth token | https://app.arcas.bot/oauth/token |
| OAuth register | https://app.arcas.bot/oauth/register |
| OAuth device | https://app.arcas.bot/oauth/device |
| OAuth authorization server | https://app.arcas.bot/.well-known/oauth-authorization-server |
| OAuth protected resource | https://app.arcas.bot/.well-known/oauth-protected-resource |
| Settings → MCP (API keys) | https://app.arcas.bot/launchpad?settings=mcp |
| Operator skill | https://app.arcas.bot/ai/skill/mcp-plugins |

`docs/server-card.json` is a documentation snapshot of that hosted card. It records the 14 default public scopes and the public tool list. Public discovery lists those default scopes. A new public client that omits `scope` receives that grant. If the live metadata and this snapshot disagree, the hosted files win.

Cursor, Grok Bot, and grok.com connect with OAuth to the MCP endpoint above. API keys are for clients that cannot complete OAuth, and they are created in Settings → MCP.
