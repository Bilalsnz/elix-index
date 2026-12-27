# ELIX — Elysium Liquidity Intelligence

ELIX is an independent, read-only research tool for Montra Composites: immutable basket tokens whose recipes fix token amounts rather than target percentages.

## Core tool: Recipe Integrity Lab

- Paste a Composite contract address and verify membership with `isComposite(address)` against the configured factory on Elysium (chain ID 99901).
- Read `assets()`, `claimMask()`, `totalSupply()` and each underlying token's `balanceOf(composite)` directly from public contracts.
- Recover original recipe balances from the factory's indexed `CompositeCreated` event.
- Read token decimals and symbols on-chain.
- Attempt to retrieve current USD prices from Montra's public read-only token API; missing prices remain blank and can be entered manually.
- Calculate current basket NAV, value per share, current allocation, top-one/top-two concentration, and creation-to-current allocation drift when all required price inputs exist.
- Creation-time prices are not inferred. Historical weights and drift remain unavailable until the user supplies verified creation-time prices.

## Data sources and limitations

- Elysium chain ID: 99901. Public read RPC: `https://rpc.montraxyz.com`.
- Default factory candidate: `0x8263E6DA770ee872c48A57E934Fc633f519205ab`. This is a configurable starting address supplied during development, not independently confirmed in the published Montra Launch registry documentation. The app checks `isComposite` before trusting it; verify the current CompositeFactory address against Montra's official Composite deployment information.
- Composite recipe event: `CompositeCreated(address indexed composite,address indexed creator,uint256 index,address[] assets,uint256[] balances,uint256 claimMask,string name,string symbol)`. If the public RPC cannot return the historical event, original amounts must be entered manually.
- Token prices are requested from Montra's public API where available. They are external observations, not a live oracle; the app does not claim price freshness or historical creation prices.
- NAV and weights are only calculated when the relevant balances, supply and price inputs are present. All displayed values inherit the accuracy and timestamp alignment of those inputs.
- A failed `isComposite` check can mean an incorrect factory address, an unsupported factory version, an invalid Composite address, or an RPC failure. It is not proof that the token is not a Composite.
- A successful read does not prove that every underlying token is transferable or redeemable under stress. No transaction is simulated or sent.
- The RPC's historical log range and availability may limit recovery of old creation events.

## What ELIX does not do

No wallet connection, signing, trading, minting, redeeming, harvesting, or paid API is required. ELIX is independent community research, not an official Montra product, trading terminal, audit, or investment advice.

## Links

- Live site: https://elix-index-site.vercel.app
- Repository: https://github.com/Bilalsnz/elix-index
- Official Composite mechanics: https://montralaunch.com/docs/composites
- Official contract documentation: https://montralaunch.com/docs/contracts
- Official API documentation: https://montralaunch.com/docs/api
- Telegram companion: https://t.me/MontraLiquidityRadarBot

## Run locally

Open `index.html` in a modern browser. No build step or environment secrets are required. The contract reader loads ethers.js from jsDelivr and uses Montra's public Elysium RPC and read-only API.

## Competition entry copy

**Description:** ELIX is an independent fixed-basket research tool for Montra Composites. It verifies a pasted Composite address against a configured factory, reads the on-chain recipe, current underlying balances, claim configuration and share supply, and calculates basket NAV per share and concentration when public price evidence is available. It compares creation-time and current allocation weights when the user supplies verified historical prices, and explains the risks of immutable, non-rebalancing baskets. No wallet connection, transactions or paid APIs are required.

**Demo path:** Open the Recipe Integrity Lab, paste a Composite contract address, verify the factory address, and select **Fetch recipe**. ELIX attempts to populate the original recipe, current balances, share supply and available public prices. Add verified creation-time prices to calculate historical allocation drift; optionally enter a secondary pool price to compare it with NAV.

**Submission links:** https://elix-index-site.vercel.app · https://github.com/Bilalsnz/elix-index

The default factory address is a development candidate and must be confirmed against the live CompositeFactory deployment before presenting a successful on-chain verification as official.
