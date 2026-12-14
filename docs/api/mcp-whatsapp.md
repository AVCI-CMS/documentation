---
sidebar_position: 10
title: "MCP, WhatsApp & SMS Phone Verification API"
description: "REST API reference for SMS phone verification, merchant WhatsApp authorization, MCP token management, and Meta webhook endpoints."
---

# MCP, WhatsApp & SMS Phone Verification API

## 1. Auth SMS Phone Verification
- `POST /api/v1/admin/auth/send-phone-verification` (`auth()`)
  - Body: `{ "phone": "+905321234567" }` (optional; falls back to user profile mobile number)
  - Enforces E.164 normalization, 60-second resend cooldown, and 5 SMS/hour per phone.
  - **Enterprise Plan:** Automatically falls back to the platform Verimor SMS account if the workspace has not configured its own SMS integration.
- `POST /api/v1/admin/auth/verify-phone` (`auth()`)
  - Body: `{ "otp": "123456", "phone": "+905321234567" }`
  - Max 5 verification attempts per OTP. Sets `isPhoneVerified: true`, `phoneVerifiedAt`, and `phoneE164`.

## 2. Merchant Authorized WhatsApp Phones
- `GET /api/v1/merchant/management/settings/:_id/whatsapp` (`auth('merchant:view')`)
- `PUT /api/v1/merchant/management/settings/:_id/whatsapp` (`auth('merchant:edit')`) — `{ "enabled": true }`
- `POST /api/v1/merchant/management/settings/:_id/whatsapp/send-otp` (`auth('merchant:edit')`) — `{ "phone": "+905321234567", "label": "Artisan" }`
- `POST /api/v1/merchant/management/settings/:_id/whatsapp/verify-otp` (`auth('merchant:edit')`) — `{ "phone": "+905321234567", "otp": "123456" }`
- `DELETE /api/v1/merchant/management/settings/:_id/whatsapp/phones/:phone` (`auth('merchant:edit')`)
- `POST /api/v1/merchant/management/resolve-by-phone` (`auth('merchant:view')`) — Resolves **SMS-verified** phone numbers only.

## 3. MCP Server Management (Pro & Enterprise)
- `GET /api/v1/mcp/management/tokens` (`auth('workspace:settings')`)
- `POST /api/v1/mcp/management/tokens` (`auth('workspace:settings')`) — `{ "label": "Gateway", "scopes": ["product:draft", ...] }` (returns raw `mcp_live_...` once)
- `DELETE /api/v1/mcp/management/tokens/:tokenId` (`auth('workspace:settings')`)
- `POST /api/v1/mcp/introspect` (Internal `x-mcp-internal-secret`)

## 4. Managed WhatsApp Business Cloud API
- `GET /api/v1/integration/whatsapp` (`auth('workspace:settings')`)
- `PUT /api/v1/integration/whatsapp` (`auth('workspace:settings')`)
- `GET /api/v1/integration/whatsapp/webhook/:workspaceId` (Meta webhook challenge handshake)
- `POST /api/v1/integration/whatsapp/webhook/:workspaceId` (Meta webhook receiver, `X-Hub-Signature-256` verified)

## 5. Draft Approval Transitions
- `POST /api/v1/product/management/:_id/submit-approval` (`auth('product:edit')`) — `DRAFT` → `PENDING_APPROVAL` + operations notification.
- `POST /api/v1/event/management/:_id/submit-approval` (`auth('event:edit')`) — `DRAFT` → `PENDING_APPROVAL` + operations notification.
