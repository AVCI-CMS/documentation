---
sidebar_position: 1
title: "MCP Sunucusu & Erişim Anahtarları"
description: "Çalışma alanınız için kapsamlı mcp_live_... erişim anahtarları oluşturun ve yönetin."
---

# MCP Sunucusu & Erişim Anahtarları

**Pro** ve **Enterprise** planındaki çalışma alanı sahipleri ve yöneticileri, **Çalışma Alanı → Entegrasyonlar → MCP Server** (`/workspace/integrations/MCP`) ekranından kapsamlı `mcp_live_...` anahtarları üretebilir.

## Anahtar Oluşturma
1. Açıklayıcı bir etiket girin (ör. `Mağaza Ağ Geçidi` veya `Lokal IDE`).
2. Yalnızca ihtiyaç duyulan kapsamları (`workspace:read`, `taxonomy:read`, `product:draft`, `event:draft`, `content:draft` vb.) seçin.
3. **Anahtar Oluştur** butonuna tıklayın ve ham `mcp_live_...` değerini hemen kopyalayın — sunucuda yalnızca SHA-256 özeti saklanır.

## Anahtar İptali (Revoke)
Aktif bir anahtarın yanındaki **İptal Et** butonuna tıkladığınızda ilgili anahtar tüm Streamable HTTP ve `stdio` oturumlarında anında geçersiz kılınır.

IDE kurulum örnekleri ve tüm araç şemaları için [MCP Sunucusu Geliştirici Rehberi](/docs/sdk/mcp) sayfasına göz atın.
