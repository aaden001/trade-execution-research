# Dynamic selection, scaling and execution frequency

**Scope clarification:** v0.2 [position management](../research/execution-v2/position-management.md) isolates execution-state variables; D01's directional regime and D02 structure/momentum indicators are legacy hybrid hypotheses, excluded from the strict baseline. Only immutable externally supplied targets or instructions may constrain execution.

The aim is to learn *when* 2R vs 3R is warranted instead of tuning retrospectively. Start simple; every action uses only closed data available before decision.

## D01: entry-time target selector
Freeze features before initial fill: normalized recent directional efficiency E = abs(P_last-P_first)/sum(abs(close differences)), zero denominator -> abstain; signed trend alignment; ATR(14) from prior closed bars; current spread relative to historical median, distance to known target / initial risk, session time remaining. Define E over last 20 completed bars on declared interval. Regime labels: trend when E>=0.55, range when E<=0.25, intermediate otherwise. No price prediction claim.
- If a known objective is at least 3R away, trend regime agrees with signal, enough time remains (>=10 execution bars), and spread gate passes, select 3R.
- Else if room to objective >=2R and time remains >=5 bars, select 2R.
- Else abstain; if no known objective, apply separately tested fixed-target fallback, not a manufactured level.
- Costs and risk gate applied at actual quote, may reject if reward ceases to qualify. Lock target after fill in D01. Compare with 2R always, 3R always, structural always, and matched eligibility fixed model. The thresholds are hypotheses, not established optimal rules.

## D02: post-entry dynamic management
At each completed bar after entry, update favorable excursion, time remaining, volatility and newly confirmed pivots. If price first reaches a completed close >=+2R and regime still agrees, a predeclared variant allows switch from 3R cap to a trailing runner; never move a filled target, do not change after exit. If momentum deteriorates, close next event or tighten stop per policy. Limit 1 change of exit type; protective amendments at most once per bar and only if improvement >=1 tick. Log eligible decisions, updates proposed, vetoed, executed and outcomes. Compare against identical policy without switching. Clock-only 2R/3R selection never implies 100% success.

## D03: scale in on favorable movement
Separate research from selecting targets. Test additions at +1R and +2R or at +2R and +3R, measured from first fill and initial stop; only on later completed bars, one add per threshold, maximum two adds per parent opportunity. No additions on adverse movement in v0.1. New leg needs its own stop and accepted risk quote; model stop-amendment latency. Allocate 50/25/25 of planned risk budget; unresolved orders reserve worst-case budget. Do not infer that unrealized profit eliminates gap risk. No increase in total risk budget upon favorable excursion. If quote gaps beyond levels allow at most one add then re-evaluate on later bar, not simultaneous duplicated fills.

## D04: dynamic partials
Predeclare 50% at 2R, remaining 50% either 3R or structure trail based on a decision at entry; if tested midtrade choose via D02 causal logic only. Report realized and unrealized equity on every timestamp. Compare fixed whole position exposure using identical risk.

## Frequency measurements and controls
There is no predetermined count of valid market decisions. Measure signals, accepted entries, rejections, fills, adds, cancels, amendments, partial exits and forced closes per day/profile/instrument, plus distribution and 95th percentile. Report opportunity rate, conditional policy usage (2R vs 3R), outcome by selected model, transaction costs and churn. Dedup by (experiment, opportunity_id, policy_id, decision_type, threshold_id); replay must produce identical action IDs. On each event: protective risk first, process confirmed fills, then policy actions; no recursive same-event re-entry. Baseline max one parent per instrument/session, two staged adds, one re-entry only in E09 variant and daily budget cap. Use bar-close scheduling with real tick monitoring for protective stops when available. All controls hypothetical until validated.