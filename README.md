# BTC Positioning Terminal

A responsive, static dashboard comparing BTC perpetual-futures account positioning across Binance, Bybit, and OKX.

## Data sources
- Binance Futures global long/short account ratio (BTCUSDT, 5m)
- Bybit V5 account ratio (linear BTCUSDT, 5m)
- OKX long/short account ratio (BTC swaps, 5m)

The cross-exchange figure is the simple arithmetic mean of responding venues' reported long-account percentages. Missing venues are excluded. It is not weighted by open interest or volume.

## Run
Open index.html in a browser, or enable GitHub Pages to publish the site.

## Limitations
This client-side dashboard uses public exchange endpoints. Availability depends on exchange uptime, API changes, browser CORS policy, and network access. It does not use private account data or place trades.
