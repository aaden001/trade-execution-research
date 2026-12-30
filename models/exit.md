# Exit policies v0.1

Each policy consumes a causal position state. Protective stop is mandatory; no widening to avoid recording losses. For single-leg position with entry P, stop S, tick-value/multiplier V, quantity Q, initial gross risk = abs(P-S)*V*Q plus modeled costs as specified in experiment. Freeze denominator at initial fill; scaling studies use planned total risk budget as common denominator and report initial-leg R separately. For long fixed price target P+n*abs(P-S); short P-n*abs(P-S). Report net R after fees and gap effects; nominal target does not promise realized nR.

| ID | Policy | Rule |
|---|---|---|
| X01–X05 | Fixed R | one full exit at 1, 1.5, 2, 3 or 5 gross price-R; protective stop or target first |
| X06 | Structural | exit at nearest predeclared eligible target ahead of entry; no target substitution when losing |
| X07 | Partial | 50% at 1R, 25% at 2R, 25% at 3R; remaining stop unchanged unless tested separately |
| X08 | Break even | after +1R favorable completed bar, amend stop toward entry plus estimated round-trip cost; effective next event; never claim guaranteed net zero |
| X09 | ATR trailing | following +1R activation, trail at favorable extreme minus 2*prior ATR(14) for long; short mirror; monotonically tighten, update once per closed bar |
| X10 | Structure trail | after +1R, trail behind newly confirmed favorable opposing swing with tick buffer; no unconfirmed pivot use |
| X11 | Time | close after 20 bars or end of valid session if earlier; protective stop remains |
| X12 | Momentum decay | exit after 2 completed bars against trend and signed movement below predeclared threshold; compare fixed time |
| X13 | Hybrid | take 50% at 2R, trail remainder per X09; overall hard expiry |
| X14 | Dynamic selector | choose fixed 2R or 3R or structural at entry based on frozen causal features; see dynamic policy |
| X15 | Protective loss-budget | shut down new entries after realized+unrealized session loss cap; close or retain positions only according to predeclared hard-risk rules; portfolio overlay, not target |

Competing exits priority: venue halt/forced close, protection stop triggered, target/partials triggered, time expiry, discretionary model updates. At simultaneous intrabar stop/target with OHLC resolve stop first unless tick order proves otherwise. Stops can gap; use executable quote not theoretical price. Limit target may partially fill; no retroactive fill from wick. Quantity rounds down to lot size; residue exits by protective/time policy. Fees on every execution. For multiple legs, close according to synchronized quote/hedge policy and record residual exposure.

## Synthetic R example
Entry 100, stop 99: 2R target 102 and 3R target 103 before costs. If path reaches 102 then returns to 99, fixed 2R may realize +2R gross while 3R may realize -1R; if it continues to 103, 3R may outperform. Break-even adjustment at +1R can exit at entry, still losing after friction. This is hypothetical path arithmetic, not a backtest.

No realized-loss policy tested by concealing losers, removing stops, or indefinite holding. Report unrealized equity drawdown, duration underwater, worst gaps, losing days and opportunity cost.