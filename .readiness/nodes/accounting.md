# 14 Accounting — GAP

Revision `02a837c`, verified 2026-12-09. No chart of accounts, revenue-recognition note, tax treatment or books mapping exists in the repo (grep: zero hits). This file maps what the code would generate. Treatment questions are for an accountant.

## Events the system produces that the books must absorb
| Event | Where | Accounting question | State |
|---|---|---|---|
| Points credited | `RewardEntries` kind `credit` (V005) | Each point carries a fixed cash rate once convertible: liability at issue, or expense at redemption? | No mapping |
| Points → credit | kind `reserve`; credit expires after 365 days (`rewards/credits.py:62`) | Breakage estimate; unclaimed-property exposure | No mapping |
| Credit applied to an order | kind `redeem` via `apply_credit` (no caller) | Brand.Me is not merchant of record: the credit is a payment to the merchant on the member's behalf. Who invoices whom? | Undefined |
| Reversal of spent points | "recovery due", offset against future credits (`docs/design/brandme/contracts/reward-rules.json` `accounting`) | Receivable from a member, or write-off? | No mapping |
| Partner benefit fulfilled | `benefit.fulfilled`, `funded` + `sponsor` required (`rewards/benefits.py:105-106`) | Sponsor receivable; contract evidence | No mapping |
| Affiliate commission | attribution recorded per provider (`providers/nordstrom.py:57`) | Recognise on merchant confirmation, net of returns; clawback on refund | Not earned yet |
| Orders, refunds | `Orders.payment_status` (V007); refunds are positive minor-unit amounts (`providers/payments/__init__.py:23-24`) | Pass-through, not revenue, if not merchant of record. Sales tax sits with the merchant: confirm | Unmounted |
| Model and infra spend | in-memory cost ledger | COGS vs R&D split; no durable record to reconcile to the provider invoice | `finance.md` |
| Development cost | — | Capitalise vs expense software development | Policy absent |

## Holds up
The rewards ledger is append-only with reversals as new linked entries, integer minor units, non-negative available balance, and a cause-uniqueness key (`reward-rules.json` `accounting`; `RewardEntriesByCause`). That is an auditable sub-ledger. What is missing is the bridge from it to a general ledger.

## Fastest failure
A refund after a credit was applied and after `decision_influence` points were paid to a friend for that purchase: three linked reversals across two members and a merchant, with no rule for which party bears the credit. The domain code handles the point reversal; no document says what the books do.

## Next 3
1. Accountant decides points treatment and breakage policy; record the rule here and the rate in `finance.md`.
2. Event-to-account mapping table for the rows above, plus a monthly export of `RewardEntries` and `Orders` totals that ties to it.
3. Settle the credit-on-merchant-order flow in writing (funding party, invoice direction) before `apply_credit` is wired.

## Verify
Mapping table committed · export script whose totals equal ledger sums on the emulator · a worked refund-after-credit example with journal entries.
