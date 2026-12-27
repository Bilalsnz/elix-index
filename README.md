# ELIX — Elysium Liquidity Intelligence

An independent, read-only research terminal for Montra Composites and the wider Elysium market.

## What it does
- Discovers Composite market records from Montra's public token indexer when the indexer labels a card with `quote.usdSource = composite`.
- Displays observable market fields such as price, market cap, 24-hour volume, holder count and reported price change.
- Supports search by name, symbol and contract address, plus a read-only token market lookup.
- Explains the difference between a Composite's market price and the value of its underlying basket.
- Links users to the official Composite explorer to verify contract identity and fixed recipe details.

## Data integrity
- No wallet connection, signing, trading, minting, redeeming or paid API is required.
- The frontend requests public read-only data from Montra's API.
- If the API is unavailable, the interface reports the error rather than showing fabricated or cached sample metrics.
- Discovery scans up to five volume-ranked pages (up to 500 token cards); this is not a complete registry enumeration. A zero-result scan does not prove that no Composites exist.
- The market-card endpoint does not itself constitute an on-chain recipe audit. Always verify constituent addresses and fixed amounts on the official explorer.

## Composite mechanics
Montra Composites hold fixed token amounts; their proportions drift with market prices and do not automatically rebalance. Read the official docs before interacting with a Composite:
https://montralaunch.com/docs/composites

## Links
- Live site: https://elix-index-site.vercel.app
- Official Composites explorer: https://montralaunch.com/composites
- Telegram companion: https://t.me/MontraLiquidityRadarBot
- Public API documentation: https://montralaunch.com/docs/api

## Run locally
Open `index.html` in a browser. No build step or environment secrets are required.

## Disclaimer
Independent community research; not affiliated with or endorsed by Montra unless explicitly stated. Read-only information, not investment advice.
