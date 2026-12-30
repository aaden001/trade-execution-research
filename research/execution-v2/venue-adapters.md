# Venue and broker execution capability research

Generic execution policy should consume declarative capabilities rather than assume all routes behave alike. This file describes research requirements, not live adapter implementation. No accounts, credentials or order submission.

| Venue / source | Known documented behavior | Required mapping/limits |
|---|---|---|
| Coinbase Exchange [matching engine](https://docs.cdp.coinbase.com/exchange/concepts/matching-engine) | price-time continuous book; self-trade prevention | distinguish Coinbase Exchange vs [Advanced Trade API](https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/guides/orders); product-specific TIF, trigger, maker/taker fees and precision; STP explicit |
| CME Group [matching overview](https://www.cmegroup.com/education/articles-and-reports/overview-what-makes-ags-markets-work) | FIFO and alternative allocation/hybrid methods documented in specific markets | obtain actual product's matching algorithm, tick size, multiplier, calendar, halt/price limit, stop types; don't generalize agriculture examples to all contracts |
| Interactive Brokers [order types](https://www.interactivebrokers.com/en/trading/ordertypes.php) | multiple broker/venue order types and algos, adaptive priority and arrival price documented | broker-held vs native, supported asset/route/TIF, order-id and execution reports, paper fidelity; generic simulator not a replica of IBKR |
| Alpaca [paper vs live](https://alpaca.markets/support/difference-paper-live-trading) | paper fills from quotes, no real exchange routing | verify order support, broker feed vs consolidated quotes, simulated/real fee and fill assumptions; paper is not market impact or queue proof |
| OTC FX/CFD | no central universal book assumed | broker quote basis, bid/ask trigger, contract/margin, order rejection/requote semantics, venue vs reference feed; acquire provider docs before modeling |
| Other crypto venues | unknown until official API/market rules checked | confirm matching, STP, price/quantity increments, fee tier, trigger mark/index/trade, rate limit, order replay |

## Capability schema
venue_id, broker_id, asset_class, product_id, client API version, documentation date, time-in-force list, order types, native/broker synthetic type, matching algorithm/unknown, precision/tick/lot/min-notional, supported trigger source/session, price protection, maker/taker fee schedules and account tier (synthetic test tier), self-trade policy, amend priority, reduce-only, bracket/OCO atomicity/partial semantics, halt/calendar, order rate caps, quote data type/entitlement, event sequence/reconnect behavior. Unknown -> fail closed or explicitly bounded simulator, never infer.

## Integration checks
1. Same parent intent but independent venue adapters and fixed risk; no private broker account data in a public repo.
2. Build order-event reconciliation against FIX-like state transitions and venue snapshots, timestamp offsets, duplicate idempotency, delayed ack, cancel race, fill correction, fee and rounding.
3. Compare paper/synthetic estimates with permitted historical execution logs only when legally authorized and anonymized; paper and live not equivalent. Do not execute real trades to collect data in this research.
4. Detect anomalies as observations: fill beyond valid limit (after correcting amendments/currency), duplicate fill, unexplained overfill, stale benchmarks, rejection, abnormal latency and residual slippage. Check data and terms first. A market-order slippage or adverse stop fill is not proof of unfair treatment.
5. Keep audit record of original order intent, quote context, timestamps, state transitions and venue response. Respect exchange/provider rules and all data redistribution restrictions. No regulatory conclusions without appropriate review.