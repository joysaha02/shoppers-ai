# Shoppers.AI — Mobile App Prototype

An interactive mobile prototype for **Shoppers.AI**, an AI personal shopping agent that finds deals,
compares prices, and applies coupons for you.

**▶ Live demo:** [joysaha02.github.io/shoppers-ai](https://joysaha02.github.io/shoppers-ai/)
(open it in a desktop browser; it renders inside a phone frame)

<p align="center">
  <img src="screenshots/home.png" alt="Shoppers.AI home screen: search bar, flash deals banner, best deals and wishlist price drops" width="300">
</p>

## About Shoppers.AI

Shoppers.AI is an AI shopping assistant used by about 15,000 people. It is available as a
Chrome extension, a WhatsApp bot, and a Telegram bot, backed by FastAPI microservices for the
AI agent, price comparison, and coupons.

This repository holds the **mobile app prototype** only: the UI design for a native app
version. The production backend and bots are not in this repository.

## What the prototype shows

| Screen | What it shows |
|---|---|
| **Home** | Search by text, voice, or camera; flash deals; personalized best deals; wishlist price drops |
| **Scan** | Scan a barcode, QR code, or photo to look up a product; recent scans with current prices |
| **Ask AI** | Chat with the shopping agent: product comparisons, budget picks, and "is this worth buying?" answers |
| **Saved** | Wishlist, favorites, and cart, with price-drop alerts |
| **Profile** | Total saved, items tracked, monthly budget, spending insights, and alert settings |

## Run it locally

It is a single self-contained HTML file, so no build step is needed:

```bash
git clone https://github.com/joysaha02/shoppers-ai.git
cd shoppers-ai
open index.html        # macOS; on Windows or Linux, open the file in any browser
```

## Author

**Joy Saha** — Founder & CEO, Shoppers.AI · PhD student, The University of Texas at El Paso

[GitHub](https://github.com/joysaha02) · [LinkedIn](https://linkedin.com/in/joysaha02)
