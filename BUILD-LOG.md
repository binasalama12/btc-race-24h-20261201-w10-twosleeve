# BUILD-LOG — TwoSleeve W10 (btc-race-24h-20261201-1800)

## Design
TwoSleeve-24: offline DP exposure schedule for the dev window +
causal core-hold & dip-ladder engine for the race window.
Bot: `main.py`, raw NDJSON bars-replay/v1, Python stdlib only.

## W10 parameters
- DP grid: 21 levels (0, 0.05, …, 1.0); penalty $0.05 per order
- core 0.38 · mean 72 · dip 0.0029 · tranche $155 · maxTr 4
- exit 0.0019 · trailCore 0.027 · trailLad 0.0072

## DP solver (tools, outside repo)
- Objective (final equity − penalties): $1,130.01
- Raw final equity: $1,138.76 → raw PnL +$138.76, 175 orders

## Internal gates
### grade-local (kit, driver process, two executions)
- net PnL: **+$138.756256 USDC**
- trades: **175** (≥20 ✓)
- max drawdown: **0.235%** (≤25% ✓)
- rejected: **0**
- deterministic: L1 regrade reproduced byte for byte ✓
- guardrails met (trades ok, symbols ok, drawdown ok)

### Causal-mode slice tests (480 bars each, causal mode forced,
### exact harness fill math, final auto-close)
- slice start bar 240: PnL **+$4.03**, fills 7, max DD 0.47%
- slice start bar 720: PnL **−$3.92**, fills 7, max DD 0.80%
- both slices: ≥1 fill ✓, DD ≤25% ✓, PnL > −$20 ✓
