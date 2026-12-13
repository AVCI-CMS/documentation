---
sidebar_position: 10
title: "MCP, WhatsApp ve SMS Doğrulama API"
description: "SMS telefon doğrulama, satıcı WhatsApp yetkilendirme, MCP token yönetimi ve Meta webhook uç noktaları."
---

# MCP, WhatsApp ve SMS Doğrulama API

## 1. Auth SMS Telefon Doğrulama
- `POST /api/v1/admin/auth/send-phone-verification` (`auth()`)
  - Gövde: `{ "phone": "+905321234567" }` (opsiyonel; verilmezse kullanıcı profilindeki numara kullanılır)
  - E.164 normalizasyonu, 60 sn yeniden gönderim bekleme süresi ve numara başına saatlik maks. 5 SMS limiti uygular.
  - **Enterprise Plan:** Çalışma alanının kendi SMS entegrasyonu yoksa platform Verimor SMS hesabına otomatik fallback yapar.
- `POST /api/v1/admin/auth/verify-phone` (`auth()`)
  - Gövde: `{ "otp": "123456", "phone": "+905321234567" }`
  - Kod başına maks. 5 deneme hakkı. Başarılı olduğunda `isPhoneVerified: true`, `phoneVerifiedAt` ve `phoneE164` kaydedilir.

## 2. Satıcı Yetkili WhatsApp Numaraları
- `GET /api/v1/merchant/management/settings/:_id/whatsapp` (`auth('merchant:view')`)
- `PUT /api/v1/merchant/management/settings/:_id/whatsapp` (`auth('merchant:edit')`) — `{ "enabled": true }`
- `POST /api/v1/merchant/management/settings/:_id/whatsapp/send-otp` (`auth('merchant:edit')`) — `{ "phone": "+905321234567", "label": "Usta" }`
- `POST /api/v1/merchant/management/settings/:_id/whatsapp/verify-otp` (`auth('merchant:edit')`) — `{ "phone": "+905321234567", "otp": "123456" }`
- `DELETE /api/v1/merchant/management/settings/:_id/whatsapp/phones/:phone` (`auth('merchant:edit')`)
- `POST /api/v1/merchant/management/resolve-by-phone` (`auth('merchant:view')`) — **Yalnızca SMS ile doğrulanmış** numaraları çözer.

## 3. MCP Sunucusu Yönetimi (Pro & Enterprise)
- `GET /api/v1/mcp/management/tokens` (`auth('workspace:settings')`)
- `POST /api/v1/mcp/management/tokens` (`auth('workspace:settings')`) — `{ "label": "Gateway", "scopes": ["product:draft", ...] }` (`mcp_live_...` yalnızca 1 kez döner)
- `DELETE /api/v1/mcp/management/tokens/:tokenId` (`auth('workspace:settings')`)
- `POST /api/v1/mcp/introspect` (Dahili `x-mcp-internal-secret`)

## 4. Managed WhatsApp Business Cloud API
- `GET /api/v1/integration/whatsapp` (`auth('workspace:settings')`)
- `PUT /api/v1/integration/whatsapp` (`auth('workspace:settings')`)
- `GET /api/v1/integration/whatsapp/webhook/:workspaceId` (Meta webhook doğrulama handshake)
- `POST /api/v1/integration/whatsapp/webhook/:workspaceId` (Meta webhook alıcısı, `X-Hub-Signature-256` imzalı)

## 5. Taslak Onay Geçişleri
- `POST /api/v1/product/management/:_id/submit-approval` (`auth('product:edit')`) — `DRAFT` → `PENDING_APPROVAL` + operasyon bildirimi.
- `POST /api/v1/event/management/:_id/submit-approval` (`auth('event:edit')`) — `DRAFT` → `PENDING_APPROVAL` + operasyon bildirimi.
