---
sidebar_position: 5
title: "MCP Server (AI Agents)"
description: "Connect AI agents, IDEs, and custom gateways to AVCI CMS using the multi-tenant Model Context Protocol (MCP) server."
---

# AVCI CMS MCP Server

AVCI CMS provides a multi-tenant **Model Context Protocol (MCP)** layer so AI agents, developer IDEs (Claude Desktop, Cursor, Antigravity, Gemini CLI), and external gateways can safely inspect workspace context and create **DRAFT** catalog or content items without direct database access.

## Connection Modes

### 1. Remote Streamable HTTP (Recommended for Gateways & Cloud Agents)
- **Endpoint:** `https://mcp.avcicms.com/mcp`
- **Authentication:** Single scoped bearer token (`Authorization: Bearer mcp_live_...`) — no extra tenant headers required.

```http
POST https://mcp.avcicms.com/mcp
Authorization: Bearer mcp_live_your_token_here
Content-Type: application/json
Accept: application/json, text/event-stream
```

### 2. Local `stdio` Bridge (`@avci-cms/mcp-server`)
Use the official lightweight `stdio` bridge for local desktop IDEs and CLI agents:

```json
{
  "mcpServers": {
    "avci-cms": {
      "command": "npx",
      "args": ["-y", "@avci-cms/mcp-server"],
      "env": {
        "AVCI_MCP_TOKEN": "mcp_live_your_token_here"
      }
    }
  }
}
```

## Built-in Safety Guardrails
- **Human-in-the-Loop Only:** Write tools strictly create `DRAFT` items and **never** accept `status: "PUBLISHED"`.
- **Approval Workflow:** Submitting a draft transitions `DRAFT` → `PENDING_APPROVAL` and notifies workspace admins.
- **No Destructive Operations:** Permanent delete, finance/payouts, role changes, and workspace settings are excluded from MCP scopes.
- **Merchant Isolation:** Merchant-scoped sessions can only read and update drafts belonging to their own verified `merchantId`.

## Available Tools

| Tool | Required Scope | Description |
| :--- | :--- | :--- |
| `get_workspace_context` | `workspace:read` | Returns workspace identity, default language, and editorial guide. |
| `get_taxonomy_and_attributes` | `taxonomy:read` | Returns compact category tree (`id`, `path`) and attributes for `product` or `event`. |
| `search_dictionary_terms` | `dictionary:read` | Searches workspace dictionary entries for automatic term linking. |
| `resolve_merchant_by_phone` | `merchant:read` | Resolves an SMS-verified E.164 phone number to an active merchant. |
| `upload_media` | `media:upload` | Uploads base64 product/event imagery (≤ 10 MB) to AVCI CMS media/CDN. |
| `list_merchant_drafts` | `product:read` | Lists current `DRAFT` products for a merchant. |
| `create_product_draft` | `product:draft` | Creates a new `DRAFT` product with attributes, media, and SEO fields. |
| `update_product_draft` | `product:draft` | Updates an existing `DRAFT` product owned by the merchant. |
| `submit_draft_for_approval` | `product:submit` | Moves a `DRAFT` product to `PENDING_APPROVAL` and notifies operations. |
| `list_merchant_event_drafts` | `event:read` | Lists current `DRAFT` events for a merchant. |
| `create_event_draft` | `event:draft` | Creates a new `DRAFT` event/workshop. |
| `update_event_draft` | `event:draft` | Updates an existing `DRAFT` event owned by the merchant. |
| `submit_event_draft_for_approval` | `event:submit` | Moves a `DRAFT` event to `PENDING_APPROVAL` and notifies operations. |
| `create_content_draft` | `content:draft` | Creates a `DRAFT` item in `blog`, `news`, `page`, or `dictionary`. |
| `update_content_draft` | `content:draft` | Updates an existing `DRAFT` content item. |

## Read-Only Resources
- `avci://workspace/profile`
- `avci://workspace/editorial-guide`
- `avci://workspace/taxonomy/product`
- `avci://workspace/taxonomy/event`
