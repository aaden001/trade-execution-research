# Evidence and research questions

## Definitions
R means frozen initial monetary risk, including estimated entry/exit friction if specified. A target of 2R seeks twice that risk; 3R seeks three. A price move 2R is not doubling account equity or doubling trade size. Scaling in at +2R or +3R is a separate decision; size multipliers are distinct again, increase exposure and require independent caps. Do not mix results.

## Evidence ledger (retrieved 2026-12-30)
- Kathryn M. Kaminski and Andrew W. Lo (2014), [When do stop-loss rules stop losses?](https://doi.org/10.1016/j.finmar.2013.07.001), Journal of Financial Markets 18, 234–254. Paper abstract and highlights reviewed. Their portfolio exposure rules can help in momentum regimes but reduce expected returns under their random-walk assumptions. Different horizon/model from intraday stops; does not establish that a fixed stop or break-even policy always helps.
- David H. Bailey, Jonathan Borwein, Marcos López de Prado and Qiji Jim Zhu (2015 manuscript), [The Probability of Backtest Overfitting](https://ssrn.com/abstract=2326253). Abstract reviewed. Selecting a winner among many parameter trials can create apparent edge; log all configurations and assess multiple comparisons and selection instability. No endorsement of a specific trading model.
- Gao, Han, Li and Zhou (2018), [Market intraday momentum](https://doi.org/10.1016/j.jfinec.2018.05.009), JFE 129(2). Abstract reviewed in earlier research; opening-period returns predicted closing-period returns in historical SPY data. Motivation for context features, not a direct entry/exit threshold test.
- Carol Osler (2002), [Stop-Loss Orders and Price Cascades in Currency Markets](https://www.newyorkfed.org/research/staff_reports/sr150), abstract reviewed earlier: stop clustering can reinforce moves. Stops do not guarantee execution price and a stop-out need not imply manipulation.

## Questions
1. Which fixed R targets maximize net expectancy at comparable risk, and how do they change hit rate, holding time and drawdown?
2. Does a threshold-triggered break-even stop improve tail behavior enough to offset premature exits? Track missed later targets after break-even.
3. Does scaling out reduce drawdown while preserving enough upside? Does scaling in improve trend capture after accounting for total exposure?
4. Can a causal regime policy select 2R vs 3R or trail vs fixed with measurable improvement over the best fixed model chosen before holdout?
5. How often does each policy produce entries, orders, amendments, partial fills, exits and abstentions? What is the effect of event frequency, fees and latency?
6. Do no-realized-loss/very-low-drawdown hypotheses hide open loss, time underwater, rare tail loss, or capital lockup? Evaluate mark-to-market, not only closed trades.

## No-loss claim
No ordinary entry/exit policy can guarantee never losing. Even stop at entry may incur commissions, spread, gaps, slippage or missed fills. Refusing to exit losing trades conceals rather than removes loss. Averaging down or martingale can increase tail risk substantially; excluded from v0.1 baseline. Test break-even and capital-protection hypotheses, not guarantee. Use conservative stress scenarios and label models by actual mechanism.