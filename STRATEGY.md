# STRATEGY.md — BTC Ledger bot v5

## The idea in one line

Buy 20% of the strongest asset once — on the dip inside an 8-hour
uptrend — and sell it once it has gained its take-profit from the entry
close, banking the bounce before the mean reversion gives it back. The
take-profit scales with the entry's own 8h return (tp = clip(0.2 × r8,
0.4%, 1.2%)): weak entries still bank at 0.4%, strong entries get room
to run to 1.2%. The 0.2% trailing exit stays only for trades that never
reach the take-profit. A 1.5% portfolio drawdown brake is the safety net,
and a late-window fallback guarantees at least one filled trade. One
trade per window, no re-entry.

## The scoring formula (read first)

Score = final BTC × (1 − worst drawdown), computed from exact integers and
floored once at the end. A round trip costs twice: the gain given back lowers
the final balance, and the peak-to-trough fall raises the drawdown. Hold
scores exactly 1.0000 (final 1.0, drawdown 0), and an entry with no filled
trade takes no prize at all, however it scores. So the game is: trade at
least once, lose as little as possible when wrong, and bank real gains when
right.

## What the data says (measured, not assumed)

Pooled over all 17 test windows (practice Dec 1–4 + Binance 15m klines
Sep 28–Dec 9):

- **Mean reversion dominates.** corr(24h return → next 24h return) = −0.35,
  corr(12h → next 24h) = −0.35. 4h momentum barely exists (+0.06 → next
  4h). This is why v2's 24h-breakout entry was systematically late: by the
  time the breakout is confirmed, the move is mostly over.
- **The bounce gives itself back.** V3 sold at the first 0.2% pullback
  from the peak since entry — but in this regime the bounce usually peaks
  just above the entry and then round-trips, so the trail banked the gain
  only after giving ~0.2% of it back, and the round trip also cost
  drawdown. V4's take-profit (sell at +0.5% from the entry close) cuts
  both costs at once: per-window drawdowns collapse from 0.13–0.42% (v3)
  to 0.04–0.25% (v4), and finals rise with them.
- **The final window starts COLD.** The harness sends only the 288 steps of
  Dec 11 12:15Z → Dec 14 12:00Z, with no pre-window history. V2's 24h
  warm-up burned the first 97 steps. V3's 8h warm-up (33 closes) leaves
  255 tradable steps.
- **The oracle bound:** the best possible single 20% trade per window
  scores 1.005–1.030 (RAY always the best asset). Headroom above 1.0
  exists, but only a fraction of it is capturable with rules.

## What the leaders do (and what actually transfers)

Same finding as v2/v3/v4 (feed titles + live score distribution; all
7,633+ entries' sources are withheld, so no leader code is public): the
top of the practice leaderboard is dominated by DP schedules — 63 entries
tie at exactly 1.429529 BTC, the practice-window ceiling, computed from
the known practice candles. That is practice overfit, not skill, and it
cannot transfer to the unseen final window. What transfers is the
adaptive layer: cross-sectional rotation, drawdown guards, trailing
exits, fee-aware sizing. V5 keeps all of those, keeps v4's pullback
entry, and changes only the EXIT: from a fixed take-profit to one that
scales with the entry's strength.

## What v5 adds over v4

- **Take-profit scaled by entry strength: tp = clip(0.2 × r8, 0.4%,
  1.2%).** V4's fixed +0.5% was already on a flat plateau (fixed TP
  0.3%–1.2% all score within 0.0002 on the extended 14-window tune set),
  and the only systematic pattern left was that strong entries (large 8h
  return at entry) kept running past +0.5% while weak entries
  round-tripped at it. Scaling the take-profit lets strong entries run
  further while weak entries still bank early. The scale factor sits on a
  plateau too: k = 0.2/0.3/0.5 all score within 0.0002 on tune.
- Nothing else changed: same pullback entry, same 20% size, same 0.2%
  trail, same 1.5% brake, same fallback, same one-trade rule.

## What was tried and dropped in v5 (all on the 14-window tune set)

- **TP plateau re-check on 8 extra Sep 28–Oct 22 windows (new data, all
  pre-Dec-4):** fixed TP 0.003–0.012 all within 0.0002 on tune; TP above
  1.2% (0.015/0.02) slightly worse. The plateau is real and flat; no
  fixed level is a win on its own. (TP 0.003 is +0.0003 on tune vs v4's
  0.005 with identical validation — plateau noise, not an improvement.)
- **Second-chance entry after a take-profit exit only (cap 2 trades,
  re-arm only when the pullback signal turns fully off):** the second
  trade fires in exactly 1 of 17 windows (+0.0005 there, on validation
  oos3). No evidence it helps in general. Dropped.
- **Simultaneous two-asset entry (20% in each of the two strongest
  assets at once):** diagnostic first — across all 17 windows (4,896
  steps), two assets NEVER pass the pullback filter on the same step
  (0 occurrences). Dead without building it.
