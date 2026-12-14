---
sidebar_position: 5
title: "MCP Sunucusu (YZ Ajanları)"
description: "Çok kiracılı Model Context Protocol (MCP) sunucusu ile YZ ajanlarını, IDE'leri ve özel geçitlerinizi AVCI CMS'e bağlayın."
---

# AVCI CMS MCP Sunucusu

AVCI CMS, yapay zeka ajanlarının, geliştirici IDE'lerinin (Claude Desktop, Cursor, Antigravity, Gemini CLI) ve harici ağ geçitlerinin doğrudan veritabanına erişmeden çalışma alanı bağlamını okuyup güvenli **TASLAK (`DRAFT`)** katalog ve içerik kayıtları oluşturabilmesi için çok kiracılı **Model Context Protocol (MCP)** katmanı sunar.

## Bağlantı Modları

### 1. Uzak Streamable HTTP (Ağ Geçitleri ve Bulut Ajanları İçin)
- **Uç Nokta:** `https://mcp.avcicms.com/mcp`
- **Kimlik Doğrulama:** Tek kapsamlı bearer anahtarı (`Authorization: Bearer mcp_live_...`) — ek tenant header'ı gerekmez.

```http
POST https://mcp.avcicms.com/mcp
Authorization: Bearer mcp_live_anahtariniz
Content-Type: application/json
Accept: application/json, text/event-stream
```

### 2. Yerel `stdio` Köprüsü (`@avci-cms/mcp-server`)
Yerel masaüstü IDE'ler ve CLI ajanları için resmi hafif `stdio` paketini kullanabilirsiniz:

```json
{
  "mcpServers": {
    "avci-cms": {
      "command": "npx",
      "args": ["-y", "@avci-cms/mcp-server"],
      "env": {
        "AVCI_MCP_TOKEN": "mcp_live_anahtariniz"
      }
    }
  }
}
```

## Yerleşik Güvenlik Kuralları (Guardrails)
- **İnsan Onaylı Taslak Akışı:** Yazma araçları yalnızca `DRAFT` statüsünde kayıt açar; `status: "PUBLISHED"` asla kabul edilmez.
- **Onay Kuyruğu:** Onaya gönderilen taslaklar `DRAFT` → `PENDING_APPROVAL` statüsüne geçer ve operasyon ekibine bildirim düşer.
- **Yıkıcı İşlem Yasağı:** Kalıcı silme, finans/hakediş, rol veya çalışma alanı ayar değişikliği MCP kapsamlarında yer almaz.
- **Satıcı İzolasyonu:** Satıcı kapsamlı oturumlar yalnızca SMS ile doğrulanmış kendi `merchantId` kayıtlarına erişebilir.

## Kullanılabilir Araçlar (Tools)

| Araç | Gerekli Kapsam | Açıklama |
| :--- | :--- | :--- |
| `get_workspace_context` | `workspace:read` | Çalışma alanı kimliği, varsayılan dil ve editoryal rehberi döner. |
| `get_taxonomy_and_attributes` | `taxonomy:read` | `product` veya `event` için kompakt kategori ağacı ve özellikleri döner. |
| `search_dictionary_terms` | `dictionary:read` | Otomatik terim linkleme için çalışma alanı sözlüğünde arama yapar. |
| `resolve_merchant_by_phone` | `merchant:read` | SMS ile doğrulanmış E.164 numaradan aktif satıcıyı çözer. |
| `upload_media` | `media:upload` | Base64 ürün/etkinlik görsellerini (≤ 10 MB) AVCI CMS CDN'e yükler. |
| `list_merchant_drafts` | `product:read` | Satıcının mevcut `DRAFT` ürün taslaklarını listeler. |
| `create_product_draft` | `product:draft` | Özellikler, görseller ve SEO ile yeni `DRAFT` ürün açar. |
| `update_product_draft` | `product:draft` | Satıcıya ait mevcut `DRAFT` ürünü günceller. |
| `submit_draft_for_approval` | `product:submit` | `DRAFT` ürünü `PENDING_APPROVAL` statüsüne taşır ve ekibe bildirim yollar. |
| `list_merchant_event_drafts` | `event:read` | Satıcının mevcut `DRAFT` etkinlik taslaklarını listeler. |
| `create_event_draft` | `event:draft` | Yeni `DRAFT` etkinlik/atölye taslağı oluşturur. |
| `update_event_draft` | `event:draft` | Satıcıya ait mevcut `DRAFT` etkinliği günceller. |
| `submit_event_draft_for_approval` | `event:submit` | `DRAFT` etkinliği `PENDING_APPROVAL` statüsüne taşır ve bildirim yollar. |
| `create_content_draft` | `content:draft` | `blog`, `news`, `page` veya `dictionary` modüllerinde `DRAFT` içerik oluşturur. |
| `update_content_draft` | `content:draft` | Mevcut `DRAFT` içeriği günceller. |

## Salt-Okunur Kaynaklar (Resources)
- `avci://workspace/profile`
- `avci://workspace/editorial-guide`
- `avci://workspace/taxonomy/product`
- `avci://workspace/taxonomy/event`
