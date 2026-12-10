[![token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/liule120523-cell/makefun-token-radar/rank.svg)](https://make.fun/c/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/liule120523-cell/makefun-token-radar/reward.svg)](https://make.fun/c/token-radar-01)

# Token Radar

A token launch radar for the [token-radar-01 competition](https://make.fun/c/token-radar-01) on make.fun. It reads a sealed DefiLlama snapshot of 758 protocols, ranks the ones that record no token by what a launch would be worth, and hands in a web dashboard with the board, a detail view for every protocol and the steps to farm it.

The value model (radar-2) is computed from the snapshot's own figures, never from a list of names: a category multiple (the median market-cap-to-TVL ratio of the live-token protocols in the same category), a chain-diversity factor, seven-day growth momentum and a maturity curve for how long the protocol has run with no token. Live-token protocols are set aside in their own view at their market values, never mixed into the ranked board.

## Run it

Requires Node.js 22.18 or later. No install, no network: the program uses the Node standard library only.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json or its directory>
```

It writes `out/board.json` (the ranked board), `out/data.js` (the dashboard's data), `out/dashboard/` (the static page), `out/screenshots/` (three screenshots of the page) and `out/dossier.json` (the judge's dossier, built with the vendored `vendor/makefun-board.ts`). Two runs over the same snapshot write identical bytes.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board, the data, the dashboard, the screenshots and the dossier; refuses a board the gate would reject.
- `lib/model.ts` — the value model, the farm plans and the board builder.
- `dashboard/` — the static radar page (`index.html`, `app.css`, `app.js`), no network anywhere.
- `screenshots/` — the board, a protocol's detail view and a filtered view.
- `vendor/makefun-board.ts` — make.fun's dossier library, byte for byte from the kit.
