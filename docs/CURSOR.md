# Cursor

Dated 2027-01-01.

## Local load

Copy this repo to `~/.cursor/plugins/local/arcasbot-plugin` and reload Cursor. The server name Cursor shows is `plugin-arcas-bot-arcas-bot`.

## Deeplink

```text
cursor://anysphere.cursor-deeplink/mcp/install?name=arcas-bot&config=BASE64
```

`BASE64` is the standard base64 of `{"url":"https://app.arcas.bot/api/mcp/mcp"}`. Settings → MCP builds that link for the current host. The marketplace plugin URL stays `https://app.arcas.bot/api/mcp/mcp`.

No `Authorization` header. Cursor runs OAuth.

## Submit

Submit this repository at [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin). That one listing is the door for Cursor, the CLI, Cloud Agents, and Grok Bot. Publisher terms: [cursor.com/marketplace-publisher-terms](https://cursor.com/marketplace-publisher-terms).

After install, type `@` to attach the connector and `/` for a skill.
