# Quick Start — Connect to the Teradata Docs MCP Server (Dev)

> **🎯 Goal:** Use the hosted Teradata documentation MCP server — either through the Tera 2.0 UI (primary use case, no setup) or wired directly into your own MCP client in a couple of minutes. No local setup, no Docker, no AWS credentials required — the server is already deployed.

## 🌐 Primary Use Case: Tera 2.0 UI (No Setup Required)

Most users should access the MCP server through the **Tera 2.0 UI**, where it is already integrated as a tool — just log in and start asking questions. No client configuration needed.

**Preprod link**: [tdicam53452pp75.gateway.preprod.cloud.teradata.com/one-td/tera-ui/](https://tdicam53452pp75.gateway.preprod.cloud.teradata.com/one-td/tera-ui/)

Open the link, sign in, and ask a Teradata documentation question — the UI calls `teradata_search` on your behalf through the gateway.

> The sections below are for users who want to wire the MCP server directly into their own client (VS Code, Claude, Cursor, etc.) instead of using the Tera 2.0 UI.

## What You're Connecting To

| | |
|---|---|
| **MCP Endpoint** | `https://dev.helpdesk.vantage.teradatacloud.io/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC 2.0) |
| **Health check** | `https://dev.helpdesk.vantage.teradatacloud.io/health` |
| **Auth** | None (public HTTPS endpoint — approved exemption for the dev ALB) |
| **Tool exposed** | `teradata_search` — semantic search over Teradata documentation with rerank + full content in one call |

The endpoint is backed by an ECS Fargate service behind an ALB, querying an Aurora PostgreSQL + pgvector database seeded from Teradata's Fluid Topics documentation. See [terraform/README.md](terraform/README.md) for the full infrastructure picture.

## ✅ Prerequisites

- An MCP-capable client (VS Code, Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, etc.)
- Network access to `*.helpdesk.vantage.teradatacloud.io` over HTTPS (public internet — no VPN required)

## Tool Reference

`teradata_search`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | Natural language search query |
| `max_results` | integer | no (default `5`) | Number of results to return (1–20) |

---

## 🔌 Add to Your Own MCP Client

Many users access MCP servers through commercial clients, so we provide free access to our documentation search tool. Use the steps below to add it to your client.

*Note: These are standard instructions to onboard any MCP server to your client. You can also check the product documentation for your client (for example, you can also google "How to add MCP server to VSCode") or even ask the client "How to add MCP server" and it should help with your setup.*

### VS Code (Copilot Chat — agent mode)

1. In your workspace (or user settings), create/edit `.vscode/mcp.json`:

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

### Claude Desktop

1. Open **Settings → Connectors → Add custom connector**.
2. Fill in:
   - **Name**: `Teradata Docs`
   - **Server URL**: `https://dev.helpdesk.vantage.teradatacloud.io/mcp`
3. Confirm the safety prompt and save.
4. Start a new chat and ask a Teradata documentation question.

If your organization disabled adding custom connectors from the UI, you can also add the connector manually in `claude_desktop_config.json` (see below).

Go to Settings -> Developer -> Local MCP servers -> Edit Config -> you can add the following snippet to the `mcpServers` section:

```json
  "mcpServers": {
    "teradata-docs": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://dev.helpdesk.vantage.teradatacloud.io/mcp"
      ]
    }
  },
```

*Note: if mcpServers section already exists, just add the `teradata-docs` entry to it. Else, you can add the entire snippet above.*

Save the file and restart Claude Desktop. You should now see the `Teradata Docs` connector available in your list of MCP servers.

Ask claude to specifically call the `teradata_search` tool by saying something like:

```text
Search Teradata documentation for how to create a table.
```

### Claude Code (CLI)

```bash
claude mcp add --transport http teradata-docs https://dev.helpdesk.vantage.teradatacloud.io/mcp
```

Verify with `claude mcp list`.

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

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

### ChatGPT Desktop

> ChatGPT Desktop requires the connector to advertise SSE/HTTP directly — since this endpoint is already public HTTPS, no tunnel (ngrok) is needed.

1. Open **ChatGPT Desktop → Settings → Plugins → Browse Plugins**.
2. Click **+** to create a new plugin/connector.
3. Fill in:
   - **Name**: `Teradata-Docs-MCP`
   - **Connection**: `Server URL`
   - **Server URL**: `https://dev.helpdesk.vantage.teradatacloud.io/mcp`
   - **Authentication**: `No Auth`
4. Confirm **I understand and want to continue**, then **Create**.

### Any other MCP client (generic HTTP config)

Most MCP clients that support the streamable-HTTP transport accept a config shaped like:

```json
{
  "mcpServers": {
    "teradata-docs": {
      "url": "https://dev.helpdesk.vantage.teradatacloud.io/mcp",
      "transport": "http"
    }
  }
}
```

Check your client's docs for the exact key names (`url` vs `serverUrl`, `type` vs `transport`).

---

## ✨ Verify It Works

Ask your client:

```
Search Teradata documentation for how to create a table.
```

You should see the client invoke `teradata_search` and return results with source content.

### Manual verification (curl)

```bash
curl -s https://dev.helpdesk.vantage.teradatacloud.io/health

curl -s -X POST https://dev.helpdesk.vantage.teradatacloud.io/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

The `tools/list` call should return exactly one tool: `teradata_search`.

You can also use [mcp_tests.http](mcp-servers/mcp-pgvector/mcp_tests.http) with the VS Code REST Client extension — it's already pointed at the dev domain.

## Troubleshooting

| Symptom | Likely Cause |
|---|---|
| Connection refused / timeout | Corporate firewall/proxy blocking outbound HTTPS to `*.teradatacloud.io` — try a different network |
| `tools/list` returns empty | Server mid-deployment; retry after a minute or check `/health` |
| Slow first response | ECS auto-scaling may be cold-starting a new task under load |

## What's Next

- **Run it locally instead**: see the main [CONTRIBUTING.md](../CONTRIBUTING.md) for local Docker + SSM tunnel setup against the same Aurora database.
- **Understand the architecture**: [terraform/README.md](../../../terraform/README.md).
- **Report issues**: check `/ecs/helpdesk-mcp` CloudWatch logs or open an issue in this repo.