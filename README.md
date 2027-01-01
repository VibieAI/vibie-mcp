# Vibie MCP Server

Connect AI coding agents and MCP-compatible tools directly to your [Vibie](https://vibie.ai) Library and Canvas documents.

Vibie is the self-organizing AI agent. With Vibie's hosted External MCP Server, tools such as Claude Code, Cursor, Codex, and Antigravity can list, search, read, create, and update documents in your Vibie Library using a personal access token.

## Server Endpoint

- **URL:** `https://vibie.ai/api/mcp`
- **Transport:** Streamable HTTP (standard MCP web transport, stateless POST requests)
- **Authentication:** `Authorization: Bearer <your-vibie-access-token>`
- **Rate limit:** 60 requests per minute per token

## Quick Setup

1. Sign in to [Vibie](https://vibie.ai).
2. Open **Settings** and go to **API keys**.
3. Under **Vibie access tokens**, enter a token name, choose **Read only** or **Read and write**, pick an expiry (90 days, 1 year, or Never), and click **Create token**.
4. Click **Copy setup for coding agent** to copy the ready-to-paste client configuration with your live token, or copy the token alone and paste it into one of the client configs below.

Tokens are shown only once at creation. Vibie stores only a SHA-256 hash of each token. You can revoke any token at any time from **Settings → API keys**.

## Client Configuration

### Claude Code

```bash
claude mcp add --transport http vibie https://vibie.ai/api/mcp \
  --header "Authorization: Bearer YOUR_VIBIE_TOKEN"
```

### Cursor, Codex, Antigravity, and other JSON MCP clients

```json
{
  "mcpServers": {
    "vibie": {
      "url": "https://vibie.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_VIBIE_TOKEN"
      }
    }
  }
}
```

## Available Tools

A **Read only** token sees only the three read tools. A **Read and write** token sees all five tools.

| Tool | Access | What it does |
|---|---|---|
| `vibie_list_files` | Read | Lists your newest Library files and Canvas documents, optionally filtered by file type. |
| `vibie_search_files` | Read | Searches Library files by file name, short title, and summary. |
| `vibie_read_file` | Read | Reads the text content and current version number of a text-based Library file. |
| `vibie_create_document` | Read and write | Creates a new Markdown document in your Library (optionally placed in named topics) and returns its ID, version, and link. |
| `vibie_update_document` | Read and write | Updates the content of an editable text file (Markdown, CSV, JSON, HTML, or code). Requires the version number you last read so concurrent edits in Canvas are never silently overwritten. |

## Safety and Version History

- Every update saved through MCP is recorded in the file's History as made by a connected app, keeping earlier versions so any edit can be restored.
- No MCP tool can delete files or upload binary files to your Library.
- Browser sign-in cookies are never accepted on `/api/mcp`, and MCP tokens cannot open any other Vibie route.

## Links

- Website: [https://vibie.ai](https://vibie.ai)
- Help center: [https://vibie.ai/help](https://vibie.ai/help)
- Pricing: [https://vibie.ai/pricing](https://vibie.ai/pricing)
