---
sidebar_position: 1
title: "MCP Server Access & Tokens"
description: "Issue and revoke scoped mcp_live_... tokens for your workspace."
---

# MCP Server Access & Tokens

Workspace owners and admins on **Pro** and **Enterprise** plans can issue scoped `mcp_live_...` tokens from **Workspace → Integrations → MCP Server** (`/workspace/integrations/MCP`).

## Issuing a Token
1. Enter a descriptive label (for example, `Storefront Gateway` or `Local IDE`).
2. Select only the minimum required scopes (`workspace:read`, `taxonomy:read`, `product:draft`, `event:draft`, `content:draft`, etc.).
3. Click **Create Token** and copy the raw `mcp_live_...` key immediately — only its SHA-256 hash is stored on the server.

## Revoking a Token
Click **Revoke** next to any active token in the token list. Revoked tokens are rejected across all Streamable HTTP and `stdio` sessions.

See the full [MCP Server Developer Guide](/docs/sdk/mcp) for IDE snippets and tool schemas.
