# TCA — execution quality, independent of strategy P&L

Define positive cost = worse execution for the parent side. d=+1 buy, -1 sell, Q parent quantity, p0 decision reference (typically executable side or midpoint specified), pa arrival reference, fill prices p_i/quantities q_i, q=sum(q_i), pT terminal reference at predeclared deadline; fees F (signed, rebates negative), all same currency; contract multiplier M. Compute half-spread and fills consistently with instrument. Do not use a random external venue price as executable reference. Unfilled parent cost is counterfactual opportunity cost, not cash loss.

## Parent metrics
Execution VWAP = sum(q_i*p_i)/q (undefined for q=0). Fill ratio=q/Q.
Decision-based implementation shortfall in currency:
IS = d*M*[sum(q_i*(p_i-p0)) + (Q-q)*(pT-p0)] + F.
Decomposition:
- delay cost = d*M*Q*(pa-p0)
- fill cost vs arrival = d*M*sum(q_i*(p_i-pa))
- unfilled opportunity cost vs arrival = d*M*(Q-q)*(pT-pa)
- explicit F
Sum equals IS. Signed bps = 10000*IS/(abs(Q*M*p0)), when positive reference. Report cash fees separately, no double charging real spread. Delay/market movement not automatically market impact. Reference terminal pT must be frozen in protocol, not best future quote.

## Fill metrics (quote benchmark for research, not regulatory filings)
Let m_r midpoint at order receipt, b/a best bid/ask, p execution price, m_h midpoint at horizon h after execution, d parent fill side.
- quoted spread = a-b, midpoint=(a+b)/2
- signed half-spread paid relative to midpoint = d*(p-m_r)
- effective spread = 2*d*(p-m_r)
- realized spread analog = 2*d*(p-m_h)
- signed price impact analog = effective-realized = 2*d*(m_h-m_r)
- trader markout = d*(m_h-p) (positive favorable to trader); normalize bps by reference, specify horizons 1s/5s/30s/1m/5m when resolution allows. Use execution-time midpoint separately from receipt-time midpoint for microstructure comparison. Use quantity weighting, explicit side, timestamps, stale/locked/crossed quote policy. SEC Rule 605 definitions/reporting apply to eligible US NMS stocks; these analogous research metrics do not establish compliance and are not a promise for other products.
- price improvement vs reference executable quote: long a_receipt-p, short p-b_receipt; can be negative; compare available depth/quote age.
- order-to-ack, ack-to-first-fill, first-to-last-fill, cancel-to-ack p50/p95/p99; ratio partial/reject/cancel/timeout, completion before deadline; fees per unit, maker/taker mix, order and amendment counts.
- VWAP benchmark slippage d*(execution VWAP-market VWAP) over same window; TWAP midpoint benchmark likewise. Full-window benchmark not available at entry, evaluation only.

## Synthetic cost decomposition
Buy Q=100, decision midpoint 100.00, arrival 100.10, fill 70 at 100.20, 20 at 100.30, 10 unfilled at terminal 100.50, fees $2, M=1.
Delay $10.00; filled vs arrival = 70*0.10+20*0.20=$11.00; unfilled vs arrival =10*0.40=$4.00; fees $2.00; total $27.00 =27 bps of $10,000; fill ratio 90%, fill VWAP 100.22222. Cash paid beyond decision for filled shares + fees $22.00; opportunity cost $5.00 for unfilled 10 relative to original decision. No actual trade.
Pure position P&L from actual fills minus fees is separate and does not subtract IS again (would double count friction). Report gross theoretical path and net realized plus open P&L.

## Execution quality attribution
Compare synchronized authorized intent across routes or simulators, normalize instrument/currency/tick/size/order type/time/quote entitlement/session/fees. Latency, liquidity, spread, price caps and queue uncertainty can explain differences. For broker integrity research, flag reproducible residuals relative to relevant executable quotes with confidence and alternative explanations, not accusations. Missing quote feed or timestamps -> unknown, not evidence of misconduct. Reference venue mid not a guarantee of obtainable price. Apply own market-impact stress only when justified, disclose counterfactual assumption.
Sources: Perold [reprint](https://doi.org/10.1515/9781400829408-014), [CFA trade evaluation](https://cdn.finexetf.com/docs/CFA_Institute_Investment_Series_CFA_Institute_Portfolio_Management.pdf), [SEC Rule 605 FAQ](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/frequently-asked-questions-rule-605-regulation-nms), [2024 Federal Register amendments](https://www.govinfo.gov/content/pkg/FR-2024-04-15/pdf/FR-2024-04-15.pdf).