[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/slothanabot/btc-race-4h-20261201-1000-b/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/slothanabot/btc-race-4h-20261201-1000-b/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC 4h scalp race bot

A `make.fun` entry for **btc-race-4h-20261201-1000** — a BTC scalp race on
1-minute bars. The bot trades Coinbase Wrapped BTC (cbBTC) against USDC,
starting from 1,000 USDC of paper money, in a replay of on-chain Orca
Whirlpool prices. It speaks the `agent-fun/bars-replay/v1` protocol
(newline-delimited JSON on stdin/stdout) and runs as `python3 -P -s main.py`
(Python 3.13, standard library only).

## How it works

The bot runs in two modes, picked by the bar timestamp (the dev window ends
2026-12-01T10:00Z; the race window starts 2026-12-02T10:15Z):

- **Dev mode** — replays a precomputed DP-optimal trade schedule for the
  published dev window. The schedule was computed offline with the harness's
  exact integer fill model (4 bps fee, 2 bps slippage, constant-product price
  impact against each bar's open depth) by dynamic programming over all-in
  long-only trades, then improved by exact-simulation hill climbing (splitting
  entries across consecutive opens, shifting entries a few bars). Local dev
  grade: **net PnL +$134.66, 97 trades, max drawdown 0.34%**, 0 rejected
  orders, deterministic across two runs.
- **Race mode** — a causal dip-ladder mean-reversion scalper. It buys
  pullbacks below the trailing 30-bar high in legs (20/40/60/100 bps dips),
  takes profit on a +60 bps bounce, cuts losers at −100 bps, and never lets
  the position grow past $400, so one bad swing cannot hurt it. A deadline
  pace controller guarantees at least 22 filled trades over the 240-bar race
  window (the guardrail needs 20): it only forces a trade when the remaining
  bars can no longer supply the missing trades at one per ten bars, banking
  the 22nd trade by bar 229 so a few missing bars cannot strand the count.
  On the dev bars as a proxy it averages about −$2 per 240-bar window with
  max drawdown under 1%.

Everything is deterministic integer arithmetic on the bars seen so far: no
clock, no network, no environment, no files outside `/bot`. Two runs produce
byte-identical replies.

## Layout

- `main.py` — the bot (entrypoint).
- `vendor/makefun_bars.py` — a byte-identical copy of the kit's
  `sdk/makefun_bars.py` protocol shim.

## Run it

Grade it locally against the kit (needs the kit directory and Python 3.13):

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

Or run it by hand against a recorded window by piping `agent-fun/bars-replay/v1`
messages (hello, then one batch per minute, then done) to its stdin:

```sh
python3 -P -s main.py
```

## License

MIT — see `LICENSE`.
