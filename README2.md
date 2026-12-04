# EdgeLens Journal

A trading journal built for learning from your own data. It imports your trade history, replays each trade on real market data, and flags the most common reasons trades fail.

**Live demo:** https://wdiaz89.github.io/edgelens-journal/

## What it does
- Imports trade history from Hyperliquid and Lighter by wallet address, or from a CSV export
- Groups raw fills into complete trades and calculates results in R (risk multiples)
- Replays each trade on real candle data to show what price did before, during and after
- Tags likely failure reasons (for example: stop too tight, chased entry, level in the way) and surfaces the habit costing you the most
- Quick-entry bar for logging trades in one line ("long btc 1h 59650 sl 59100")

## Privacy
All data stays in your browser (IndexedDB). Nothing is sent to a server, and you can export or restore a backup at any time.

## Tech
Single-file web app: HTML, CSS and vanilla JavaScript, Canvas for trade replays, and public exchange APIs for market data and trade history.

## Run it
Open the live demo, or download `index.html` and open it in any modern browser.
