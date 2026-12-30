# Reusable simulation contract

## Interfaces
Opportunity: opportunity_id, strategy_version, profile_id, direction, instrument, venue, event_time_utc, available_at_utc, data_fingerprint, reference levels/version, confirmation state, optional zone and targets, invalidation, expiry, feature snapshot. No known future events.
EntryDecision: opportunity_id, entry_model_id/version, policy_config_hash, decision_time, validity/expiry, price constraints, desired risk budget, reason code.
PortfolioRisk: equity and marked open exposure (including unfilled reserves), simulated per-opportunity and daily loss/aggregate caps, quantity/lot rules, instrument limits, correlation and hedge exposure; accept/reject without changing strategy.
PositionState: parent id, fills, weighted price, leg stops, target ladder, initial risk budget, costs accrued, stop effectiveness timestamp, MAE/MFE based on available quotes, remaining quantities, earliest allowed next action.
ExitDecision: exit_model version, position/leg id, decision_time, action (close, partial, tighten, cancel, hold), effective time, reason; simulated fill separate.
ExecutionLog: order intent id, decision id, timestamp, market snapshot ID, requested vs filled quantities, model latency, quote, fees, slippage, reject/expiry reason. No broker API.

## Simulation risk limits
Predeclare total initial risk budgets, daily aggregate cap, number of attempts, concurrent correlated exposure, maximum leverage/notional, lot constraints and liquidation policy. Example research cap 0.25% starting equity per opportunity and 0.5% session loss budget (not live trading recommendation), caps increase sensitivity independently only before test. Quantity=floor_to_lot(budget / worst modeled per-unit stop loss including friction), zero -> reject. Instrument multiplier, currency conversion and stop distance explicit. Actual gaps can exceed modeled loss cap. For staged entries risk of all active and pending legs plus new leg must be <= original budget; don't subtract unrealized P&L as guaranteed cash.
Pairs spread positions need joint mark, hedge ratio and both leg fills; a price-R template is incompatible unless mapped to frozen monetary spread risk. Options require contract-specific nonlinear repricing, exercise/assignment and quote models; excluded baseline.

## Invariants
No future bar data; all level IDs immutable. Signal invalidation before fill = cancel. Side and stop cannot conflict. No duplicate entry. No increase in risk from stop widening or unauthorized adds. All orders/fills and no-trade outcomes logged. State should be restart/replay deterministic. For OHLC ambiguity use conservative assumptions; report tick validation. Calendar/holiday/DST, roll and corporate actions, bid/ask/spread, commissions, latency, funding/borrow and margin requirements included where applicable. Model slippage and adverse opening gaps; do not guarantee stop fill.

No live order routing, credentials or personalized account configuration.