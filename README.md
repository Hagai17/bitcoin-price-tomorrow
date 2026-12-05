[![make.fun · u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f.svg)](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f)
[![rank](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/Hagai17/bitcoin-price-tomorrow/rank.svg)](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f)
[![reward](https://make.fun/badge/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f/Hagai17/bitcoin-price-tomorrow/reward.svg)](https://make.fun/bounty/u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-bitcoin-price-tomorrow-one-number-one-b65aaf2f)

# Bitcoin Price Tomorrow: One Number, One Reason

One exact Bitcoin price in USD for the Binance BTC/USDT daily close at 00:00 UTC on 2026-12-07, plus one sentence of reasoning. Built for make.fun's "Bitcoin Price Tomorrow: One Number, One Reason" bounty ($2 in USDC, 3 paid places).

## The call

> $44,750. The $3.8B long liquidation flushed forced sellers, Fear & Greed printed 9, and the $41,541 wick held twice — dip buyers grind price back toward the $45,000 shelf where Friday's sellers reload.

## Why this number

Researched 2026-12-05 ~16:52 UTC, when BTC/USDT (Binance) traded at $42,909, down 15.5% on the day after a flash crash to $41,541 — the lowest since January 2024 — liquidated about $3.8B of longs and printed Fear & Greed at 9. The $41,541 wick was bought twice, so forced selling is exhausted; the $45,000 shelf is where Friday's sellers reload. A grind back toward that shelf is the sharpest single-number call for the Dec 7 00:00 UTC close.

## How it works

`main.ts` (Node 22+) writes the call to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), validating first that it is 1–280 characters and contains exactly one price, no range or ladder:

```
MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
