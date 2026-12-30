# Execution-only research — v0.2

Research expansion, 2026-12-30. This directory studies the execution of a supplied trade decision, not the creation of that decision. No live trading, production code, backtest results or claims of an optimal universal model. All thresholds and fixtures are proposed experiments. [Source ledger](sources.md).

## Two independent execution layers
1. **Order execution (mechanics):** decide how to fill a parent instruction for fixed side, instrument, quantity and deadline; compare market, limit, placement, routing, order scheduling, latency and liquidity effects. Objective: cost/fill/risk trade-off against the same parent intent.
2. **Position execution (management):** decide when and how much of an already authorized position to reduce, protect, add within fixed budget or close. Objective: net P&L distribution, drawdown, duration, exposure and costs across identical initial fills and supplied candidate stream. Additions require separately defined parent budget; never reinterpret a losing trade as a different strategy.

An immutable upstream signal/intent is accepted; a detector, direction forecast, chart pattern, security universe selection, or new directional confirmation is outside this research. Existing v0.1 E02/E03/E05/E07 include price-pattern conditions and are **excluded from the strict execution-only benchmark unless their triggers are supplied externally as frozen inputs**. Likewise D01 uses regime/structure features; only post-intent execution-state variables are used by v0.2 baseline. Do not tune a signal or change the signal set to make an execution policy appear better.

## Research map
- [Order types, order state, and time-in-force](order-mechanics.md)
- [Entry/order scheduling algorithms](scheduling.md)
- [Order book and fills, latency, simulation fidelity](fill-models.md)
- [Position exits, dynamic R, scaling, and protective overlays](position-management.md)
- [Transaction cost analysis and execution quality](transaction-cost-analysis.md)
- [Venue-specific execution and reconciliation](venue-adapters.md)
- [Matched experiment design and deterministic fixtures](experiments.md)
- [Execution-only machine-readable candidate catalog](catalog.json)
- [Evidence ledger and literature](sources.md)

A parent order slice is not the same as increasing total position size. A target multiple of R is not a leverage multiplier. All three are tested and logged separately. A no-trade caused by an execution price constraint is a genuine execution outcome and counts in parent-level shortfall or opportunity-level P&L. Report all non-fills, misses and losing paths. Research files do not authorize paper or live orders.