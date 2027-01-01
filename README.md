# Vibie MCP Server

Connect your AI coding agent to your [Vibie](https://vibie.ai) Library and Canvas documents.

Vibie is the self-organizing AI agent. This is its hosted MCP server. With it, Claude Code, Cursor, Codex, VS Code, Cline and Antigravity can list, search, read, create and update documents in your Vibie Library.

Vibie runs the server, so there is nothing to install. You need a Vibie account and an access token.

| | |
|---|---|
| **Server address** | `https://vibie.ai/api/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | `Authorization: Bearer YOUR_VIBIE_TOKEN` |
| **Limit** | 60 requests per minute for each token |
| **MCP Registry name** | `io.github.VibieAI/vibie-mcp` |

## Get a token

1. Sign in to [Vibie](https://vibie.ai).
2. Open **Settings**, then **API keys**.
3. Under **Vibie access tokens**, name the token. Choose **Read only** or **Read and write**, and choose when it ends: 90 days, 1 year or never.
4. Click **Create token**.
5. Click **Copy setup for coding agent** and paste the text into your agent. You can also copy only the token and use a setup below.

Vibie shows the token once. You can revoke it at any time in the same place.

## Set up your client

Replace `YOUR_VIBIE_TOKEN` with your token. Keep the token out of files that you share or commit.

### Claude Code

```bash
claude mcp add --transport http vibie https://vibie.ai/api/mcp \
  --header "Authorization: Bearer YOUR_VIBIE_TOKEN"
```

### Cursor

Add this to `~/.cursor/mcp.json`:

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

### Codex

Save the token in an environment variable named `VIBIE_TOKEN`. Then add this to `~/.codex/config.toml`:

```toml
[mcp_servers.vibie]
url = "https://vibie.ai/api/mcp"
bearer_token_env_var = "VIBIE_TOKEN"
```

### VS Code

Add this to `.vscode/mcp.json`. VS Code asks for the token the first time.

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "vibie-token",
      "description": "Vibie access token",
      "password": true
    }
  ],
  "servers": {
    "vibie": {
      "type": "http",
      "url": "https://vibie.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:vibie-token}"
      }
    }
  }
}
```

### Cline

Add this to Cline's MCP settings file. The `type` line is needed.

```json
{
  "mcpServers": {
    "vibie": {
      "type": "streamableHttp",
      "url": "https://vibie.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_VIBIE_TOKEN"
      },
      "disabled": false
    }
  }
}
```

### Antigravity

Add this to `~/.gemini/config/mcp_config.json`. Antigravity uses `serverUrl`, not `url`.

```json
{
  "mcpServers": {
    "vibie": {
      "serverUrl": "https://vibie.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_VIBIE_TOKEN"
      }
    }
  }
}
```

### Check that it works

Ask your agent: "List my newest Vibie files." It should call `vibie_list_files` and show file names from your Library.

## Tools

A **Read only** token shows the first three tools. A **Read and write** token shows all five.

| Tool | Access | What it does | Inputs |
|---|---|---|---|
| `vibie_list_files` | Read | Lists your newest Library files and Canvas documents. | `limit` (1 to 100, default 20), `fileType` |
| `vibie_search_files` | Read | Finds files by words in the file name, short title or summary. It does not search the text inside files. | `query` (required), `limit` (1 to 50, default 20) |
| `vibie_read_file` | Read | Returns the text and current version of one file. | `fileId` (required) |
| `vibie_create_document` | Read and write | Creates a Markdown document and returns its ID, version and link. A file name that ends in another text type, such as .csv, creates that type. | `fileName` (required), `content`, `topicNames` |
| `vibie_update_document` | Read and write | Replaces the whole text of a document, CSV, JSON, HTML or code file. Interactive apps made by Vibie cannot be updated. | `fileId`, `content`, `expectedVersion` (all required) |

An update must carry the version that the agent last read. If the document changed since then, nothing is saved and the agent reads it again first. Earlier text stays in the file's History, so you can bring it back.

`topicNames` uses only topics that are already pinned in your Vibie. Other names are left out.

There are no tools that delete files or upload pictures.

## If something goes wrong

| Answer | Meaning | What to do |
|---|---|---|
| `401` | The token is missing, wrong, ended or revoked. | Create a new token in **Settings**, then **API keys**. |
| `429` | More than 60 requests in one minute. | Wait a minute and try again. |
| `503` | Vibie could not check the account for a moment. | Try again shortly. |
| `VERSION_CONFLICT` | The document changed after the agent read it. | Read the file again, then update it. |
| `NOT_FOUND` | No file with this ID in your Library. | List or search again and use the ID from the answer. |
| `INVALID_INPUT` | The file has no text to read or change, or an input is wrong. | Use a text file, and check the inputs. |
| `STORAGE_FULL` | Your Vibie storage is full. | Free some space in Vibie, then try again. |
| `INTERNAL` | Something failed in Vibie. | Try again. If it happens again, write to us. |
| Only three tools appear | The token is **Read only**. | Create a **Read and write** token. |

## Help and links

- Questions and problems: [open an issue](https://github.com/VibieAI/vibie-mcp/issues) or write to support@vibie.ai
- Website: [vibie.ai](https://vibie.ai)
- Help center: [vibie.ai/help](https://vibie.ai/help)
- Plans: [vibie.ai/pricing](https://vibie.ai/pricing)

## License

The files in this repository use the [MIT License](LICENSE). Vibie itself is a hosted service.
