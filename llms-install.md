# Installing Inventory Management - ILP (I Love Purchasing MCP Server)

This is a **remote Streamable HTTP MCP server** hosted by **Lancaster Agentic LLC**. No local packages, Docker containers, or environment variables are required.

## Connection Details

- **Server Name:** `ilovepurchasing`
- **Display Title:** `Inventory Management - ILP`
- **Transport:** Streamable HTTP (`streamableHttp` / `http`)
- **URL:** `https://api.ilovepurchasing.com/mcp`
- **Authentication:** OAuth 2.0 + PKCE + Dynamic Client Registration (handled automatically by MCP clients when first connecting)

## Cline Configuration (`cline_mcp_settings.json`)

Add the following entry inside `mcpServers`:

```json
{
  "mcpServers": {
    "ilovepurchasing": {
      "type": "streamableHttp",
      "url": "https://api.ilovepurchasing.com/mcp",
      "disabled": false
    }
  }
}
```

## Roo Code Configuration (`.roo/mcp.json` or `mcp_settings.json`)

```json
{
  "mcpServers": {
    "ilovepurchasing": {
      "type": "streamableHttp",
      "url": "https://api.ilovepurchasing.com/mcp"
    }
  }
}
```

## Cursor / Standard `.mcp.json`

```json
{
  "mcpServers": {
    "ilovepurchasing": {
      "type": "http",
      "url": "https://api.ilovepurchasing.com/mcp"
    }
  }
}
```

## Post-Install Verification

1. Save the configuration file so the MCP client initiates OAuth discovery against `https://api.ilovepurchasing.com/.well-known/oauth-protected-resource/mcp`.
2. Complete OAuth sign-in in the browser prompt (`https://app.ilovepurchasing.com/sign-in`) and connect your ERP or demo workspace.
3. Call `get_purchasing_context` to verify live connectivity and view available vendors and rules.
