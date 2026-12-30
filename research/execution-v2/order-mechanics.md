# Order mechanics and lifecycle

## Order catalog (execution only)
Input: authorized side, quantity Q, instrument, price bounds, urgency, valid interval and supplied stop/target constraints; do not alter signal direction.

| ID | Type | Mechanism | Primary trade-off |
|---|---|---|---|
| O01 | Market | Take available opposite liquidity, sweep multiple levels if required | speed vs unknown final price; price protection varies |
| O02 | Marketable limit | Cross spread within maximum buy/minimum sell price | price cap vs no/partial fill |
| O03 | Passive limit | Post at specified eligible price, rest until fill/cancel | spread capture vs queue, adverse selection and non-fill |
| O04 | Midpoint/pegged | Price tracks permitted reference under explicit cap | possible improvement; availability, amend priority and non-display uncertainty |
| O05 | Post-only | Maker-only placement; crossing behavior reject/cancel/reprice per venue | reduced taker exposure vs missed fill |
| O06 | Stop market | Trigger per venue rules, then market order | execution priority vs gap/slippage |
| O07 | Stop limit | Trigger then limit with explicit offset | price constraint vs unfilled loss exposure |
| O08 | Trailing stop | Trigger moves monotonically with favorable reference | protection vs premature exit; actual fill may gap |
| O09 | Bracket | Entry + protective stop + target contingent orders | atomicity/partial fill and quantity update risk |
| O10 | OCO | Cancel sibling on execution per venue semantics | cancel race, over-exit/accidental reversal risk |
| O11 | Iceberg/reserve | Disclose part of authorized Q; replenish per venue priority | indication/market impact vs priority loss |
| O12 | Reduce-only | Exit-only cap linked to position; support depends on product | avoid unintended opening; handling of partials and rejects |

Time-in-force is orthogonal: DAY, GTC, GTD, IOC (fill immediately available quantity then cancel remainder), FOK (immediate whole quantity or cancel), AON (whole quantity but may rest, venue dependent). Test combinations only where actually supported; unsupported type rejects rather than silently substitutes. Market orders can be price-protected, rejected, partial or halted; stop trigger source (trade/bid/ask/mark/index), direction, sessions, broker-held vs exchange-held and trail reference must be explicit. Equity rules cannot be assumed for derivative venues.

## Canonical state model
IntentCreated -> RiskReserved -> SentPendingAck -> Working -> PartiallyFilled -> Filled / Canceled / Expired / Rejected. PendingCancel and PendingReplace are nonterminal; a fill received while pending is valid (FIX order-state scenarios). UNKNOWN is an explicit state when timeout/disconnect loses confirmation. State is based on reconciled venue event stream, never merely HTTP 200. A cancellation is a request until confirmed; do not re-submit an unknown order blindly. Trade correction/bust reverses recorded fill and triggers reconciliation.

Record parent ID, client order ID, venue order ID, replacement chain, event ID, fill ID, original/remaining quantity, effective timestamps, sequence, receive timestamp, source, reason codes. Deduplicate fills by venue+account-scope+execution_id (simulation account pseudonym); distinguish status snapshots from delta. Cumulative qty never decreases except explicit authenticated correction/bust. Durable intent identity survives retry/restart. Pending risk reservation released only after confirmed terminal/reconciliation. Enforce full quantity incl. pending children, reduce-only and protective exposure invariant. Use atomic OCO if available but still test late sibling fills; in simulated non-atomic OCO handle by explicit corrective flatten workflow, never claim impossible race-free behavior.

## Positive/negative fixtures
- Buy 100 at limit 100.02, current ask 100.01 size 40, next ask 100.03: at most 40 fills, remaining 60 rests/cancels per TIF; no fill above 100.02.
- IOC 100 only 40 available -> remainder 60 canceled. FOK -> no fill; reject if adapter unsupported.
- Sell stop 99, next executable bid 97: stop market fill may be 97, stop-limit 98 remains unfilled; record open exposure and elapsed time, not hypothetical exit at 99.
- Parent 100, 40 filled while cancel pending, cancel ack remaining 60. Duplicate fill report -> still 40. Replace requesting remaining 80 would exceed parent -> reject.
- Bracket qty equals *actual filled* parent amount; target partial 30 of 40 leaves protective quantity 10 after confirmed amendment; model in-flight old stop and possible over-exit. Disconnect while cancel unknown -> freeze new capacity, reconcile before retry.

Sources: [SEC order bulletin](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-15), [FIX state transitions](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf), [IBKR order types](https://www.interactivebrokers.com/en/trading/ordertypes.php), [Coinbase order management](https://docs.cdp.coinbase.com/coinbase-app/advanced-trade-apis/guides/orders).