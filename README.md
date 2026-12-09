# PixelVault-Studio
PixelVault Studio is a darkroom-grade photo vault, AI vision organizer, and non-destructive image editor built for creators who want full local ownership and optional cloud sync without subscription bloat.
# PixelVault Studio — Step-by-Step Build & Deployment Guide

> **Architecture • Build • Deployment**  
> A step-by-step walkthrough of creating a darkroom-grade cloud photo archive, AI vision lab, and non-destructive editor for Mzamo.

---

## Step 01 — Foundation & Product Vision

**Reclaiming Visual Ownership in a Single File**  
PixelVault Studio is engineered as a self-contained, zero-build single-file application (`index.html`) with no bundler lock-in or server maintenance overhead.

* **Color-Neutral Studio UI:** Built on an obsidian `#09090b` canvas with `#121215` elevated panels and neutral warm amber/cyan accents so image tones are never distorted by bright interface chrome.
* **Self-Contained Delivery:** Runs 100% offline locally out of the box, or syncs globally across devices when connected to Supabase.

---

## Step 02 — Hybrid Storage Architecture

**Local IndexedDB Vault + Supabase Cloud Sync**

1. **Offline IndexedDB Vault:** High-resolution image blobs, albums, captions, and tags are cached locally in browser IndexedDB (`PixelVault_Studio_DB_v2`) for zero-latency browsing and a live storage quota meter.
2. **Supabase Cloud Sync:** Connecting a Supabase Project URL and Anon Key enables email/password authentication, PostgreSQL metadata tables (`albums` & `photos`) protected by Row-Level Security (RLS), and remote asset storage in the `pixelvault-media` bucket.

---

## Step 03 — Frictionless Multi-Channel Ingestion

* **Full-Window Drag & Drop:** Drop single images or entire photo batches anywhere onto the browser window.
* **Instant Clipboard Paste (`Ctrl+V` / `Cmd+V`):** Paste screenshots or copied images directly into the active library or album.
* **Automatic EXIF & Dimension Indexing:** Every imported asset is automatically indexed with pixel dimensions (`width × height`), byte size, MIME format, and timestamp.

---

## Step 04 — AI Vision Studio & Auto-Tagging

**Automated Subject Recognition & Metadata Enrichment**

* **Gemini Vision Analysis:** Inspects uploaded images to generate concise 3–6 word titles, descriptive 1–2 sentence captions, and 6–8 subject/scene tags.
* **Flexible BYOK Keys:** Supports custom Google Gemini (`AIza...`) or OpenAI (`sk-...`) API keys stored locally in `localStorage`.
* **Offline Pixel & Filename Fallback:** Extracts luminance mood (`low-key`, `high-key`, `balanced-tone`), dominant color profiles, orientation, and filename keywords when offline.

---

## Step 05 — PixelVault Labs (Generative Workflows)

Three experimental creative tools built directly into the studio workspace:

1. **AI Image Studio (`01 / GENERATE`):** Text-to-image rendering (`16:9`, `1:1`, `4:3`, `9:16`) saved straight into your vault or target album.
2. **Image-to-Image Remix (`02 / RESTYLE`):** Side-by-side transformation that restyles an existing asset while keeping the original frame visible and intact.
3. **Color & LUT Extractor (`03 / GRADE`):** Samples the top 5 dominant HEX color swatches from any uploaded photo with one-click clipboard copy.

---

## Step 06 — Non-Destructive HTML5 Canvas Editor

**Real-Time Darkroom Retouching**

* **6 Real-Time Tone Sliders:** Exposure, Brightness, Contrast, Saturation, Warmth/Temperature, and Studio Vignette.
* **Transform & Flip:** Rotate `-90°` / `+90°` and flip horizontally or vertically.
* **4 Aspect Ratio Crops:** `Free`, `1:1`, `4:5`, and `16:9`.
* **3 Export Formats:** Save edits non-destructively as a **New Copy**, **Overwrite Original**, or download directly as **JPEG**, **PNG**, or **WebP**.

---

## Step 07 — Client Showcases & Batch Operations

* **Read-Only Client Galleries:** Toggle any album to Public Showcase mode to share a clean `?share=<albumId>` URL where editing and deletion controls are hidden.
* **Multi-Select Batch Engine:** Select multiple assets to run bulk AI auto-tagging, move items between albums, star favorites, restore/purge Trash, or export a bundled `.zip` archive via JSZip.

---

## Step 08 — Four-Step Production Deployment Pipeline

1. **Export Deploy ZIP:** Open **Studio & Cloud Settings** inside the app and click **Download Netlify Deploy ZIP** (packages `index.html` and `_redirects`).
2. **Netlify Drop Host:** Drag `PixelVault-Studio-Netlify.zip` onto [app.netlify.com/drop](https://app.netlify.com/drop) for instant HTTPS hosting.
3. **Run SQL Schema:** Copy the **One-Click SQL Schema** from Settings and execute it in your Supabase **SQL Editor** to create tables, RLS policies, and the storage bucket.
4. **Connect API Keys:** Paste your Supabase Project URL and Anon Key into Settings and sign in to sync your PC and mobile vaults live.

---

## Technology Stack Summary

| Layer | Core Technologies | Studio Role |
| :--- | :--- | :--- |
| **Interface** | HTML5, Tailwind CSS, Vanilla ES6+, Lucide Icons | Zero-build darkroom workspace |
| **Storage** | Browser IndexedDB & Supabase JS v2 | Offline cache + cross-device cloud sync |
| **AI Vision** | Gemini Vision & Image Models (`localStorage` BYOK) | Auto-tagging, generation, and remixing |
| **Imaging** | HTML5 Canvas 2D API & JSZip | Non-destructive retouching & ZIP export |
