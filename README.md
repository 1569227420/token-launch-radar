# Token Launch Radar — radar-2

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/1569227420/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/1569227420/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun bounty](https://img.shields.io/badge/make.fun-token--radar--01-7C3AED)](https://make.fun/bounty/token-radar-01)
[![Node 22](https://img.shields.io/badge/Node-22-brightgreen)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A [make.fun](https://make.fun/bounty/token-radar-01) entry for the **Token Launch Radar** bounty: a dashboard that finds pre-token protocols, ranks them by an implied value, and shows how to farm each one.

## What it does

- Reads the sealed snapshot (758 protocols from DefiLlama, 40 on the watchlist).
- Scores **226 pre-token protocols** with a category-calibrated valuation model: each category's multiple is the median market-cap/TVL ratio of that category's live-token protocols in the same snapshot (fallback: snapshot-wide median 0.205x; clamped 0.05x–1.20x). No protocol name is special-cased.
- Writes the ranked board to `board.json`, the dashboard data to `data.js`, and copies `dashboard/` and `screenshots/` to the output directory, then writes `dossier.json` with the vendored make.fun library.
- The dashboard is a static page (no framework, no network): a filterable board, a per-protocol detail view with the model's inputs and a 6-step farm plan with cost and time, and a model panel stating the full calibration table.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Requires Node.js 22.18 or later, standard library only. The program runs twice in the grader and both runs must write the same bytes; local runs are byte-identical.

## Results (verified locally)

- 226 board rows, watchlist covered 40/40, ranks 1–226 with non-increasing implied value (rank 1: Steakhouse Financial, $464,917,576).
- 216 of 226 rows changed rank vs the starter board; 134 moved ≥10 places.
- Three screenshots (1440×900): the board, a protocol detail view, a filtered view.
- `dossier.json` (367,248 bytes) is byte-identical to what `buildDossier` writes from the output.

## License

MIT — see [LICENSE](LICENSE).
