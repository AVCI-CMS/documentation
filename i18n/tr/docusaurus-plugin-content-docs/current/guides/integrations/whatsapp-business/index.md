---
sidebar_position: 1
title: "WhatsApp Business YZ Asistanı"
description: "Satıcıların fotoğraf ve sesli mesaj göndererek taslak ürün oluşturabilmesi için Meta WhatsApp Business Cloud API kurulumu."
---

# WhatsApp Business YZ Asistanı

AVCI CMS Managed WhatsApp Gate sayesinde SMS ile doğrulanmış satıcılar, çalışma alanınızın resmi WhatsApp Business hattına ürün fotoğrafları ve kısa bir sesli mesaj göndererek saniyeler içinde **TASLAK (`DRAFT`)** ürün oluşturabilir.

> **Plan Gereksinimi:** **Pro** ve **Enterprise** planlarında kullanılabilir.

## Ön Koşullar
1. Doğrulanmış **Meta WhatsApp Business Cloud API** uygulaması (`Phone Number ID`, `WABA ID`, kalıcı `System User Access Token`, `App Secret`).
2. **SMS Telefon Doğrulaması:** Satıcıların yetkili WhatsApp numaraları **Satıcılar → Ayarlar → WhatsApp & SMS Doğrulama** sekmesinden SMS OTP ile doğrulanmış olmalıdır (**Enterprise** çalışma alanları platform Verimor SMS fallback desteğinden yararlanabilir).

## Kurulum Adımları
1. **Çalışma Alanı → Entegrasyonlar → WhatsApp Business YZ Asistanı** (`/workspace/integrations/WHATSAPP`) sayfasını açın.
2. **Phone Number ID**, **WABA ID**, **System User Access Token** ve **Meta App Secret** alanlarını doldurun (hassas anahtarlar AES-256-GCM ile şifreli saklanır).
3. **Editoryal Ton & Hikâyeleştirme Rehberi**, **Mesaj Birleştirme Süresi** (varsayılan `20 sn`) ve **Sözlük Terimlerini Otomatik Bağla** ayarlarını yapıp **Ayarları Kaydet** butonuna basın.
4. Üretilen **Callback URL** ve **Verify Token** bilgilerini **Meta Developer Console → WhatsApp → Configuration → Webhook** alanına yapıştırıp `messages` olayına abone olun.

## İnsan Onaylı Taslak Akışı
1. Satıcı 1–8 adet fotoğraf (≤ 10 MB) ve kısa bir sesli mesaj/metin gönderir.
2. Mesaj birleştirme süresi dolduğunda görseller WebP olarak optimize edilir, taslak ürün (`DRAFT`) açılır ve satıcıya **[Onayla]**, **[Düzenle]**, **[İptal]** butonları gönderilir.
3. Satıcı **Onayla** dediğinde ürün `PENDING_APPROVAL` statüsüne geçer ve operasyon ekibinize anlık panel bildirimi düşer.
