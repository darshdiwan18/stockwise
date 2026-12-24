# StockWise

Counter-level stock and staff management for small retail shops with many SKUs. The idea came from running our family watch shop in Meerut, where stock was counted by hand.

**Status:** working prototype. Live demo: `https://YOUR-USERNAME.github.io/stockwise/` (app at `/app/`).

## The problem
Billing software tracks a shop’s total stock, but not which counter each item is on. A pull-out that nobody logs can go unnoticed.

## What the prototype does
- QR code per counter for logging pull-outs, sales and stock counts
- Owner approval for sales and for new stock
- Repair tracking
- Staff attendance, salary and incentives (incentives visible to the owner only)
- English/Hindi and light/dark modes

## Current limitations
- Data stays in the browser on one device; there is no cloud server or sync between phones.
- Reports and suggestions are calculated in the app; no trained AI model is used yet.
- Staff names and records shown are demo data.

## Tech
HTML, CSS and JavaScript; qrcodejs and jsQR for QR codes; browser storage and Web Crypto.

## How it was built
I defined the problem, workflow and features from my experience in the shop. The code was written with the help of Claude, an AI assistant.

## Why I built it
_Write 3–4 sentences in your own words._

## Run it
Open `index.html` in a browser, or publish with GitHub Pages.
