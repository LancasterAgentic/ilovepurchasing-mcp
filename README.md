# Inventory Management - ILP (I Love Purchasing MCP Server)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lancasteragentic-ilovepurchasing-mcp-c74db2a5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lancasteragentic-ilovepurchasing-mcp-c74db2a5)

<p align="left">
  <img src="https://ilovepurchasing.com/logo.png" alt="I Love Purchasing Logo" width="72" height="72" />
</p>

**Inventory Management For SMBs** — Official hosted Streamable HTTP Model Context Protocol (MCP) server for **[I Love Purchasing](https://ilovepurchasing.com)** by **Lancaster Agentic LLC** (*Sarasota, FL, United States*).

- **Remote MCP Endpoint:** `https://api.ilovepurchasing.com/mcp`
- **Transport:** Streamable HTTP (no local runtime, no `npx`, no Docker required)
- **Authentication:** OAuth 2.0 + PKCE (`S256`) + Dynamic Client Registration (DCR)
- **Website:** https://ilovepurchasing.com
- **Support & Docs:** https://ilovepurchasing.com/support
- **Privacy Policy:** https://ilovepurchasing.com/privacy
- **Terms of Service:** https://ilovepurchasing.com/terms

> *Independent third-party integration by I Love Purchasing (Lancaster Agentic LLC) — not affiliated with or endorsed by any listed ERP or inventory software vendor. Vendor listing or brand removal requests: [legal@lancasteragentic.com](mailto:legal@lancasteragentic.com) (24–48h response).*

---

## Overview

Stop exporting data and manually creating spreadsheets each week for purchasing inventory.

**I Love Purchasing** allows you to run comprehensive demand forecasting and inventory purchasing right inside your AI assistant.

This MCP server allows Claude, ChatGPT, Grok, Town, Cursor, VS Code / GitHub Copilot, Windsurf, Cline, Roo Code, and any MCP-compatible AI client to read your ERP data, sales history, stock on hand, and open purchase orders, and helps you create purchase orders directly in supported systems (or export ready-to-import buy lists). It handles seasonality, automated lead times, safety stock, PO ETAs, demand changes, dead stock, and much more.

**I Love Purchasing connects to 79 verified Native-PO ERP and inventory management platforms** — including QuickBooks Online, QuickBooks Desktop, Microsoft Dynamics 365 Business Central, Xero, Odoo, Zoho Inventory, Zoho Books, Acumatica, Lightspeed Retail (X-Series), Lightspeed Retail (R-Series), Infor CloudSuite Industrial, Infor CloudSuite Food & Beverage, Cin7 Core, Cin7 Omni, Unleashed Software, Linnworks, ERPNext, ShipHero, Descartes Sellercloud, MaintainX, Fleetio, Veeqo, Katana, inFlow Inventory, Epos Now, Loyverse POS, SOS Inventory, Ordoro, Megaventory, MRPeasy, Holded, SKULabs, Flxpoint, Heartland Retail, Dolibarr ERP, Order Time, Zenventory, Mintsoft, BoxHero, InvenTree, Cetec ERP, UpKeep CMMS, Limble CMMS, Current RMS, Zuper, Oracle NetSuite, Sage Intacct, MYOB, and more.

**Safety boundary:** Each company's data is isolated to authorized workspace members, with per-person `Off`, `Read-Only`, or `Read & Write` permissions configured by workspace admins. **I Love Purchasing never pays invoices, moves money, emails vendors, or sends purchase orders to vendors.**

---

## Installation Guides

### Claude (Web, Desktop, Mobile & Claude Code)

- **Claude Web / Desktop / Mobile:** Open **Settings → Connectors → Add custom connector** (or install from the Claude Connectors Directory), enter:
  - **Name:** `Inventory Management - ILP`
  - **Remote MCP Server URL:** `https://api.ilovepurchasing.com/mcp`
  - Click **Connect** and complete OAuth sign-in.
- **Claude Code CLI:**
  ```bash
  claude mcp add --transport http ilovepurchasing https://api.ilovepurchasing.com/mcp
  ```

### ChatGPT

- Open **ChatGPT → Apps / Connectors** (or **Settings → Connectors → Create** in Developer Mode), connect **Inventory Management - ILP** (`https://api.ilovepurchasing.com/mcp`), and sign in via OAuth.

### Grok

- Open **Grok → Settings → Integrations / MCP Servers → Add Remote MCP Server**, enter `https://api.ilovepurchasing.com/mcp`, and authorize via OAuth.

### Town

- Open **Town → Connections / MCP**, add remote MCP URL `https://api.ilovepurchasing.com/mcp`, and complete OAuth sign-in.

### Cursor

Add to `~/.cursor/mcp.json` or project `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "ilovepurchasing": {
      "url": "https://api.ilovepurchasing.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json` (or User Settings `mcp.json`):

```json
{
  "servers": {
    "ilovepurchasing": {
      "type": "http",
      "url": "https://api.ilovepurchasing.com/mcp"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "ilovepurchasing": {
      "serverUrl": "https://api.ilovepurchasing.com/mcp"
    }
  }
}
```

### Cline & Roo Code

Add to your Cline `cline_mcp_settings.json` or Roo Code `.roo/mcp.json` / `mcp_settings.json`:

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

*(See [`llms-install.md`](https://github.com/LancasterAgentic/ilovepurchasing-mcp/blob/main/llms-install.md) for automated AI-agent installation instructions.)*

### Any Streamable HTTP MCP Client

Point your MCP client at `https://api.ilovepurchasing.com/mcp`. The server advertises standard OAuth 2.0 / 2.1 metadata at:
- Protected Resource Metadata: `https://api.ilovepurchasing.com/.well-known/oauth-protected-resource/mcp`
- Authorization Server Metadata: `https://api.ilovepurchasing.com/.well-known/oauth-authorization-server`

---

## Available Tools (10)

Every tool declares explicit MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`). For `Read-Only` workspace members, `write_purchase_order` is automatically omitted.

| # | Tool Name | Access | Description |
|---:|---|---|---|
| 1 | `get_purchasing_context` | Read-Only | Reads workspace ERP sync status, vendors, active purchasing rules summary, and open proposals. |
| 2 | `run_purchasing_analysis` | Analysis | Runs deterministic reorder analysis by vendor, warehouse, category, or catalog (with optional what-if growth) and returns a clickable proposal review link. |
| 3 | `query_analysis_rows` | Read-Only | Filters, sorts, and paginates analysis rows or fetches item-level forecast explanations and sales history. |
| 4 | `read_purchase_orders` | Read-Only | Reads open and overdue POs, inspects historical closed POs, or compares incoming vendor order confirmations against open POs. |
| 5 | `write_purchase_order` | Read & Write | Creates a purchase order from a reviewed proposal or updates confirmed open PO lines in the connected ERP on explicit approval. |
| 6 | `publish_proposal` | Workspace | Saves a reviewable proposal snapshot with optional per-SKU notes, overrides, or curated summaries. |
| 7 | `get_proposal_diff` | Read-Only | Reads exact buyer edits (quantity, skip, vendor) and current revision on a published proposal. |
| 8 | `list_purchasing_rules` | Read-Only | Lists active durable purchasing rules (lead times, safety stock, minimums, case packs, skipped items). |
| 9 | `manage_purchasing_rules` | Workspace | Saves, batch-updates (up to 50), or deletes durable purchasing rules applied to future runs. |
| 10 | `send_feedback` | Feedback | Submits a product suggestion or bug report to the I Love Purchasing team (modifies no business records). |

### Example Prompts

- *"What should I reorder from my top vendor this week?"*
- *"Which items are running low or at risk of stockout in the next 30 days?"*
- *"Why did you recommend 6 units of SKU MWD162? Show me the sales history."*
- *"What if sales of every product from this vendor grow 10%?"*
- *"Show me all open and overdue purchase orders by vendor."*

---

## Supported Native-PO ERPs & Inventory Systems (79 Verified)

I Love Purchasing supports **79 verified commercial auto-setup Native-PO ERP and inventory systems** (45 Tier 0 built + 34 Tier 1 verified direct native PO creation APIs):

- **Tier 0 Built (45):** Acumatica, BoxHero, Cetec ERP, Cin7 Core, Cin7 Omni, Current RMS, Descartes Sellercloud, Dolibarr ERP, Epos Now, ERPNext, Fleetio, Flourish Software, Flxpoint, Heartland Retail, Holded, inFlow Inventory, InvenTree, Katana, Lightspeed Retail (R-Series), Lightspeed Retail (X-Series), Limble CMMS, Linnworks, Loyverse POS, MaintainX, Megaventory, Microsoft Dynamics 365 Business Central, Mintsoft, MRPeasy, MyGadgetRepairs, Odoo, Order Time, Ordoro, QuickBooks Desktop, QuickBooks Online, RepairDesk, ShipHero, SKULabs, SOS Inventory, Unleashed Software, UpKeep CMMS, Veeqo, Zenventory, Zoho Books, Zoho Inventory, Zuper.
- **Tier 1 Verified Native-PO APIs (34):** Apicbase, BatchBoost, BigChange, CRIBWISE, Fiddle, Frostbyte Pro, Gem Logic, Infor CloudSuite Food & Beverage, Infor CloudSuite Industrial, InventoryMod, LithosPOS, Miridia, MYOB, MyRepairApp, NutraSoft, Oracle NetSuite, Otiox, Ply, Qoyod, Retail Express, Sage Intacct, SalesBinder, Simple RFID, Stockpilot, Stockra, Stockroom, Syncro, Tightly, Tire Base, Tracktile, VibePOS, Vinsight, WholeCell, Xero.

Full machine-readable compatibility catalog: [`LancasterAgentic/ilovepurchasing`](https://github.com/LancasterAgentic/ilovepurchasing/blob/main/docs/supported-erps.md).

---

## Pricing

- **Free for businesses with $5M or less in annual purchase orders** ($0, unlimited teammates, no credit card required).
- **Over $5M/yr in annual purchase orders:** 14-day full-access free trial (no credit card required), with an option to purchase a one-time lifetime license.

Details: [https://ilovepurchasing.com/#pricing](https://ilovepurchasing.com/#pricing)

---

## Security, Privacy & Legal

- **Authentication:** OAuth 2.0 + PKCE (`S256`) + Dynamic Client Registration.
- **Permissions:** Workspace admins assign per-person `Off`, `Read-Only`, or `Read & Write` access.
- **Isolation:** Each company's data is isolated to authorized workspace members; customer credentials are encrypted at rest; zero AI model training on customer data.
- **Trust Center:** [Security](https://ilovepurchasing.com/security) · [Privacy Policy](https://ilovepurchasing.com/privacy) · [Terms of Service](https://ilovepurchasing.com/terms) · [Support](https://ilovepurchasing.com/support)
- **Contact:** [support@ilovepurchasing.com](mailto:support@ilovepurchasing.com) · Security: [security@lancasteragentic.com](mailto:security@lancasteragentic.com) · Brand / Vendor Removal: [legal@lancasteragentic.com](mailto:legal@lancasteragentic.com)
- **Operator:** **Lancaster Agentic LLC** (*Sarasota, FL, United States*)

---

## License

Documentation and manifest files in this repository are licensed under the [MIT License](https://github.com/LancasterAgentic/ilovepurchasing-mcp/blob/main/LICENSE).
