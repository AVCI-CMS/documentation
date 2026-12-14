---
sidebar_position: 1
title: "WhatsApp Business AI Assistant"
description: "Configure Meta WhatsApp Business Cloud API so merchants can submit product drafts with photos and voice notes."
---

# WhatsApp Business AI Assistant

With AVCI CMS Managed WhatsApp Gate, verified merchants can send product photos and a short voice note to your workspace's official WhatsApp Business number. AVCI CMS groups consecutive messages (20-second sliding debounce), optimizes images to WebP, extracts structured catalog data, links domain dictionary terms, and creates a **DRAFT** product for one-tap confirmation.

> **Plan Availability:** Available on **Pro** and **Enterprise** plans.

## Prerequisites
1. A **Meta WhatsApp Business Cloud API** app with a verified Phone Number ID, WABA ID, permanent System User Access Token, and App Secret.
2. **SMS Phone Verification:** Merchants must verify their authorized WhatsApp phone numbers via SMS OTP under **Merchants → Settings → WhatsApp & SMS Verification** (Enterprise workspaces can also rely on the platform Verimor SMS fallback).

## Setup Steps
1. Open **Workspace → Integrations → WhatsApp Business AI Assistant** (`/workspace/integrations/WHATSAPP`).
2. Enter your **Phone Number ID**, **WABA ID**, **System User Access Token**, and **Meta App Secret** (secrets are encrypted with AES-256-GCM at rest).
3. Configure your **Editorial Tone & Storytelling Guide**, **Message Debounce Window** (default `20s`), and **Auto-Link Dictionary Terms** toggle, then click **Save Settings**.
4. Copy the generated **Callback URL** and **Verify Token** into **Meta Developer Console → WhatsApp → Configuration → Webhook** and subscribe to the `messages` field.

## Human-in-the-Loop Flow
1. Merchant sends 1–8 photos (≤ 10 MB each) and a voice note or text message.
2. After the debounce window, AVCI CMS creates a `DRAFT` product and replies with a summary card and **[Approve]**, **[Edit]**, and **[Cancel]** buttons.
3. Tapping **Approve** moves the draft to `PENDING_APPROVAL` and notifies your operations team in the admin panel.
