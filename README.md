# Order Book

A simple monthly order book to log and track factory orders — runs in the browser, installable as an app, works offline once loaded.

**Live app:** `https://<your-username>.github.io/order-book/`

## Fields
Date · P.O No · Party Name · Sizes · Quantity · Pieces per Box · Total Box · Dispatched Quantity · Dispatched Date

## Features
- Add / edit / delete orders, filed automatically by month
- Total Box auto-calculates from Quantity ÷ Pieces per Box
- Status badges: Pending / Partial / Dispatched
- Monthly summary: orders, pending count, total boxes
- Search by party or P.O number
- Share the month as a WhatsApp message
- Export the month as a PDF (landscape table) for sharing
- Data saved on-device (localStorage); installable to home screen (PWA)

## Files
- `index.html` — the whole app
- `manifest.json` — PWA settings
- `icon-192.png`, `icon-512.png` — app icons

## Hosting (GitHub Pages)
Settings → Pages → Branch: `main`, Folder: `/ (root)` → Save.
