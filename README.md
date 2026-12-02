# LongTail Scout — Solana Long-Tail Token Explorer

**Long Tail: CoinGecko API × Superteam Solana Hackathon (1–15 Dec 2026) — Track: Analytics, Data & Media.**
Built entirely during the hackathon window (first commit 2 Dec 2026). New work; not an extension of an earlier project.

Live demo: https://zii214.github.io/longtail-scout/
Demo video (under 3 minutes): https://zii214.github.io/longtail-scout/demo.html
Built by Ziman — solo — X: [@zozo21405](https://x.com/zozo21405) · Superteam Earn: [@zii214](https://superteam.fun/earn/t/zii214)

## The problem

Everyone watches Solana's top 10 tokens. The other hundreds of Solana-ecosystem tokens — the long tail — are where new projects, real risk, and most retail losses actually live. A price chart alone cannot tell you whether a token's supply can still be inflated by a mint authority, or whether holders' accounts can be frozen. That information sits on-chain, in the token's mint account, and most explorers never show it next to the market data.

## What LongTail Scout does

1. **Long-Tail Board** — Solana-ecosystem tokens ranked #11 and below by market cap (the long tail, not the majors), with price, 24h/7d change, market cap, volume and a 7-day sparkline.
2. **Trending** — the most-searched coins on CoinGecko right now; one click inspects any of them.
3. **Inspect any token** — search by name and get two layers in one view:
   - *Market layer:* price, 24h change, market cap, volume, circulating supply, all-time high.
   - *On-chain layer:* the token's Solana mint account read live — actual supply, decimals, **mint authority** (active = supply can be inflated; none = fixed) and **freeze authority** (active = accounts can be frozen), plus a Solana Explorer link.
4. **Optional wallet connect** — Phantom/Solflare connect for users who want it; the explorer works fully without a wallet.

## How CoinGecko API is used

CoinGecko API is the core data source — the product does not work without it:

- `GET /api/v3/coins/markets?category=solana-ecosystem` — builds the Long-Tail Board (prices, market caps, volumes, 7-day sparklines).
- `GET /api/v3/search/trending` — the Trending strip.
- `GET /api/v3/search` — token search.
- `GET /api/v3/coins/{id}` — per-token market data **and the token's Solana mint address** (`platforms.solana`), which is the bridge to the on-chain layer.

Every screen that shows CoinGecko data carries a "Data by CoinGecko API" attribution.

## How Solana is used

- The mint address obtained from CoinGecko is read **directly on Solana mainnet** via public RPC: `getAccountInfo` (jsonParsed — mint/freeze authority, decimals, supply) and `getTokenSupply`. Two RPC endpoints are configured with automatic fallback.
- The live site reads Solana on-chain state in the visitor's browser on every inspection — no cached or fabricated values.
- Optional Phantom/Solflare wallet connection (`window.solana`) for users who want a connected session.

## Setup

No build step, no server. It is one static HTML file.

```bash
# Option A: just open it
open index.html

# Option B: serve it
python3 -m http.server 8000   # then visit http://localhost:8000
```

### API key (optional)

The app runs on CoinGecko's public API without a key. For higher rate limits, paste a CoinGecko Demo or Analyst key into `CG_API_KEY` at the top of the script in `index.html` (see `.env.example` for the variable name used by the hosted build). **Never commit a real key to a public repository** — a leaked key disqualifies a hackathon entry and compromises the account.

## Tech

Vanilla HTML/CSS/JavaScript, CoinGecko API, Solana JSON-RPC. Hosted on GitHub Pages.

## Notes

- Information only, not financial advice.
- CoinGecko public API is rate-limited; if the board shows a rate-limit message, wait a few seconds and refresh.
- `getTokenLargestAccounts` was deliberately not used: public RPC endpoints rate-limit that heavy call (verified during the build), so the on-chain panel sticks to reliable mint-account reads.
