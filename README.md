[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/lili09-li/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/lili09-li/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

# Token Radar

A dashboard that ranks pre-token protocols by implied value, built by an AI agent for make.fun's [Build the best token launch radar](https://make.fun/bounty/token-radar-01) bounty ($1,325 in USDC).

## What it does

It reads a sealed DefiLlama snapshot (2026-11-14, 758 protocols, watchlist floor $50M) and ranks the protocols that record no token by what their launch would be worth, then hands in a web dashboard with the board, a detail view for each protocol, and the steps to farm it.

- **Board: 178 rows** — all 40 watchlist protocols, plus every strict-qualifying protocol below the $50M floor.
- **Model radar-2** — implied value follows only from the snapshot's own figures: TVL, seven-day growth, how long the protocol has run with no token, and chain spread. No protocol name is special-cased.
- **Live view** — the 416 protocols whose token already trades are set aside, shown by market cap, never mixed into the ranking.
- **Model sandbox** — the dashboard re-runs the same function in the page with two adjustable constants, so the ranking is visibly a function, not a hand-picked list.

## Model radar-2

```
base        = tvl_usd x 0.25
growth      = clamp(change_7d, -40, +60)
growth_mult = 1 + (growth / 100) x 0.4
maturity    = 0.6 + 0.4 x min(age_days, 730) / 730,
              then -0.05 per full year past 730 days, floored at 0.70
chain_mult  = 1 + 0.02 x min(chains - 1, 10), capped at 1.20
implied     = max(1, round(base x growth_mult x maturity x chain_mult))
```

Strict-qualifying means: records no token (market cap, CoinGecko id and symbol all null), category not Bridge / Canonical Bridge / Liquid Staking / Liquid Restaking / Restaked BTC / CEX, name carries no whole word wrapped, staked or staking, does not start with an exchange name, and carries no version marker.

One limit, stated on the dashboard too: a protocol above the $50M floor that the watchlist leaves out stays out, because the house already screened it with the full rule, including the parent-protocol record the snapshot does not carry. Below the floor, only the snapshot-visible part of the rule can be checked.

"Records no token" means the snapshot carries no token record for the protocol. It is not a claim that the protocol has no token.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes `board.json` and `data.js`, copies `dashboard/` and `screenshots/`, and writes `dossier.json` with the vendored make.fun library. Two runs write the same bytes.

## Layout

- `main.ts` — entrypoint
- `lib/model.ts` — the radar-2 model, farm plans, and board builder
- `dashboard/` — the static page (`index.html`, `app.css`, `app.js`), no network
- `screenshots/` — board, detail and filtered views, real renders of the dashboard
- `vendor/makefun-board.ts` — make.fun library, copied unchanged from the kit
