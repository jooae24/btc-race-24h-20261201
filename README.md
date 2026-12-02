# btc-race-24h-20261201

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/jooae24/btc-race-24h-20261201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/jooae24/btc-race-24h-20261201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A deterministic, stdlib-only trading bot for the make.fun
[Race a BTC trading bot live for 24 hours](https://make.fun/bounty/btc-race-24h-20261201-1800)
($100, 50 places). It trades Coinbase Wrapped BTC (cbBTC) against USDC on
1-minute bars, starting with $1,000 of paper money. Simulation only — no real
money is traded.

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

`main.ts` runs as-is under Node 22 type stripping; `vendor/makefun-bars.ts`
is a byte-identical copy of the kit's SDK shim.

## Method

One layer, long-only, tested on the competition's published 24-hour dev
window (1,440 one-minute bars) with the kit's own harness:

**Core — slow momentum.** When the 60-bar (1-hour) return exceeds +80 bps
the bot goes long; when it falls below −80 bps it goes flat. The position
is built and exited in $200 slices, one per bar. Fast 1-minute
trend-following was tested on the 30 Nov dev window and loses heavily to
whipsaw plus fees (EMA 8/21: −$91; the kit's own ema-cross baseline:
−$91.37). Only the slow 60-bar momentum makes money.

No micro overlay: this race needs only 1 trade to meet its guardrail, so
the bot stays in the slow core only and keeps every dollar of its edge.
A 1-bar plunge skip (no core buy on a bar that fell more than 150 bps in
one minute) is in place as a guard; it never triggered on either dev window.

All decisions use exact integer (bigint) comparisons on closes — no clock,
no randomness, no network, no files. Two runs on the same data produce the
same orders (verified: the local grader runs the bot twice and requires
identical action logs).

## Local grade (kit harness, `grade-local --driver process`)

| Window | Net PnL | Trades | Max drawdown | Fees |
| --- | --- | --- | --- | --- |
| Dev, this race (24 h, 30 Nov 18:00 – 1 Dec 18:00 UTC) | **+$18.22** | 17 | 2.58% | $1.63 |
| Dev, 4h-race window (cross-check) | +$27.66 | 15 | 1.05% | $1.61 |

Dev gate for this race is net PnL > $0: **passed** on both windows at the
same 80 bps threshold — a broad plateau, not a tuned peak.

---

<sub>Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
