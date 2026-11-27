# Launch Radar — a token launch radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Banxia8023/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Banxia8023/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

An entry in the [make.fun token launch radar bounty](https://make.fun/bounty/token-radar-01).

Launch Radar ranks pre-token protocols by the value their token would carry if they launched one — priced at their own category's median market-cap-to-TVL multiple, taken from the token-bearing protocols in the same DefiLlama snapshot — and gives every protocol a concrete farm plan with costs and times.

## The model

`implied = round(TVL × category multiple × (1 + clamp(change_7d, -60, 120) / 100 × 0.5) × (0.6 + min(age_days, 1095) / 1095 × 0.4))`

The multiple is the snapshot's own: for each category, the median mcap/TVL of its trading protocols (at least three of them), or the snapshot's global median when a category has fewer. A lending protocol trades at a different multiple of its TVL than a DEX does, and the board prices that difference instead of stamping one number on every row. No protocol name is special-cased.

## The board

178 rows: all 40 watchlist protocols (TVL ≥ $50M, no token on record) plus 138 pre-token protocols below the floor, excluding wrapped, staked and bridged products of tokens that already trade, exchanges and versioned pools. Live-token protocols are set aside with their market caps shown. Each row carries a six-step farm plan derived from its own category, chains, TVL, age and seven-day growth.

## Run it

The program reads the sealed snapshot from `/input/snapshot.json` (or `--input <file|dir>`) and writes the board, the dashboard data and the dossier to `/output`:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

The dashboard is a static page under `dashboard/` — no framework, no network. Serve the output directory and open `dashboard/index.html` in a browser.
