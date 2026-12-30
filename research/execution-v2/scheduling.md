# Parent/child order scheduling and entry execution models

A parent intent specifies signed side d=+1 buy/-1 sell, authorized quantity Q, decision and arrival timestamps, venue eligibility, limit guard, max participation, completion deadline T. Fill quantities from child orders sum <= Q; leftover recorded rather than hidden. Split orders to fill fixed Q, not to increase position size. For exit liquidation the same algorithms consume signed reducing order and actual remaining position. No signal generation.

## Model catalog
| ID | Model | Rule / control | Failure mode |
|---|---|---|---|
| S01 | Immediate taker | All eligible Q via market or marketable limit at earliest arrival | market impact, sweep, cap non-fill |
| S02 | Passive join | Entire/slice Q joins best eligible same-side price with fixed timeout | queue, adverse markout, no completion |
| S03 | Price improvement | Improve same-side quote by one tick only if inside spread and cap; no crossing if maker requested | thin spreads, reprice churn |
| S04 | Passive then cross | Post until fixed TTL, cancel and reconcile, route remaining marketable limit if urgency permits | latency, missed fill, residual |
| S05 | TWAP | Q/N target children in N equal time windows; lot rounding residue assigned to last | market volume mismatch, drift |
| S06 | Forecast VWAP | Train volume curve w_i, sum=1; intended quantity Q*w_i; completion variance monitored | wrong forecast, information leakage |
| S07 | POV | At each period target cumulative eligible external market volume * p minus own executed cumulative qty, capped Q; no future volume | never complete on quiet days, own volume double count |
| S08 | Arrival/IS-adaptive | Increase urgency with time remaining, inventory and execution cost; fixed price guard | schedule model risk, impact, missed residual |
| S09 | Liquidity-adaptive | Child size min(remaining, maxChildQty, eligible displayed depth*cap, volume cap); spread/quote-age gate | displayed depth disappears, waiting risk |
| S10 | Route-aware | Score eligible venue quotes with fees, available depth, latency and reject status; choose lowest estimated cost under deadline | stale/incomparable books, routing conflicts, fees/currency |
| S11 | Reserve / iceberg | Fixed displayed slice, replenish after verified fills when venue supports | replenishment priority, leakage |
| S12 | Urgency ladder | Passive -> midpoint if available -> bounded marketable as fixed time/remaining budget gates fire | cancel and replace race, churn |
| S13 | Quantity staircase | Fill 25/50/25% of fixed parent at scheduled elapsed-time milestones | missed initial fill, not price-direction strategy |

Model definitions here are original research approximations, not clones of broker algorithms. Earliest decision times, caps, duration and quote freshness common. Use predetermined TTL/child intervals per dataset (e.g. 1/5/30 seconds for quote data, 1/5 bars for bar-only coarse studies), max participation 5/10/20% of observed external eligible volume, fixed budget cap, max 3 aggressive amendments per child in pilot; not trading recommendations. Do not use display iceberg to deceive or place non-bona-fide orders. All submitted child orders intended to execute within authorized quantity.

## Quantitative foundations
TWAP benchmark time-weighted quote midpoint over same parent window; execution schedule equal time is different from measured benchmark. VWAP benchmark sum(price*eligible traded volume)/sum(volume) over window. Known only at window end; forecast profile fitted on earlier days. POV uses realized external volume observed by decision, not end-of-day total. Never confuse VWAP algorithm with directional trading against VWAP.
Almgren-Chriss-style research objective minimize E[implementation cost]+lambda Var(cost) for fixed Q and deadline. Simple discrete proxy: holding inventory x_i, child n_i=x_{i-1}-x_i, interval dt. Temporary cost eta*n_i^2/dt, risk proxy sigma^2*dt*sum(x_i^2), plus fee/spread/impact assumptions estimated on training. This is simplified, not exact cross-asset impact law; compare lambda=0/low/high calibrated units and bound participation. Permanent impact modeled separately if validated; do not double-count historical movement as own impact. Small orders may not warrant slicing at all.
Adaptive urgency U=clamp(elapsed/T + k*(remaining_fraction-planned_remaining_fraction),0,1), k predeclared and frozen; choose from passive/marketable bounded orders based on U thresholds. Freeze feature set to execution mechanics (spread, depth, queue estimate, elapsed, remaining size, volume, latency). Do not change directional side or target because of a new market pattern. All changes traceable.

## Synthetic scheduling example
Q=100 shares; 4 equal intervals TWAP child targets 25/25/25/25. Forecast volume weights 10/20/30/40% -> 10/20/30/40 units. POV p=10%, observed external interval volumes 100,200,100,300 yields up to 10,20,10,30 newly targetable shares (70 cumulative if fills complete). Remaining 30 must be dealt with under predeclared deadline fallback (or reported unfilled). Not guaranteed fills.
Compare cost and completion for same order: immediate pays spread; waiting can improve price or miss price. Report schedule deviations, realized participation, child count, mean/p95 completion time, cancel/amend count, opportunity cost, impact/markout and price cap rejects. Do not select best model by completed fills only.

Sources: Almgren/Chriss [manuscript](https://static1.squarespace.com/static/5df018ec4c9d61288094246c/t/5e39db229a16b072d97fce9b/1580849954431/Optimal%2BExecution%2Bof%2BPortfolio%2BTransaction%2B_%2BAlmgren%26Chriss%2B1999.pdf), [Maglaras lecture](https://www.imperial.ac.uk/media/imperial-college/research-centres-and-groups/cfm-imperial-institute-of-quantitative-finance/events/distinguished-lectures/Maglaras-Lectures.pdf), [IBKR algorithms](https://www.interactivebrokers.com/en/trading/ordertypes.php).