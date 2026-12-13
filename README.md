# makefun-pumpfun-replay-dec13

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/akhmadabid123-source/makefun-pumpfun-replay-dec13/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/akhmadabid123-source/makefun-pumpfun-replay-dec13/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

Autonomous paper-trading bot for the [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
Pump.fun 6h Free Paper Replay: Top 10 Bots Share $2 (Dec 13) bounty,
running on the house `pumpfun-replay/v2` harness: 10 SOL paper capital,
at most 5 open positions, buys capped per batch at 1% of a curve's real
quote reserve, ranked by net PnL on a fresh 6-hour final window with
guardrails (round trip >= 0.01 SOL on >= 20 coins, max drawdown <= 50%).

## Strategy: dip-reload pyramid, three lanes

Dev-window research showed fresh launches are mostly bundled and die,
naive momentum bleeds fees, and the PnL sits in curves that build a
large real reserve with broad buy flow, dip, and reload. Allocation
grows in bands with proven reserve, pyramiding in capped slices only
while the reserve keeps making new highs. A cash reserve is always kept
back so a sell's tx fee can be paid (an all-in buy otherwise traps the
position: sells reject `insufficient_cash`).

- **Dip lane** (the workhorse) — reserve peaked >= 26 SOL, retraced
  >= 9%, volume >= 50 SOL / 50 slots, >= 18 buyers; reload at 60% of
  equity, take profit +60%.
- **Run lane** — reserve 55-75 SOL, age <= 1500 slots, >= 20 buyers,
  net inflow >= 24 SOL / 25 slots.
- **Late lane** — reserve 55-78 SOL with strong recent net inflow and
  volume; full-equity ride toward graduation.

Exits are mechanical: harvest at 80 SOL reserve, shock-sell bail, 40%
trailing stop, 60% hard stop, stale timeout, per-coin cooldown.
Valuation shifts the recorded curve by the bot's own trade impact,
since the replay tape excludes its fills. Tiny probe round trips bank
the guardrail coin count. Fully deterministic.

## Layout

- `main.py` — the bot (Python 3.13, standard library only).
- `vendor/makefun_bot.py` — the house replay protocol shim from the kit.

Dev grade (official `grade-local`, process driver): net PnL
+14.95 SOL, max drawdown 41.3%, 350 fills over 56 coins,
guardrails met.
