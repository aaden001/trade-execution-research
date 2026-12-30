# Position execution and exits — fixed signal, independent management

Post-entry execution consumes identical initial fills, side, authorized risk budget, protective invalidation and horizon. No strategy classification, technical pattern or fresh directional forecast. Signals used only as immutable external input; price path, executable quotes, elapsed time, remaining quantity and risk state govern management. All variants are proposals, not evidence of optimality. Place actual simulated closing orders using order mechanics & fill model.

## Normalization
Gross price-R distance = abs(P_entry - initial protective stop), monetary risk = price-R*contract point-value*quantity (multiply currency conversion if necessary). Freeze denominator including separately specified costs or use gross denominator and report net P&L; do not mix. For dynamic legs, normalize by preallocated total parent risk budget. Exit price target P_entry+d*k*price-R; fees/slippage can make net result differ. Price-only R not usable for nonlinear/multi-leg positions without mapping monetary exposure. Never widen the protective stop merely to avoid recognizing losses.

| ID | Policy | Research rule (long; mirror short) |
|---|---|---|
| P01 | Fixed multiples | Independent full exit at 0.5/1/1.5/2/2.5/3/4/5R or initial stop; fixed target from fill |
| P02 | Cost-adjusted target | Solve target so expected net R meets k after estimated round-trip friction; no guaranteed actual net R |
| P03 | Partial ladder | 50/25/25 at 1/2/3R; unchanged stop baseline | 
| P04 | Late partial ladder | 50/50 at 2/3R; same initial stop |
| P05 | Break-even | After favorable completed event +aR (a=0.5/1/1.5/2), amend stop to entry+expected costs per unit; only effective after venue ack |
| P06 | Profit-lock staircase | At +1/+2/+3R proposed stop levels 0/+0.5/+1.5R respectively, nondecreasing; compare P05 and static stop |
| P07 | Fixed-R trail | Activate at +aR, trail max favorable *executable mark* minus bR, a=1/2, b=0.5/1/1.5. Amend at interval or tick threshold; nondecrease |
| P08 | Percentage trail | Trail favorable mark by frozen percentage, activate only after predeclared favorable amount; normalized comparison |
| P09 | Volatility-scaled trail | Max favorable executable mark minus m*prior realized volatility price units (or ATR from completed data as execution volatility proxy); m fixed, monotonic stop |
| P10 | Target + trail | Simulate protective trailing order and fixed limit profit target as OCO; actual venue support/races apply |
| P11 | Retention ladder | close 50% at +2R then trail residual (1R distance); same initial stop; no post-exit switching |
| P12 | Time stop | close all at 5/10/20 bars or deadline, keep hard stop |
| P13 | Stagnation expiry | if after N bars MFE never reaches min threshold, exit next event; N=10, threshold=0.5R; not direction prediction |
| P14 | Giveback cap | after +2R MFE, close if current executable P&L surrenders >=50% of MFE; preserve initial protection |
| P15 | Dynamic target-by-time | before entry choose 2R or 3R according to remaining valid horizon, price guard and modeled cost; separately test target reduction as deadline approaches (never after target already hit) |
| P16 | Dynamic target-by-fill | choose preapproved target from actual average entry fill and cost budget; retain fixed supplied objective/price cap; no new signal |
| P17 | Capital protection | block new adds at loss-budget threshold; session equity drawdown circuit breaker; forced-close behavior predefined and separately tested |
| P18 | Fixed risk staged adds | one additional leg at +2R and another at +3R, risk envelopes 50/25/25; actual new executions may be rejected by aggregate risk |
| P19 | Favorable adds, alternate spacing | +1R/+2R, equal budget to P18, no averaging on adverse price; one action per threshold |
| P20 | Risk-based partial liquidation | once max exposure/cash/margin budget binds, reduce authorized position to cap; execution risk gate not strategy |

Partial ladder targets are limit orders subject to actual fills. For long trailing trigger use venue-specific reference; primary research mark = current executable bid (short ask), while trade/mark trigger variant explicit. Intra-bar fallback conservative and next event/ack for amendments. Gap beyond stop/target may invalidate hypothetical model; count outcome. Momentum/market structure filters are excluded here unless externally supplied as a fixed event; no directional prediction added to position policy.

## Dynamic 2R versus 3R research (execution state only)
State variables: time to deadline, frozen initial risk, effective entry after spread/fees, available executable liquidity, observed realized volatility for risk sizing, current MFE/MAE, remaining quantity, actual exposure. Candidate D-E1: choose 3R only if preapproved target room >=3R and at least 10 eligible execution intervals remain and cost estimate <=0.1R; else choose 2R if target room/time/cost pass; else record no admissible order. Do not invent market target if none supplied; fixed-R fallback separate. D-E2: once +2R reached (actual completed mark and no exit already matched), choose predetermined trailing runner if sufficient time/cost budget remains, else reduce/exit. At most one type switch; once per interval stop amendments, minimum one tick improvement; cancel outstanding target and reconcile fill before replacement. Compare with always 2R, always 3R, fixed trail AND same eligibility subset to isolate selector effects. Thresholds hypotheses; cannot assert when dynamically best before data.

## Execution frequency and risk
Fixed parent slicing to fulfill Q != scaling position up. P18/P19 reserve each leg budget plus unresolved order risk; no unsupported doubling in quantity. A price-R threshold crossed on gap triggers at most one authorized child; reevaluate later. Reject if original aggregate budget exceeded, residual protective quantity not confirmed, spread excessive, expiration, or already flat. Track distributions of adds per parent 0/1/2, partials, stop moves, target changes, re-entries (separate new parent only), total turnover/friction, risk-veto probability and effective exposure. Compare with single-entry full initial authorized risk and matched first-leg quantity benchmarks.

## Hypothetical price paths
Entry100, stop99, 100 shares, gross budget $100 (fees omitted). Path A: 102 then 99 -> fixed 2R +$200 if filled, 3R -$100; path B: 103 -> +$300 for 3R. Partial 50@102, 50@99 -> +$50; if 50@103 instead +$250. Break-even move on +1R then gap to 98.5 -> -$150, not zero. P06 at +2R stop +0.5R -> +$50 only if execution at stop, otherwise different. For each path model fees, bid/ask, available size, order acknowledgement and missed fills. Illustrative arithmetic only.

## Low drawdown versus no losses
Compare protective overlays with no overlay baseline (still protective initial stop), mark-to-market drawdown INCLUDING open loss, expected shortfall, time underwater, distribution of net R, probability of gap and stop nonfill, realized/unrealized equity, capital opportunity cost, loss streaks. No loss-free guarantee, no infinite holding, martingale or averaging down as default. Even cost-adjusted break-even can lose. A low drawdown model can sacrifice expectancy; publish Pareto frontier and confidence intervals rather than single winner. Evidence: [Glynn/Iglehart](https://www-leland.stanford.edu/~glynn/papers/1995/GI95a.pdf), [Leung/Zhang](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2895437), [Kaminski/Lo](https://doi.org/10.1016/j.finmar.2013.07.001), [SEC stop bulletin](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-15).