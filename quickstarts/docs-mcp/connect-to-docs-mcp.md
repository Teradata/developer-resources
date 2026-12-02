---
ft:originId: connect-to-docs-mcp
ft:lastEdition: "2026-12-02"
ft:description: How to use the Teradata Docs MCP Server to search documentation in AI apps
keywords: [docs, knowledge base, mcp, content, Claude, VS Code]
author: Teradata Product Knowledge
resourceid: "docs-mcp"
---

# Connect to the Teradata Docs MCP Server

You can search and interact with Teradata documentation via the public Teradata Docs MCP server. When you connect to this server with any AI client app that supports MCP connections, such as Claude, VS Code, and Cursor, you allow your preferred AI workspace to use the context in Teradata documentation. 

For example, you can:

- Search Teradata product documentation and receive natural language answers and citations.
- Build AI workflows from trusted documentation context, such as creating your own agent skills.
- Interact with Teradata documentation directly via common AI client apps and MCP-aware tools

## Connection Requirements

You need:

- A client that supports the MCP protocol such as Claude, VS Code, or Cursor
- Internet access from your local computer

## Connect to the Teradata Docs MCP Server
  
=== "Claude"

    1. Open **Settings → Connectors → Add custom connector**.
    1. In the **Name** field, enter `Teradata Docs`.
    1. In the **Server URL** field, enter `https://docs-mcp.teradata.com/mcp`.
    1. Confirm the safety prompt and save.

    You can also add the connector manually in via developer settings by editing `claude_desktop_config.json`.

    1. Make sure you have node.js installed in your local developer environment.
    1. Go to **Settings → Developer → Local MCP servers → Edit Config** and add the following snippet to the `mcpServers` object:

          ```json
            "mcpServers": {
              "teradata-docs": {
                "command": "npx",
                "args": [
                  "-y",
                  "mcp-remote",
                  "https://docs-mcp.teradata.com/mcp"
                ]
              }
            }
          ```

    Save the file and restart Claude Desktop. You should now see the `Teradata Docs` connector available in your list of MCP servers.

    Ask Claude to specifically call the `teradata_docs_search` tool by saying something like:

    ```
    Search Teradata documentation for how to create a table.
    ```

=== "VS Code"

    1. In your workspace (or user settings), create or edit `.vscode/mcp.json`:

          ```json
          {
            "servers": {
              "teradata-docs": {
                "type": "http",
                "url": "https://docs-mcp.teradata.com/mcp"
              }
            }
          }
          ```
   
    1. Open the Command Palette and go to **MCP: List Servers** → Select **teradata-docs** → **Start**.
    1. In Copilot Chat, ask a Teradata documentation question. Copilot will invoke `teradata_docs_search` automatically. 

=== "Cursor"

    Add the following to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

    ```json
    {
      "mcpServers": {
        "teradata-docs": {
          "url": "https://docs-mcp.teradata.com/mcp"
        }
      }
    }
    ```

    Reload Cursor, then enable the `teradata-docs` server via **Settings → MCP**.

=== "ChatGPT Desktop"

    > ChatGPT Desktop requires the connector to advertise SSE/HTTP directly — since this endpoint is already public HTTPS, no tunnel (ngrok) is needed.

    1. Open **ChatGPT Desktop → Settings → Plugins → Browse Plugins**.
    1. Select **+** to create a new plugin/connector.
    1. In the **Name** field, enter `Teradata-Docs-MCP`.
    1. In the **Connection** field, select `Server URL`.
    1. In the **Server URL** field: `https://docs-mcp.teradata.com/mcp`.
    1. In the **Authentication**, select `No Auth`.
    1. Select **I understand and want to continue**, and then **Create**.

=== "Tera"

    In most environments, the Docs MCP is available with Tera by default. To confirm it's available and enabled, sign in to AI Studio, open the Tera app, and then go to **Settings** > **Connectors**. 

    If you do not see the Docs MCP, ask your Teradata administrator add it manually.

## MCP Server Endpoint and Tools Reference

| Endpoint Detail | Value |
| ---------------- | -------------------------------------------------------------------------------------------- |
| **MCP Endpoint** | `https://docs-mcp.teradata.com` |
| **Transport** | Streamable HTTP (JSON-RPC over HTTP) |
| **Authentication** | None. This MCP server and its tools are public |
| **Tools** | `teradata_docs_search` — semantic search of the Teradata documentation |

The `teradata_docs_search` tool includes these parameters:

| Parameter     | Type    | Required         | Description                        |
| ------------- | ------- | ---------------- | ---------------------------------- |
| `query`       | string  | yes              | Natural language search query      |
| `max_results` | integer | no (default `5`) | Number of results to return (1–20) |

## Test the Docs MCP Connection

Prompt your AI client about Teradata, for example:

```text
Search Teradata documentation for how to create a table.
```

You should see the client invoke the `teradata_docs_search` tool and return results with source content.

### Manual Verification Using Curl

```bash
curl -s https://docs-mcp.teradata.com/health

curl -s -X POST https://docs-mcp.teradata.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

The `tools/list` call should return exactly one tool: `teradata_docs_search`.

## Documentation Scope and Update Frequency

Keep the following in mind:

- The Docs MCP server syncs with docs.teradata.com every six hours.
- Documentation that has not been updated in the last four years is excluded from search.
- Only publicly available documentation is available.


## Troubleshooting

| Symptom                      | Likely Cause                                                                                       |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| Connection refused / timeout | Corporate firewall/proxy blocking outbound HTTPS. Try a different network |
| `tools/list` returns empty   | Server mid-deployment; retry after a minute or check `/health`                                     |
