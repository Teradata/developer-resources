---
ft:originId: connect-to-docs-mcp
ft:lastEdition: "2026-10-07"
ft:description: How to use the Teradata Docs MCP Server to search documentation in AI apps
keywords: [docs, knowledge base, mcp, content, Claude, VS Code]
author: Teradata Product Knowledge and Engineering
---

# Connect to the Teradata Docs MCP Server

You can search and interact with Teradata documentation via the public Teradata Docs MCP server. When you connect to this server with any AI client app that supports MCP connections, such as Claude, VS Code, and Cursor, you allow your preferred AI tools to search Teradata documentation. Key features include:

- Semantic search across Teradata product documentation
- Up-to-date documentation context directly from Teradata
- Compatibilty with common AI client apps and MCP-aware tools
- AI agent responses that link to Teradata documentation for more information.

## Prerequisites

- An MCP-capable client app such as VS Code, Claude, Cursor, or Cursor
- Internet access from your local computer


## Connect to the Teradata Docs MCP Server

=== "Tera"

    The Docs MCP is built in to Tera by default.

=== "Claude"

    1. Open **Settings → Connectors → Add custom connector**.
    2. Fill in:
       - **Name**: `Teradata Docs`
       - **Server URL**: `https://dev.helpdesk.vantage.teradatacloud.io/mcp`
    3. Confirm the safety prompt and save.
    4. Start a new chat and ask a Teradata documentation question.

    If your organization disabled adding custom connectors from the UI, you can also add the connector manually in `claude_desktop_config.json`.

    Go to **Settings → Developer → Local MCP servers → Edit Config** and add the following snippet to the `mcpServers` section:

    ```json
    {
      "mcpServers": {
        "teradata-docs": {
          "command": "npx",
          "args": [
            "-y",
            "mcp-remote",
            "https://dev.helpdesk.vantage.teradatacloud.io/mcp"
          ]
        }
      }
    }
    ```

    !!! note
        If the `mcpServers` section already exists, add the `teradata-docs` entry to it. Otherwise, add the entire snippet above.

    Save the file and restart Claude Desktop. You should now see the `Teradata Docs` connector available in your list of MCP servers.

    Ask Claude to specifically call the `teradata_search` tool by saying something like:

    ```text
    Search Teradata documentation for how to create a table.
    ```

=== "VS Code"

    1. In your workspace (or user settings), create or edit `.vscode/mcp.json`:

    ```json
    {
      "servers": {
        "teradata-docs": {
          "type": "http",
          "url": "https://dev.helpdesk.vantage.teradatacloud.io/mcp"
        }
      }
    }
    ```
   
    2. Open the Command Palette → `MCP: List Servers` → select `teradata-docs` → **Start**.
    3. In Copilot Chat (agent mode), ask a Teradata documentation question — Copilot will invoke `teradata_search` automatically. 

=== "Cursor"

    Add the following to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

    ```json
    {
      "mcpServers": {
        "teradata-docs": {
          "url": "https://dev.helpdesk.vantage.teradatacloud.io/mcp"
        }
      }
    }
    ```

    Reload Cursor, then enable the `teradata-docs` server under **Settings → MCP**.

== "ChatGPT Desktop"

  > ChatGPT Desktop requires the connector to advertise SSE/HTTP directly — since this endpoint is already public HTTPS, no tunnel (ngrok) is needed.

  1. Open **ChatGPT Desktop → Settings → Plugins → Browse Plugins**.
  2. Click **+** to create a new plugin/connector.
  3. Fill in:
    - **Name**: `Teradata-Docs-MCP`
    - **Connection**: `Server URL`
    - **Server URL**: `https://dev.helpdesk.vantage.teradatacloud.io/mcp`
    - **Authentication**: `No Auth`
  4. Confirm **I understand and want to continue**, then **Create**.


## MCP Server Endpoint and Tools Reference

|                  |                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------- |
| **MCP Endpoint** | `https://dev.helpdesk.vantage.teradatacloud.io/mcp`                                         |
| **Transport**    | Streamable HTTP (JSON-RPC over HTTP)                                                        |
| **Authentication** | None: this MCP server and tools are public                                                  |
| **Tools** | `teradata_search` — semantic search of Teradata documentation                               |



`teradata_search` includes these parameters:

| Parameter     | Type    | Required         | Description                        |
| ------------- | ------- | ---------------- | ---------------------------------- |
| `query`       | string  | yes              | Natural language search query      |
| `max_results` | integer | no (default `5`) | Number of results to return (1–20) |


## ✨ Testing the Docs MCP Connection

Prompt your AI client about Teradata, for example:

```text
Search Teradata documentation for how to create a table.
```

You should see the client invoke the `teradata_search` tool and return results with source content.

### Manual verification (curl)

```bash
curl -s https://dev.helpdesk.vantage.teradatacloud.io/health

curl -s -X POST https://dev.helpdesk.vantage.teradatacloud.io/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

The `tools/list` call should return exactly one tool: `teradata_search`.

You can also use the VS Code REST Client extension against the dev domain to exercise the MCP endpoint.

## Troubleshooting

| Symptom                      | Likely Cause                                                                                       |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| Connection refused / timeout | Corporate firewall/proxy blocking outbound HTTPS to `*.teradatacloud.io` — try a different network |
| `tools/list` returns empty   | Server mid-deployment; retry after a minute or check `/health`                                     |
| Slow first response          | ECS auto-scaling may be cold-starting a new task under load                                        |
