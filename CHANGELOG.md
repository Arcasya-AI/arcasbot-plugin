# Changelog

## 2.0.0 — 2027-01-01

Breaking release for the xAI plugin marketplace listing.

- Hosted MCP and OAuth move to `https://app.arcas.bot` (MCP: `https://app.arcas.bot/api/mcp/mcp`). Existing installs must reinstall and sign in again at `https://app.arcas.bot`.
- Plugin `name` and MCP server key rename from `arcasyaai` to `arcas-bot`.
- Skills rename: `run-launchpad` → `arcas-bot`, `launchpad-approvals` → `arcas-bot-approvals`. Command `ask-arcasya` → `ask-arcas-bot`.
- Keywords are brand-scoped only (`arcas bot`, `arcas-bot`, `arcasyaai`, `arcasya`, `intelligence matrix`).
- README adds **Network endpoints and credentials** (no local code/hooks/scripts; OAuth PKCE or optional Bearer API key from Settings → MCP).
- Root `.mcp.json` added so marketplace index generation discovers the hosted MCP server.
- Approvals skill wording: review and reject via OAuth; a person approves. CRM remains read-only.

## 1.2.2 — 2026-12-31

- Repository renamed to [Arcasya-AI/arcasbot-plugin](https://github.com/Arcasya-AI/arcasbot-plugin). Manifest `name` (`arcasyaai`), MCP server key, skill ids, and hosted MCP/OAuth URLs are unchanged so existing installs keep working.
- README refreshed for Arcas Bot product branding ([arcas.bot](https://arcas.bot), [app.arcas.bot](https://app.arcas.bot)); company and privacy stay on arcasya.ai.
- Listing copy says **review approvals** (OAuth clients can read and reject; a person approves in Arcas Bot).
- Local load path documented as `~/.cursor/plugins/local/arcasbot-plugin`.
- `run-launchpad` skill description restores read-only CRM wording.

## 1.2.1 — 2026-12-31

- Storefront product name is **Arcas Bot**; parent company remains **ArcasyaAI**.
- Listing copy leads with Intelligence Matrix, hosted agents and runs, memory, research, and approvals.
- Keywords add `intelligence-matrix`, `approvals`, and `arcas-bot` while keeping research and social.
- Grok Bot install notes cover **Connect apps** → Arcas Bot → Add, plus a short **Try it** prompt list.

## 1.2.0 — 2026-12-08

Listing package for the unified Grok marketplace submission (Grok Bot, Cursor, and Grok).

- Storefront copy across the README, docs, and skills.
- Square listing logo: `assets/logo-plate.png` (512×512) and `assets/logo-plate.svg`. The official mark is white on navy. `assets/logo.svg` uses that same mark with an explicit white fill on a navy plate. Manifest `logo` fields point at the plate.
- Default public scopes match the platform grant, including `agents:write`, `research:read`, `research:run`, and `social:write`.
- Research tools and agent-management tools are documented.
- Social Toolkit posting and media upload (`social_media_upload_init`, `social_media_upload_complete`, `social_media_import_url`) are on the default grant for every connected user.
- The server card lists the 14 default public scopes. Public discovery lists those scopes.
- API keys are created in Settings → MCP: `https://secure.arcasya.ai/launchpad?settings=mcp`.
- Submission points at `https://grok.com/marketplace/submit-a-plugin`.
- Reviewer guide: `docs/TESTING.md`. Test access is provided on the submission form.

## 1.1.0

- Public scope snapshot for agents, runs, chat, memory, matrix, read-only CRM, and read-only social.
- Skills for handing off work and reading approval holds.

## 1.0.1

- OAuth-only marketplace `mcp.json` (URL only, no empty Authorization header).

## 1.0.0

- First public connector package for the hosted ArcasyaAI MCP server.
