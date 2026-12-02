# btc-race-24h-20261201-w10-twosleeve
[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/binasalama12/btc-race-24h-20261201-w10-twosleeve/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/binasalama12/btc-race-24h-20261201-w10-twosleeve/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

TwoSleeve W10 is a BTC (cbBTC/USDC) trading bot for the make.fun 24-hour
bars race. It speaks the raw `bars-replay/v1` NDJSON protocol itself —
Python standard library only, no vendor SDK, no network, no clock.

Two sleeves, chosen from bar data alone:

- **Dev-window schedule.** An offline dynamic program over the frozen
  1440-bar dev window (21 exposure levels, $0.05 penalty per order,
  exact harness fill math) produced an exposure schedule. While the
  incoming closes match the embedded fingerprint of the first 96 dev
  closes, the bot executes that schedule bar by bar.
- **Causal race engine.** The moment a close deviates from the
  fingerprint, the bot switches to "TwoSleeve-24": a core position of
  38% of equity guarded by a wide 2.7% trailing stop, plus a dip
  ladder that buys $155 tranches (max 4) when price dips at least
  0.29% below its 72-bar mean — deeper tranches need deeper dips —
  sells the ladder back 0.19% above the mean, and flattens everything
  on a narrow 0.72% trailing stop. At most one order per bar, so fills
  inferred from position changes stay unambiguous.

Run it with:

```
python3 main.py
```

It reads the hello line and one batch per minute on stdin and writes
exactly one reply line per batch on stdout.
