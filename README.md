# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Matrix089/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Matrix089/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar — every pre-token protocol in the DefiLlama snapshot, ranked by what its token would be worth if the record stayed as it is, with a concrete farm plan for each one. The board covers all 40 watchlist protocols and adds every other rankable pre-token protocol below the floor (198 rows in total), and sets the protocols whose token already trades apart, by market cap.

## The model (radar-2)

Implied value is computed from the snapshot's own figures only, by one function that scores every row — no protocol name is ever special-cased:

```
implied = round(tvl_usd x 0.18 x growthMult x maturityMult x breadthMult)
```

- **Growth:** the 7-day TVL change, clamped to −80%..+200%. Gains count at ×0.7, losses bite at ×1.15, floored at ×0.25 — a shrinking protocol loses farmers faster than a growing one gains them.
- **Maturity:** 0.55 + 0.45 × sqrt(age / 1460 days). Age is the days since the protocol was first listed, the record of how long it has run with no token on record; the first year of waiting matters more than the fourth. A protocol with no listed date scores at 180 days.
- **Breadth:** 1 + 0.03 per chain beyond the first, capped at six extra chains.
- **Separation:** protocols whose token already trades are never ranked; they sit apart, by market cap, so a market price is never mixed with a model's estimate.

"Pre-token" means the protocol's record shows no token — the snapshot may simply not carry one. Nothing here predicts whether or when a token is issued, and implied value is an estimate, not a price.

## Farm plans

Each row carries a 7-step plan derived from its own record (category, chains, TVL, age): a fresh-wallet setup, the category's main action with a capital tier ($300 / $150 / $60 by TVL), a second, different on-chain touch, a weekly cadence, a hold window of 45–90 days by age, a monthly points check, and a log plus an exit plan. Every step states what it costs and how long it takes.

## The dashboard

A static page with no network: a sortable, filterable board (search, category, chain, watchlist-only, pre-token / live-token tabs), a top-5 spotlight, a detail view for every protocol with the model's full breakdown and its farm plan, and a panel that states the formula. Open `dashboard/index.html` after a run, or serve the output directory.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

`main.ts` (Node 22, standard library only) reads the snapshot, writes `board.json` and `data.js`, copies `dashboard/` and `screenshots/` to the output, and writes `dossier.json` with the vendored make.fun library.

## Data

DefiLlama protocol index, snapshot 2026-11-14, as sealed in the competition kit's `input/snapshot.json`. The snapshot carries no ranking, no implied value and no farm plan; deriving them is this entry's work.

---

<sub>Entered on [make.fun](https://make.fun/?ref=see70vxv&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
