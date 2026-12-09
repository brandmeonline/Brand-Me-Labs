# 13 Finance — GAP

Revision `02a837c`, verified 2026-12-09. No unit-economics model, COGS, margin, burn or runway figure exists in the repo (grep: zero hits). The numbers below are ceilings derived from code defaults, not usage data.

## Cost drivers the code defines
| Driver | Ceiling per member | Source |
|---|---|---|
| Model calls (commerce assistant) | $1.00 per task, $5.00 per day → up to $150 per 30 days. Model priced at $4 / $20 per million tokens in/out | `brandme_core/orchestrator/model_planner.py:72-83`, `anthropic_adapter.py:46-52` |
| Model calls, whole environment | $50 per day: ten members at their cap exhaust it | same |
| Rewards credit at 1 point = 1 cent | Wired daily caps: decision responses 100 + accepted proposals 100 + decision influence 100 + surveys 30 = 330 points → $3.30 per day, about $99 per 30 days; plus 250 per week (corrections) and 200 per month (repairs) | `brandme_core/domains/rewards/rules.py:39-61`, `credits.py:60` |
| Rewards, no-purchase floor | Three surveys a day → $0.30 per day, about $9 per 30 days, for answering quizzes | `rules.py:60-61` |
| Try-on jobs | 10 per member per day; provider and unit price not chosen | `brandme_core/domains/media/service.py:83,330` |
| Spanner, GKE, storage, Midnight fees | UNVERIFIED: nothing deployed, no sizing | — |

## Revenue lines the code defines
Affiliate commission only, and the programme approval is not held (`brandme_core/domains/providers/nordstrom.py:3-39`). Brand.Me is not merchant of record (`providers/payments/__init__.py:4-5`), so it takes no margin on orders. Partner benefits must be sponsor-funded (`rewards/benefits.py:105-106`), which is a cost offset, not revenue.

## Where margin goes negative
At any usage. Revenue per member is zero today, so the first survey completed is a loss, and the model cap alone permits $5 a day against it. The rate is labelled a dev default (`credits.py:7`); nothing records what the launch rate is or who pays when a credit is applied to a merchant's order.

Mitigating fact: none of these costs can be incurred yet. `apply_credit` has no caller, the assistant is unmounted and demo-only, try-on is simulated.

## Next 3
1. Build the model outside the repo (spreadsheet), then commit its assumptions here: revenue per active member per month by line, cost per workflow (model task, try-on job, point issued), fixed infra.
2. Set the points rate and caps from that model, not from the dev default; decide the funding source before `apply_credit` gets a caller.
3. Persist the cost ledger (the `CostLedger` protocol already anticipates a Spanner form, `budget.py:8`) so the caps hold across restarts and replicas, and export spend per member per day.

## Verify
Assumptions table in this file with dates · `RATES` and `ModelBudget` values cite it · a durable ledger test that survives a process restart.
