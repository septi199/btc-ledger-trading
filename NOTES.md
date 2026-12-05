# NOTES.md — approach and test results

## Approach

Breakout trend follower (see STRATEGY.md for the full decision rules). The
score is final BTC × (1 − worst drawdown), so the bot optimises for catching
a real multi-hour trend while refusing the flat chop that costs 0.3% per
round trip. Buy needs a 1% breakout above the 12-hour high + fast EMA above
slow EMA + an up candle; sell needs an EMA cross down or a 4% trailing stop.
30% of holdings per buy, no new buys in the last 16 steps.

## Development history

- **v1:** Donchian breakout (48 steps, 0.4% margin) + EMA 8/32 + 1.2%
  trailing stop. Practice score 0.9959, final 1.0105 BTC, drawdown 1.45%,
  16 trades. It caught the rally late and was stopped out repeatedly by
  1.2% pullbacks, and fired two losing breakout trades in the early chop.
- **v2 (this commit):** breakout margin 1.0%, trailing stop 4%, code
  restructured into `parseLine` / `updateState` / `entrySignal` /
  `exitSignal`. Practice score **1.0408**, final 1.0597 BTC, drawdown 1.78%,
  3 trades. Parameter sweep showed a flat plateau (breakout margin
  0.9–1.0%, trail 4–6%, EMA 6–8/24–32 all score 1.0408), so the chosen
  values are mid-plateau, not a sharp optimum.

## Local test results (practice window 2026-12-01 → 2026-12-04)

Replayed with the kit's own frozen dataset and the house ledger engine
(`sim/btc-ledger/ledger.ts` from the kit's harness source) driving the bot
over lockstep stdin/stdout:

| bot | score (BTC) | final (BTC) | worst drawdown | trades |
| --- | --- | --- | --- | --- |
| hold baseline | 1.0000 | 1.0000 | 0.00% | 0 |
| momentum baseline | 0.6209 | 0.7880 | 21.20% | 440 |
| **this bot (v2)** | **1.0408** | **1.0597** | **1.78%** | **3** |

v2 trade log (fills): step 231 ETH buy 0.3000 BTC, step 231 RAY buy
0.3000 BTC, step 232 SOL buy 0.3005 BTC; all three held to the end-of-run
liquidation. Zero rejected orders, zero stderr output, exit code 0.

## Verification

- **Determinism:** the bot was run twice over the full 864-line practice
  input; both answer streams are byte-identical.
- **Edge cases:** empty stdin exits 0 silently; malformed/non-JSON lines
  are answered `{"action":"hold"}` and the bot stays in lockstep.
- **Runtime:** full 288-step replay finishes in ~0.3 s locally, far inside
  the 300 s wall budget; no network, no dependencies, Node 22+ runs
  `main.ts` directly.
