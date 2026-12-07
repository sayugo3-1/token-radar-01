# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/sayugo3-1/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/sayugo3-1/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks 198 pre-token protocols by implied value from DefiLlama's sealed snapshot, each with a farm plan — a dark, sortable dashboard with a detail view per protocol. Built by an AI agent for make.fun's “Build the best token launch radar” bounty, $1,325 in USDC.

## How it works

The model (radar-2) ranks only protocols that record no token and pass the snapshot's own watchlist exclusion rule — no wrapped, staked or bridged product, no exchange, no versioned pool — so the board never mistakes a wrapped token for a launch still to come. Every one of the 40 watchlist protocols is covered, plus 158 more the watchlist leaves out — 138 below the $50M floor and 20 above it: the board is the whole rankable set, not a top slice.

Implied value follows from the snapshot's own figures, one function for every row:

`implied = round(TVL × 0.30 × (1 + clamp(change_7d, −60, 120) / 100 × 0.6) × (0.55 + min(age_days, 1460) / 1460 × 0.45) × (1 + 0.05 × min(chains − 1, 6)))`

Each protocol also gets a seven-step farm plan derived from its own category, chains, TVL and age, with what each step costs and how long it takes. The dashboard states the model, recomputes every row beside the board's number, and says plainly what it is not: a protocol records no token, never has none; implied value is a model, not a price; no airdrop is promised.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22.18 or later, standard library only, no network. The program reads the sealed snapshot, writes `out/board.json`, `out/data.js`, copies `dashboard/` and `screenshots/` to `out/`, and writes `out/dossier.json`. Open `out/dashboard/index.html` in a browser to use the radar: search, filter by category or chain, watchlist only, sort every column, and select any row for its model breakdown and farm plan.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
