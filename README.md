# Daily Ancestor MCP server

Words from old records and genealogy guides for reading historical documents.

Daily Ancestor (https://dailyancestor.com) is free to use. This is its public, read only [Model Context Protocol](https://modelcontextprotocol.io) server. No account, no API key and no sign-in.

**Server URL:** `https://dailyancestor.com/mcp` (Streamable HTTP)

## Tools

- `record_word`: What an old record word or abbreviation means
- `genealogy_guides`: Find a free guide for reading old U.S. records
- `record_word_of_the_day`: Old record word of the day and the daily record to decode

Every answer is a short summary with a link to the full page on Daily Ancestor.

## Add it to your AI assistant

- **Claude** (claude.ai, Desktop): Settings, Connectors, Add custom connector, paste `https://dailyancestor.com/mcp`.
- **Claude Code:** `claude mcp add --transport http daily-ancestor https://dailyancestor.com/mcp`
- **ChatGPT:** Settings, Apps and Connectors, Advanced, Developer mode, then Create, paste `https://dailyancestor.com/mcp` (no authentication).
- **Gemini CLI:** `gemini extensions install https://github.com/learnsomethingdaily/daily-ancestor`
- **Cursor:** add to `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "daily-ancestor": { "url": "https://dailyancestor.com/mcp" } } }
  ```
- **VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:
  ```json
  { "servers": { "daily-ancestor": { "type": "http", "url": "https://dailyancestor.com/mcp" } } }
  ```
- **Any other MCP client:** use `https://dailyancestor.com/mcp` as a Streamable HTTP server.

Also listed in the official MCP Registry as `com.dailyancestor/daily-ancestor`.

## Privacy

The server is read only and keeps no conversation data. See https://dailyancestor.com/privacy.

## Support

https://dailyancestor.com/contact
