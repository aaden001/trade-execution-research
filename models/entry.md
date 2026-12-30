# Entry policies v0.1

**Scope clarification:** v0.2 [order execution and scheduling](../research/execution-v2/scheduling.md) is the strict execution-only catalog. E02/E03/E05/E07 involve pattern/confirmation logic and are excluded from that baseline unless the upstream trigger is fixed and externally supplied. No signal generation should occur in execution research.

All are lab proposals. A strategy must supply an immutable opportunity/event time, direction, structural invalidation, optional level/zone, expiry and what confirmations can be observed. Entries execute on later eligible quotes or conservative next-bar open, never at a historical low/high retroactively. Opposite is symmetric; price rounding and costs per instrument.

| ID | Trigger | Reject/expiry | Compare |
|---|---|---|---|
| E01 market-confirmed | First executable quote after confirmed signal | stale signal, gap beyond risk or target, spread gate | universal baseline |
| E02 break-confirmed | Close crosses frozen trigger by >= tick, next event | no cross within 10 bars; invalidation | E01 when trigger available |
| E03 retest-confirmed | Later price touches frozen zone; close back on signal side | zone violated/expired; target already reached | E01, E04 |
| E04 passive-limit | Submit limit at predefined zone midpoint or edge only after signal | cancel after N bars; queue model; touch not guaranteed fill | E03; report missed fills |
| E05 retracement | Frozen impulse L/H known at confirmation; long zone H-[0.62,0.79]*(H-L), short mirror | no retest before expiry; require direction close in baseline | different bands and equally spaced controls |
| E06 time-window | Require otherwise valid signal in a predeclared clock window | calendar/DST or window ends before entry | same signals unrestricted, matched time controls |
| E07 multi-confirmation | Closed structure confirmation plus optional regime/volume filter | filter false or missing, no future bars | one filter at a time |
| E08 staged entry | Split total allowed risk 50/25/25 across original trigger, validated pullback, later favorable continuation | never add after protective invalidation; no over-risk | single-entry equal budget |
| E09 re-entry | One re-entry after exit only on a new causally distinct signal ID, cooldown >=3 bars | daily attempt/risk cap; no reuse of invalidated signal | one attempt / no re-entry |

Baseline parameters: 1 tick tolerance, max 10 bars entry wait, next-event latency, only one active opportunity per instrument/direction; set explicit bar interval for each study. Passive model requires bid/ask and queue assumption; with OHLC only report optimistic and conservative fill bounds, primary conservative. A time-window or contextual filter changes trade eligibility; compare per offered opportunity and per executed trade, not only wins. Scaling is separate from entry eligibility and uses combined risk constraints.

## Synthetic example
Long opportunity at 100, stop 99, zone 99.8–100.2, target 103, expires after 10 bars. Confirmed market simulates next quote 100.10 (risk distance 1.10 before friction). Retest model might wait for 99.9 then a confirmed close and next fill; passive limit at 100 may not fill despite an OHLC touch. All three must share same candidate ID and start data. A missed trade counts in opportunity-level results, not as a free win or loss.