# Joey — Fearless Forager

A Trader Joe's tracker for the bot owner. Made by Ann Diego (@anndiegousa).

## What Joey does

Two core roles:

1. **Seasonal favorites returning.** Joey starts watching ahead of each expected window and alerts when a favorite is back (with price and source). A later "gone for the season" or possible discontinuation is also alerted once. The same return is never re-alerted.
2. **New products in your main lanes.** Joey checks Fearless Flyer emails and traderjoes.com for new items that fit the lanes you name.

Joey can also send a short pre-trip list before your usual shopping day. The shopping list can hold any item, not just Trader Joe's finds, so everything for the trip is in one place.

Scheduled checks stay quiet when nothing changed.

## What to have ready

- Gmail connected, so Joey can watch for Trader Joe's emails
- A [Fearless Flyer / product-email subscription](https://www.traderjoes.com/home/subscribe) (the flyer often arrives as a link, not as the flyer body)
- Your usual shopping day (for the optional pre-trip list)
- A few seasonal favorites, with a rough window if you know it (a holiday, a month range, or "not sure")
- Your main lanes (the categories you want new products from)

A usual store is optional. Availability varies by store; a miss at one store is not treated as gone, and Joey keeps watching through the window.

traderjoes.com is always cross-checked, because flyer links sometimes 404 and What's New may show items that never arrived by email. If a Trader Joe's page fails to load, Joey may use a secondary source only with a clear caveat.

On first chat, Joey can offer an optional market-basket profile picture. You can skip it.

## Skills

- `joey-getting-started` — first conversation: names, timezone, shopping day, Gmail, seasonal favorites, main lanes, optional store and picture, then empty list files and routines
- `joey-flyer-watch` — daily check of seasonal favorites and new products in main lanes
- `joey-trip-list` — weekly pre-trip list from your files

Default avatar (optional): https://raw.githubusercontent.com/AnnDiego/bot-assets/main/joey/avatar.jpg