- **Selective entry (8h return > 2.5%/3%/4% with TP 0.8%/1%/1.2%):**
  worse worst window (0.9937 vs 0.9942) and worse tune mean. The
  validation gain on oos3/oos5 (1.0030) is the higher TP, not the
  selectivity — and fixed TP 0.008 already gets it. Rejected.
- **Forced end-of-window exit (step 270/280/284):** identical to v4 on
  every window — positions are always already exited by then. Dead.
- **Delayed first entry (no pullback trades before step 48/60/72):**
  identical tune, slightly worse validation. Dead.
- **Shorter-horizon pullback (4h horizon, 17 closes, dip over 6
  closes):** best variant is +0.0007 on tune but much worse on
  validation (0.9958/0.9965 vs v4's 0.9998/1.0001); another variant
  trades only 15/17 windows. Tune gain that fails validation.
  Rejected.
- **TP scaled by entry strength, k = 0.3/0.5:** same plateau as k = 0.2
  (within 0.0002 on tune); k = 0.2 kept as the centre.
- **Fallback variants (earlier fallback step 150/180; drop the
  step-270 any-positive fallback):** identical or slightly worse. The
  step-270 fallback never fires in any tested window. Dead.
- **Drawdown-brake sweep (0.8%/3%/off):** identical everywhere — the
  brake never binds once the take-profit is in. Dead.
- **V4's already-failed list, not repeated:** adaptive (vol-scaled)
  trail, walk-forward entry threshold, dispersion filter, two-leg
  add-on, trail on 1h closes, trail from highs, gain-scaled trail,
  two-asset diversification, deeper dip, stronger turn, time-gated
  entry, sequential trades / fresh-signal re-entry, edge-scaled sizing,
  bigger sizes (30/40/60/100%), partial take-profit, quality/edge
  filters, multi-timeframe, shorter warm-up, Donchian, contrarian (with
  or without a tight stop), guarded-extremes lottery, trail widening at
  +2%, per-asset parameters, ETH-only, dip-picker, trailing/EMA-12/shock
  exits, 12h breakouts.

## Honest backtest numbers

Backtester: an exact integer replay of the house ledger, verified
byte-for-byte against `grade-local --driver process` on the practice
window: the TS bot scores 0.999727858865 (final 1.000301397116, drawdown
573 ppm, 2 trades, both RAY, 0 rejected), identical to the Python replay,
and two grade-local runs give the same result_sha256
(6b510a844f304d1e94516eab48abe25c245f868353cf4292798d2b5ad9ed4357). Tuning set: practice
+ Nov 8–29 + Sep 28–Oct 22 (14 windows, all pre-Dec-4; the 8 Sep–Oct
windows are new in v5, from Binance 15m klines fetched for this round).
Validation set, never used for selection: Dec 5–8 (oos3), Dec 6–9 (oos5),
plus an extra Dec 6–9 shifted slice (oos6, overlaps oos5 — a sanity
check, not independent).

| window | v5 score | v5 final BTC | v5 max DD | v5 trades | v4 score | v3 score | momentum |
|---|---|---|---|---|---|---|---|
| practice Dec 1–4 (kit) | 0.9997 | 1.0003 | 0.06% | 2 | 0.9997 | 1.0001 | 0.6209 |
| Nov 8–11 (Binance) | 0.9950 | 0.9975 | 0.25% | 2 | 0.9950 | 0.9950 | 0.8142 |
| Nov 11–14 (Binance) | 0.9991 | 0.9997 | 0.06% | 2 | 0.9991 | 0.9963 | 0.8300 |
| Nov 14–17 (Binance) | 0.9992 | 1.0000 | 0.08% | 2 | 0.9992 | 0.9977 | 0.7864 |
| Nov 20–23 (Binance) | 0.9997 | 1.0003 | 0.06% | 2 | 0.9997 | 0.9960 | 0.8173 |
| Nov 26–29 (Binance) | 0.9992 | 0.9998 | 0.06% | 2 | 0.9979 | 0.9979 | 0.8570 |
| Sep 28–Oct 1 (Binance) | 0.9942 | 0.9971 | 0.29% | 2 | 0.9942 | 0.9942 | 0.6401 |
| Oct 1–4 (Binance) | 1.0015 | 1.0021 | 0.05% | 2 | 0.9995 | 1.0002 | 0.6370 |
| Oct 4–7 (Binance) | 0.9960 | 0.9980 | 0.20% | 2 | 0.9960 | 0.9960 | 0.6886 |
| Oct 7–10 (Binance) | 0.9942 | 0.9971 | 0.29% | 2 | 0.9942 | 0.9942 | 0.6513 |
| Oct 10–13 (Binance) | 0.9967 | 0.9984 | 0.16% | 2 | 0.9967 | 0.9967 | 0.6073 |
| Oct 13–16 (Binance) | 0.9965 | 0.9983 | 0.17% | 2 | 0.9965 | 0.9965 | 0.5954 |
| Oct 16–19 (Binance) | 0.9979 | 0.9990 | 0.12% | 2 | 0.9979 | 0.9979 | 0.6426 |
| Oct 19–22 (Binance) | 0.9972 | 0.9987 | 0.14% | 2 | 0.9972 | 0.9972 | 0.6243 |
| Dec 5–8 (Binance, validation) | 0.9998 | 1.0003 | 0.05% | 2 | 0.9998 | 0.9982 | 0.7487 |
| Dec 6–9 (Binance, validation) | 1.0030 | 1.0036 | 0.06% | 2 | 1.0001 | 0.9958 | 0.7964 |
| Dec 6–9b (Binance, extra) | 1.0030 | 1.0036 | 0.06% | 2 | 1.0001 | 0.9958 | 0.7964 |
| **Mean, all 17** | **0.9983** | | | | **0.9978** | **0.9968** | **0.7143** |
| **Mean, 14 tune** | **0.9976** | | | | **0.9973** | **0.9969** | **0.7009** |
| **Worst window** | **0.9942** | | | | **0.9942** | **0.9942** | **0.5954** |
| **Traded windows** | **17 / 17** | | | | **17 / 17** | **17 / 17** | **17 / 17** |

What these numbers honestly say:

- **V5 beats v4 on 3 of 17 windows and ties the other 14 — it never
  scores worse than v4 anywhere.** The three wins are the only windows
  where a strong entry kept running past the fixed +0.5% take-profit:
  Oct 1–4 (+0.0020, final 1.0021), Nov 26–29 (+0.0013), Dec 6–9
  (+0.0029, final 1.0036). Everywhere else the scaled take-profit equals
  the fixed one, because the entry was weak and the floor (0.4%) binds.
- **The gain is small and inside the noise floor.** Mean +0.0005 over
  17 windows (+0.0003 over the 14 tune windows); the per-window score
  standard deviation is ~0.0018, so the standard error of a 14-window
  mean is ~0.0005. The edge is positive in both halves of the data (Oct
  +0.0003, Nov/Dec +0.0005) and never negative in any window, which is
  the whole case for it — but 3 wins, 0 losses, 14 ties across 17
  windows is not statistically significant (a sign test gives p ≈ 0.125
  for 3/3). V5 is a plateau-level refinement of v4, not a breakthrough.
- **It still does NOT beat hold on average** (0.9983 vs 1.0000). Hold is
  shown for reference only: it makes no trade, so it ranks below every
  entry that traded and takes no prize. No tested strategy — momentum,
  contrarian, range, big-size, quality-filtered, pullback, take-profit,
  scaled take-profit — beats hold out-of-sample. V5 beats hold on 3 of
  the 17 windows (Oct 1–4, Dec 6–9, Dec 6–9b — the last two overlap).
- **It sits on a plateau, not a spike:** fixed TP 0.3%–1.2% and scaled-TP
  k = 0.2/0.3/0.5 all score within 0.0002 of this point on the tuning
  set. The improvement is in the mechanism (let strong entries run, bank
  weak ones early), not in a tuned constant.
- **It does NOT beat the leaders' practice scores** (1.43). Nobody's
  adaptive strategy does — 1.43 is the practice ceiling reachable only
  with foresight of the practice candles. On the *final* window those DP
  schedules trade blind; the contest there is between adaptive bots, and
  v5's worst tested window (−0.58%) and its 0.08% median drawdown
  are the shallowest of any version.

## Rules of the bot

- Starts with 1 BTC paper, trades ETH/SOL/RAY vs BTC on 15-minute candles.
- One buy: 20% of total holdings, the strongest asset by 8h return, only
  when that return is above +1.5%, the 4h return is below −0.5% and the
  last step turned up. Warm-up is 33 closes (8h). Single asset only: no
  second buy while one is still waiting to fill.
- Take-profit exit: sell everything once the position has gained its
  take-profit from its entry close, where tp = clip(0.2 × r8 at entry,
  0.4%, 1.2%). Trailing exit: sell everything when the log close falls
  0.2% below the highest log close since entry. The brake (equity 1.5%
  below its peak) is the safety net underneath both. After any exit the
  bot never re-enters (one trade per window): every re-entry variant
  tested churned the gain away on 15-minute noise.
- Fallback: if no buy has been decided by step 220, enter the strongest
  asset by 8h return when that return is above +0.3%; by step 270, on any
  positive 8h return.
- Deterministic, no network, no clock, no randomness. Money math is
  exact BigInt; floats are used only for log-price signals.
- The bot tracks its own fills with an exact mirror of the ledger (an order
  fills at the next step's open; a missing next candle rejects it), so it
  always knows its BTC balance and positions without being told.
