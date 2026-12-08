# Other clients: Claude Code, Codex, Gemini CLI, Cursor, VS Code, Cline

Not connectable today. Onehub's sign-in page accepts ChatGPT and Claude only, and refuses any other app, so these clients cannot finish signing in. The reasons and what would change it are in [ENDPOINT-NOTES.md](ENDPOINT-NOTES.md).

This page holds the configuration to use once Onehub accepts them. Until then, do not expect these to work.

The server is a standard remote MCP server (Streamable HTTP) with OAuth 2.1, PKCE and dynamic client registration. The OAuth protected resource metadata is at `https://onehub.world/.well-known/oauth-protected-resource/api/mcp`.

| Client | Configuration |
|---|---|
| Claude Code | `claude mcp add --transport http onehub https://onehub.world/api/mcp` then `/mcp` to sign in |
| Codex | `codex mcp add onehub --url https://onehub.world/api/mcp` |
| Gemini CLI | `gemini mcp add --transport http onehub https://onehub.world/api/mcp` |
| Cursor | `{"mcpServers":{"onehub":{"url":"https://onehub.world/api/mcp"}}}` in `.cursor/mcp.json` |
| VS Code | `{"servers":{"onehub":{"type":"http","url":"https://onehub.world/api/mcp"}}}` in `.vscode/mcp.json` |
| Cline | `{"mcpServers":{"onehub":{"url":"https://onehub.world/api/mcp","type":"streamableHttp"}}}` in `cline_mcp_settings.json` |

These commands are the standard ones for each client and have not been run against Onehub, because the sign-in stops them. This page will be tested and updated when the endpoint accepts them.
