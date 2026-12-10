# SolScope — Solana Token Due-Diligence Agent

**Long Tail Hackathon (Superteam × CoinGecko) — AI Agents track**
Deadline: **Dec 16, 2026 07:59 CST** (Dec 15, 23:59 UTC) · API-access form due **Dec 12**
Prize: $25,000 USDC pool · 20 winners (5/track) · Cash only for 1st–3rd per track ($3,000 / $2,000 / $1,250)

## What it is

A one-page web agent that answers: *"Should I trust this Solana token?"*
Paste a token name, symbol, CoinGecko ID, or Solana mint address. The agent:

1. **CoinGecko API (live, free tier, no key)** — `GET /coins/{id}`, `/coins/solana/contract/{mint}`, `/search`
   price, market cap, FDV, 24h volume, ATH/ATL, circulating/total supply, community stats.
2. **Solana RPC (live)** — `getTokenSupply` / `getAccountInfo` on `api.mainnet-beta.solana.com`
   verifies the mint exists on-chain and cross-checks on-chain supply vs CoinGecko.
3. **Scores 6 dimensions** (weights in parentheses) — Liquidity (25%), Market maturity (20%),
   Volatility (20%), Community (15%), Supply (10%), On-chain (10%) → 0–100 + verdict
   **PASS (≥80) / CAUTION (50–79) / AVOID (<50)**, with evidence and red flags, every number sourced.

No mock data. Every value shown is a live API response for that run, with source links and run timestamp.

## How CoinGecko API is used

SolScope calls the CoinGecko API (free tier, no key) for every report: `GET /coins/{id}` for price, market cap, FDV, 24h volume, ATH/ATL and supply; `/coins/solana/contract/{mint}` to resolve a Solana mint address to a coin; and `/search` to resolve a name or symbol. CoinGecko data drives the Liquidity, Market maturity, Volatility and Community score dimensions. Every figure shown links to its CoinGecko source. A complimentary Analyst key (claimable via the hackathon access form by Dec 12) raises rate limits but is not required.

## How Solana is used

SolScope verifies each token on-chain through the public Solana RPC (`api.mainnet-beta.solana.com`): `getTokenSupply` confirms the mint exists and cross-checks on-chain supply against CoinGecko's figure, and `getAccountInfo` confirms the mint account. This drives the On-chain score dimension (10%) and the mint-verified badge. If the mint does not exist on-chain, the report says so instead of scoring it.

## Run it

```bash
# No build step. Serve the single file:
cd long-tail-hackathon
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly in a browser (fetch works from `file://` for CoinGecko in most browsers; the local server is recommended).

Try: `solana`, `bonk`, `jupiter`, `raydium`, `dogwifhat`, or a mint address
(e.g. BONK `DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263`).

## Verified (Dec 7, 2026, live)

| Token | Score | Verdict |
|---|---|---|
| SOL | 90 | PASS |
| BONK | 72 | CAUTION (community data null in CoinGecko + 96.7% below ATH) |

- CoinGecko `ping` → `(V3) To the Moon!`; `coins/markets?ids=solana` returned live price $61.83.
- `coins/solana/contract/DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263` → `bonk`.
- Solana RPC `getTokenSupply` for BONK mint returned 87,994,262,513,885.08 (5 decimals).

## Known data limits (honest)

- CoinGecko free tier: ~10–30 calls/min — the app shows a clear rate-limit message and asks to retry in 30s.
- `community_data.twitter_followers` is `null` for some coins (e.g. BONK) — scored as 10/100 for that dimension, flagged in the UI rather than invented.
- CoinGecko `detail_platforms.solana.contract_address` is the source of the mint; if absent, on-chain check is skipped and scored 50/100.

## Files

- `index.html` — the whole product (HTML + CSS + JS, 18 KB, no dependencies)
- `DEMO_SCRIPT.md` — ≤3-min demo video storyboard + narration
- `SUBMISSION_CHECKLIST.md` — what is done / what is still blocked

## Submission blockers (need Sunny — do NOT skip)

1. **X account — HAVE IT NOW.** Sunny's X is @ChangEgvjy, logged in on his computer (2026-12-07). Build-in-public posts drafted in `X_BUILD_IN_PUBLIC.md` — tag @coingecko_api and @superteam.
2. **Demo video not recorded.** Script/storyboard is ready (`DEMO_SCRIPT.md`); recording is a Sunny-only step (voice + screen capture).
3. **API-access form due Dec 12, 23:59 UTC (Dec 13, 07:59 CST).** Form: https://tally.so/r/4arjxO — email, name, X handle (optional), Superteam Earn profile link, GitHub URL (optional), country (required). The key is optional: the product runs on the free tier with no key.
4. **Public GitHub repo not yet created.** Code is ready to push; repo creation/push needs Sunny's GitHub (`zigengliu11-prog`) — Muse does not create repos for him unasked.

Not financial advice. Do your own research.
