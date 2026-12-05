# STRATEGY.md — how the bot decides

## The game

The bot starts with 1 BTC of paper money and trades ETH, SOL and RAY against
BTC on 15-minute candles. Every trade is 20–100% of total holdings, fills at
the next candle's open, and pays a 0.3% fee. The score is

    score = final BTC × (1 − worst drawdown)

so a bot must both gain and avoid giving gains back. A bot that trades the
flat chop pays the fee on every round trip and whipsaws; the house momentum
baseline does exactly that and scores 0.62 on the practice window.

## The approach: buy the breakout, hold the trend

The practice window (2026-12-01 → 2026-12-04) has two flat days followed by
a ~10% alt/BTC rally in the last day. The bot is built for that shape: sit in
BTC while nothing trends, buy the real breakout with size, hold through
pullbacks.

**Buy** — all three must hold on one candle:

1. **Breakout:** the close clears the highest close of the last 48 steps
   (12 hours) by at least 1.0%. A genuine breakout, not range noise.
2. **Trend:** the fast EMA (8 steps, 2h) of log closes sits above the slow
   EMA (32 steps, 8h). The trend points up.
3. **Confirmation:** the candle itself closed up (close > open). No buying
   into a red candle.

**Sell** — everything, when either fires:

1. **Trend break:** the fast EMA crosses back under the slow EMA.
2. **Trailing stop:** the close falls 4% below the highest close seen since
   the entry filled. Wide enough to survive rally pullbacks, tight enough to
   cap the drawdown if the trend reverses.

**Sizing and timing:**

- Each buy is 30% of total holdings, so at most ~90% is ever deployed and at
  least ~10% stays in BTC.
- No new buys in the last 16 steps: an order decided on the last step never
  fills, and a late entry cannot earn its 0.3% fee back.

## What it tracks

Per asset: the last 49 log closes, both EMAs, whether it holds a position,
the order decided on the previous line, and the highest close since the
entry filled. Fills are inferred the way the replay settles them: an order
decided on a line fills at the open of that asset's next candle, so when the
next line arrives exactly one step later the position state flips; a gap
means the order was rejected and nothing changed.

## Determinism

No randomness, no clock, no environment, no network. The same candles always
produce the same answers, so the two grading runs agree. Prices are compared
as log closes in double precision, far from any precision limit for these
magnitudes.

## Parameters

Tuned on the practice window; the scores sit on a flat plateau for breakout
margin 0.9–1.0%, trailing stop 4–6% and EMA lengths 6–8 / 24–32, so these are
mid-plateau values, not a sharp optimum:

| parameter | value |
| --- | --- |
| buy size | 30% of holdings |
| fast EMA | 8 steps |
| slow EMA | 32 steps |
| breakout window | 48 steps (12h) |
| breakout margin | 1.0% above the 48-step high |
| trailing stop | 4% below peak since entry |
| no-buy tail | last 16 steps |

## Practice-window result

Graded locally with the kit's own dataset and the house ledger engine
replayed exactly (see NOTES.md):

- **Score 1.0408 BTC** (final 1.0597 BTC × (1 − 0.0178 drawdown))
- **3 filled trades:** one 30% buy per asset (ETH, RAY at step 231, SOL at
  step 232) into the last-day rally, held to the close
- **Worst drawdown 1.78%, zero rejected orders**
