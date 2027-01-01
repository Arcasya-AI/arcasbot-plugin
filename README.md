# Arcas Bot

Connect Cursor, Grok, Claude, and ChatGPT to **Arcas Bot** by ArcasyaAI. One hosted MCP server opens your Intelligence Matrix, runs agents, keeps long-term memory, researches a question, and lets you review approvals in the workspace you connect.

```text
https://app.arcas.bot/api/mcp/mcp
```

Product: [arcas.bot](https://arcas.bot) · App: [app.arcas.bot](https://app.arcas.bot) · Company & privacy: [arcasya.ai](https://arcasya.ai)

This repository is the installable connector: plugin manifests, skills, and MCP config for that hosted server. There is no local MCP process to run. Do not commit API keys, OAuth client secrets, or customer data.

License: MIT. Repository: [github.com/Arcasya-AI/arcasbot-plugin](https://github.com/Arcasya-AI/arcasbot-plugin).

## Network endpoints and credentials

This plugin ships no local code, hooks, or scripts. It calls only `https://app.arcas.bot` — the hosted MCP server and OAuth issuer.

| Endpoint | URL |
| --- | --- |
| MCP (Streamable HTTP) | `https://app.arcas.bot/api/mcp/mcp` |
| OAuth issuer | `https://app.arcas.bot` |
| Authorize | `https://app.arcas.bot/oauth/authorize` |
| Token | `https://app.arcas.bot/oauth/token` |
| Dynamic client registration | `https://app.arcas.bot/oauth/register` |
| Device authorization | `https://app.arcas.bot/oauth/device` |
| Protected resource metadata | `https://app.arcas.bot/.well-known/oauth-protected-resource` |
| Authorization server metadata | `https://app.arcas.bot/.well-known/oauth-authorization-server` |

Credentials:

1. **OAuth 2.1 with PKCE** (preferred) — sign in to the user's Arcas Bot workspace at `https://app.arcas.bot`. No secrets belong in this repo.
2. **Optional API key (Bearer)** — for clients that cannot complete OAuth. Create a key in [Settings → MCP](https://app.arcas.bot/launchpad?settings=mcp) and send it as `Authorization: Bearer <key>`. See [`docs/mcp.api-key.example.json`](docs/mcp.api-key.example.json).

Where credentials live: OAuth tokens are held by the client in its own connector store, and an API key belongs in the client's secret store or environment (for example `ARCASYA_API_KEY`). The plugin itself stores nothing.

Default public scopes (when a new OAuth client omits `scope`):

`agents:read`, `agents:run`, `agents:self`, `agents:write`, `runs:read`, `research:read`, `research:run`, `chat`, `memory:read`, `memory:write`, `matrix:read`, `matrix:write`, `social:read`, `social:write`, `crm:read`.

If this page and the live server disagree, the server wins. Dated list: [docs/SCOPES.md](docs/SCOPES.md).

## Install

### Grok Build

1. Open `/marketplace` in Grok Build and install **arcas-bot**, or connect the hosted URL above.
2. Complete OAuth at `https://app.arcas.bot` when prompted.
3. Type `@` to attach the connector and `/` to run a skill (`arcas-bot`, `arcas-bot-approvals`, or `ask-arcas-bot`).

Grok discovers MCP from `.mcp.json` (also declared from `.grok-plugin/plugin.json`). Connectors are account-wide. Team allow and block is Dashboard → Plugins.

### Cursor and Grok

Submit this repository at the [unified plugin submission page](https://grok.com/marketplace/submit-a-plugin). That listing covers Grok Bot, Cursor, and Grok. Publisher terms: [cursor.com/marketplace-publisher-terms](https://cursor.com/marketplace-publisher-terms).

1. Install **Arcas Bot** from the marketplace, or load this repo locally from `~/.cursor/plugins/local/arcasbot-plugin` ([Cursor plugin docs](https://cursor.com/docs/plugins.md#test-plugins-locally)).
2. Connect with the **OAuth card** when the host prompts.
3. Type `@` to attach the connector and `/` to run a skill. The skill that hands work to Arcas Bot is `arcas-bot`.

Local load and the install deeplink: [docs/CURSOR.md](docs/CURSOR.md). Grok notes: [docs/GROK-BOT.md](docs/GROK-BOT.md).

The committed `mcp.json` / `.mcp.json` is URL-only so marketplace OAuth stays free of an empty `Authorization` header. Grok Bot connects with OAuth. The Cursor manifest has no API-key setting.

In Grok Bot: **Connect apps** → find **Arcas Bot** → **Add** → complete OAuth. Then type `@` to attach it. Team admins control availability from the Cursor dashboard Plugins & MCPs page; Grok Bot inherits that policy.

On grok.com, add a custom connector at [grok.com/connectors](https://grok.com/connectors) with the hosted URL. Grok runs OAuth. Pick the workspace on the consent screen.

### Claude

- Directory (Team/Enterprise): [Claude Connectors Directory submission](https://claude.ai/admin-settings/directory/submissions/new). Guidelines: [claude.com/docs/connectors/building/submission](https://claude.com/docs/connectors/building/submission).
- Manual: add a custom connector with URL `https://app.arcas.bot/api/mcp/mcp` and complete OAuth.

### ChatGPT

- Submit the hosted MCP URL through the [OpenAI plugin submission portal](https://developers.openai.com/plugins/deploy/submission) (Apps dashboard: [platform.openai.com/apps-manage](https://platform.openai.com/apps-manage/)).
- Auth is OAuth 2.1 (PKCE) on `https://app.arcas.bot`.
- When a host cannot speak MCP, ChatGPT can use the in-app Actions schema as a fallback. Actions covers chat and memory.

Cloud Agents attach the same URL with `type: http` (the Agent Plugins file uses `streamable-http`). See [docs/CLOUD-AGENTS.md](docs/CLOUD-AGENTS.md).

### Manual MCP URL (any client)

OAuth (preferred):

```json
{
  "mcpServers": {
    "arcas-bot": {
      "url": "https://app.arcas.bot/api/mcp/mcp"
    }
  }
}
```

#### Advanced: API key

For clients that cannot complete OAuth. Cursor and Grok Bot connect with OAuth. A copy lives at [`docs/mcp.api-key.example.json`](docs/mcp.api-key.example.json). Do not put a real key in git.

```json
{
  "mcpServers": {
    "arcas-bot": {
      "url": "https://app.arcas.bot/api/mcp/mcp",
      "headers": {
        "Authorization": "Bearer ${ARCASYA_API_KEY}"
      }
    }
  }
}
```

## Try it

After connecting, ask:

1. "Give me an overview of my Intelligence Matrix."
2. "Search my matrix for <topic>, open the top node, and show what it links to."
3. "List my agents" and "Show pending approvals."

Every call stays inside the org you connected. OAuth clients can read and reject approvals; a person approves in Arcas Bot.

## Authentication

### OAuth (one-click)

The hosted MCP advertises OAuth:

- Authorization server: https://app.arcas.bot/.well-known/oauth-authorization-server
- Protected resource: https://app.arcas.bot/.well-known/oauth-protected-resource

Clients that support MCP OAuth show a connect card. No secrets belong in this repo.

### Scopes and tools

A new public OAuth client that omits `scope` receives the 15 default public scopes below. Public discovery lists those scopes. If this page and the live server disagree, the server wins. The dated list is [docs/SCOPES.md](docs/SCOPES.md).

Default public scopes:

| Scope | Typical use |
| --- | --- |
| `agents:read` | List agents and read their configuration |
| `agents:run` | Dispatch an agent |
| `agents:self` | Register and report agents under the connected person; approvals stay human |
| `agents:write` | Create and edit agents, bind skills, install, and terminate |
| `runs:read` | Poll run status |
| `research:read` | Read research runs and sources |
| `research:run` | Start, refine, or cancel a research run |
| `chat` | Chat with the master agent, and `ask_<persona>` |
| `memory:read` | Search memory |
| `memory:write` | Write or extract memories |
| `matrix:read` | Intelligence Matrix overview, search, table, and graph |
| `matrix:write` | Typed matrix context, links, and project hubs |
| `social:read` | Read social brands, posts, the board, and reports |
| `social:write` | Social Toolkit posting, and media and video upload |
| `crm:read` | Read CRM clients, contacts, notes, and issues |

Tools on the default grant:

- `chat`
- `ask_<persona>` (one tool per persona in the caller’s org, when `chat` is granted)
- Agents and runs: `list_agents`, `get_agent`, `run_agent`, `get_run_status`, `wait_for_run`
- Agent management: `create_agent`, `update_agent`, `install_agent`, `customize_agent`, `terminate_agent`, `agent_skills_set`, `agent_blueprint_get`, `agent_blueprint_update`, `agent_releases_list`, `agent_release_restore`, `agent_rules_update`, `agent_avatar_set`, `draft_agent_charter`, `agent_defaults_get`, `agent_defaults_set`, `agent_native_refresh`, `list_agent_tools`, `library_list`, `library_recipe_set`, `library_review`. `delete_agent` asks a person to approve. Content, rules, customize, and the workspace default need the connected person to be an owner or admin. A built-in agent is copied with `customize_agent` before it is edited. Rules can be tightened. Loosening a rule stays with a person.
- Research: `research_start`, `research_refine`, `research_cancel` (`research:run`), and `research_get_run`, `research_wait`, `research_list_runs`, `research_get_sources` (`research:read`). `research_start` returns a `run_id` at once. Start and refine use workspace credits.
- Memory: `search_memory`, `write_memory`
- Intelligence Matrix: `matrix_overview`, `matrix_search`, `matrix_get_node`, `matrix_traverse`, `matrix_list`, `matrix_write`, `matrix_update`, `matrix_link`
- `list_contacts`
- Read-only CRM
- Social Toolkit reads: `social_list_brands`, `social_list_posts`, `social_list_board`, `social_get_board_post`, `social_get_post_kit`, `social_list_graphics`

Call a persona with `chat` and `agent` (`@handle`, slug, or id), with `ask_<persona>`, or with `run_agent` and `@handle`. The platform runs it.

Matrix tools stay inside the connected org. Organization-scope writes land pending review. A new project hub is created only for an owner or admin.

`run_agent` returns a `run_id`. Poll with `get_run_status` or `wait_for_run`.

The same tools can render MCP App cards (`ui://arcasya/matrix-explorer.html`, `ui://arcasya/approval-card.html`, `ui://arcasya/run-status.html`) when the host supports `io.modelcontextprotocol/ui`. Hosts that do not still receive the normal text and structured tool result.

#### Social Toolkit posting and media

`social:write` is part of the default grant. Every connected user can post in the Social Toolkit and upload media and video.

Posting: `social_generate_variants`, `social_compose_post`, `social_regenerate_variants`, `social_update_board_post`, `social_move_post`, `social_create_post`, `social_update_post`, `social_set_status`, `social_create_brand`, `social_update_brand`, `social_create_concept`, `social_approve_concept`, `social_generate_image`, `social_import_graphic`.

Media and video upload: `social_media_upload_init`, `social_media_upload_complete`, `social_media_import_url`. `social_media_upload_init` returns a signed upload URL for an MP4, QuickTime, or WebM. `social_media_upload_complete` records that file. `social_media_import_url` fetches a public video URL. Pass the resulting asset when you create or update a post.

### Advanced: mint an API key

Optional Bearer auth for clients without OAuth. Cursor and Grok Bot connect with OAuth and do not use this setting.

1. Sign in and open [Settings → MCP](https://app.arcas.bot/launchpad?settings=mcp). A key created there defaults to the public scopes above.
2. Grant only the scopes you need.
3. Store the key in the client’s secret store. Never commit it.

Send the key as `Authorization: Bearer <key>`.

## Layout

```text
arcasbot-plugin/
├── .cursor-plugin/plugin.json   # Cursor plugin (logo, marketplace fields). OAuth only.
├── .grok-plugin/plugin.json     # Grok catalog helper
├── plugin.json                  # Agent Plugins portable manifest
├── .mcp.json                    # Marketplace / Grok MCP discovery (URL-only)
├── mcp.json                     # Same hosted MCP for Agent Plugins / Cursor
├── assets/logo-plate.png        # Square listing logo (512×512, solid plate)
├── assets/logo-plate.svg        # Same plate as SVG
├── assets/logo.svg              # Transparent mark
├── assets/wordmark.svg          # Wordmark
├── skills/arcas-bot/SKILL.md
├── skills/arcas-bot-approvals/SKILL.md
├── rules/arcasya-layer.mdc
├── commands/ask-arcas-bot.md
├── docs/                        # Grok Bot, Cursor, Cloud Agents, scopes, testing
├── CHANGELOG.md
├── LICENSE                      # MIT
└── README.md
```

`mcp.json` and `.mcp.json` are URL-only on purpose: Agent Plugins forbids secrets in headers, and an empty `Bearer ${ARCASYA_API_KEY}` header would break marketplace OAuth. The Cursor manifest has no `ARCASYA_API_KEY` setting.

## Submission

Submit this public repository at [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin). One submission covers Grok Bot, Cursor, and Grok. For the xAI plugin marketplace catalog, pin a commit from this repo (see [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace)). Publisher terms: [cursor.com/marketplace-publisher-terms](https://cursor.com/marketplace-publisher-terms).

- Cursor and Grok: package notes in [docs/CURSOR.md](docs/CURSOR.md) and [docs/GROK-BOT.md](docs/GROK-BOT.md). Valid `.cursor-plugin/plugin.json` / `.grok-plugin/plugin.json`, committed `assets/logo-plate.png`, public repo, no secrets.
- Claude directory: [claude.ai/admin-settings/directory/submissions/new](https://claude.ai/admin-settings/directory/submissions/new). MCP URL `https://app.arcas.bot/api/mcp/mcp`.
- OpenAI / ChatGPT: [developers.openai.com/plugins/deploy/submission](https://developers.openai.com/plugins/deploy/submission). Universal MCP URL, OAuth, privacy policy, logo.

A reviewer testing guide is [docs/TESTING.md](docs/TESTING.md). Test access is provided on the submission form. This repository does not contain credentials.

Privacy policy: [arcasya.ai/privacy-policy](https://www.arcasya.ai/privacy-policy)
Terms: [arcasya.ai/terms](https://www.arcasya.ai/terms)

## License

MIT. Copyright (c) 2026 ArcasyaAI.
