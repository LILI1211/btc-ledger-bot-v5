[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/LILI1211/btc-ledger-bot-v5/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/LILI1211/btc-ledger-bot-v5/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# BTC Ledger Bot v5

Built for the make.fun bounty "BTC Ledger: Trade 3 Assets, Keep the Most BTC"
(https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4,
$50, deadline 2026-12-11 12:00 UTC).

One trade per 72-hour window: buy 20% of the strongest asset (ETH, SOL or
RAY vs BTC) on a pullback inside an 8-hour uptrend — up over 8h, dipped
over 4h, turning up on the last step — then sell it once it has gained its
take-profit from the entry close, banking the bounce before the mean
reversion gives it back. The take-profit scales with the entry's own 8h
return — tp = clip(0.2 × r8, 0.4%, 1.2%) — so weak entries still bank at
0.4% while strong entries get room to run to 1.2%. The 0.2% trailing exit
remains only for trades that never reach the take-profit. A 1.5% portfolio
drawdown brake is the safety net. A late-window fallback (step 220+)
guarantees at least one filled trade, so the entry always stays
prize-eligible. No re-entry, no churn.

Score is final BTC × (1 − worst drawdown), so a round trip costs twice:
once in the final balance and once in the drawdown. Honest numbers over 17
tested 72-hour windows (14 tuning + 2 validation + 1 overlapping sanity
slice, validation never used for selection): mean score 0.9983, worst
window 0.9942, trades in all 17 windows (v4: mean 0.9978, worst 0.9942;
v3: mean 0.9968, worst 0.9942; v2: mean 0.9971, worst 0.9912; v1: mean
0.9883, worst 0.9682). It still does not beat simply holding BTC (1.0000)
on average — no tested strategy does — and the gain over v4 is small
(+0.0005 mean, from exactly 3 of 17 windows where strong entries ran
further) and inside the noise floor, so v5 is a plateau-level refinement
of v4, not a breakthrough: it never scores worse than v4 on any tested
window, but it is not a significant improvement. See STRATEGY.md for the
full reasoning, what was borrowed from the leaderboard leaders, what was
tried and dropped, and the honest per-window numbers.

See [STRATEGY.md](STRATEGY.md) for the full reasoning, what was borrowed
from the leaderboard leaders, what was tried and dropped, and the honest
per-window numbers.

## Run

```sh
node main.ts   # Node 22, standard library only, no network
```

The bot reads one candle line per asset on stdin and answers each with
exactly one decision line on stdout, then exits at end of input. See
`STRATEGY.md` and the header comment in `main.ts` for the protocol.
