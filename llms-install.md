# Install the Vibie MCP server (for AI agents)

Vibie is a hosted server. Do not clone, build or run anything.

1. Ask the user for a Vibie access token. They create it at https://vibie.ai in **Settings**, then **API keys**, under **Vibie access tokens**.
2. Add this entry to the `mcpServers` part of the client's MCP settings file. Keep the entries that are already there.

```json
"vibie": {
  "type": "streamableHttp",
  "url": "https://vibie.ai/api/mcp",
  "headers": {
    "Authorization": "Bearer YOUR_VIBIE_TOKEN"
  },
  "disabled": false
}
```

This format is for Cline. The formats for other clients are in [README.md](README.md).

3. Replace `YOUR_VIBIE_TOKEN` with the user's token.
4. Call `vibie_list_files` with `{"limit": 5}`. The setup works when the answer holds a `files` list. An empty list is fine for a new account.

A `401` answer means the token is wrong, ended or revoked. Three tools instead of five means the token is **Read only**.
