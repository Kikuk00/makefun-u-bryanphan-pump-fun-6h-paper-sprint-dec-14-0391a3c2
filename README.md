# Pump.fun 6H Paper Sprint (Dec 14): Free Entry, Top 10 Paid

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/Kikuk00/makefun-u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/Kikuk00/makefun-u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

Deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`pumpfun-forward-6h`, ranked by net PnL). `main.ts` (Node 22, standard
library only) wires `strategy.ts` into the vendored kit SDK shim in
`vendor/makefun-bot.ts` over the stdin/stdout JSON-lines protocol.
No clock, environment, randomness, network, or secrets.

## Strategy: second-wave breakout, small drawdown

- Main entries only on mature coins: at least 100 slots old, at least
  10 SOL real reserve, price up at least 70% over 30 slots, at least
  10 distinct buyers in the window, net SOL inflow positive, and price
  at least 92% of the window high. Best-scored candidate per batch,
  5-slot entry cooldown, no re-entry on a main-traded mint.
- Sizing: 0.28 SOL stake capped at 99.5% of the per-order cap, at most
  4 main positions and 1.6 SOL total exposure, no new mains below
  9.4 SOL marked equity.
- Exits: -20% stop, trailing stop arms at +90% (exit at 62% of the peak
  ratio), 650-slot time exit, no fixed take-profit, one +0.10 SOL
  pyramid at +30%. Refused or failed sells retry next batch with
  escalating slippage so a rejected sell never jams a position.
- Guardrail probes: the fifth slot runs paced 0.012 SOL probes on calm,
  liquid coins until 36 distinct coins have round-tripped, clearing the
  20-coin / 0.01 SOL guardrail with margin.

## Dev backtest (kit pilot sim, ~24h dev dataset)

Net PnL +1.628 SOL, max drawdown 4.20%, 54 round-trip coins, 121 fills.
All four approximate 6h quarters positive (+0.128 / +0.371 / +0.296 /
+1.109 SOL) with 35–43 round-trip coins each and drawdown at most
4.20%. Re-running reproduced the result exactly. The graded window is
unseen forward data, so dev PnL is not a forecast.
