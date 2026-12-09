# Readiness scorecard

Audited revision: `02a837c` (`main`, 2026-11-02). Last verified: 2026-12-09. Nothing is deployed
(`docs/build/implementation-status.md` Baseline). Load this file only for readiness passes; load one
`nodes/<slug>.md` per task. Vocabulary and scope: `decisions.md` R-002, R-004.

| # | Node | Status | Owner | Top blocker | Verified |
|---|---|---|---|---|---|
| 1 | [design](nodes/design.md) | AT-RISK | consumer-ui lane | `/scan` and `/governance` show hardcoded demo passports as real; closet never calls the wardrobe service | 2026-12-09 |
| 2 | [product](nodes/product.md) | GAP | UNASSIGNED | No MVP cut, non-goals, activation event or analytics | 2026-12-09 |
| 3 | [service-design](nodes/service-design.md) | BLOCKED | UNASSIGNED | No browser sign-in in strict modes; no support, email or push path | 2026-12-09 |
| 4 | [solution](nodes/solution.md) | AT-RISK | foundation lane | Commerce, providers, assistant, jobs and ingress have no deployed entrypoint; brain fabricates `stub_` hashes on failure | 2026-12-09 |
| 5 | [engineering](nodes/engineering.md) | AT-RISK | foundation lane | Gates green (pytest 2233 passed, 17 xfailed) but verify code no member can reach; root `pnpm lint` and the cube test fail outside CI | 2026-12-09 |
| 6 | [privacy](nodes/privacy.md) | BLOCKED | foundation lane | Account erasure returns 503; 24 h media purge job is not deployed | 2026-12-09 |
| 7 | [risk](nodes/risk.md) | AT-RISK | foundation lane | No runtime kill switch; model budget ledger is in memory; `development` mode mints any identity | 2026-12-09 |
| 8 | [compliance](nodes/compliance.md) | GAP | UNASSIGNED | No terms, privacy notice, licence, DPIA or subprocessor list; region rules engine is dead code | 2026-12-09 |
| 9 | [data](nodes/data.md) | BLOCKED | foundation lane | No backup, restore or down-migration; legacy tables brain/policy query are created by no migration | 2026-12-09 |
| 10 | [full-stack-infra](nodes/full-stack-infra.md) | BLOCKED | repo owner | Chart omits six processes; no alerts, dashboards, log pipeline or DR | 2026-12-09 |
| 11 | [continuous-build](nodes/continuous-build.md) | BLOCKED | repo owner | `main` unprotected, zero rulesets: every gate is advisory | 2026-12-09 |
| 12 | [go-to-market](nodes/go-to-market.md) | GAP | UNASSIGNED | No ICP, positioning, pricing, channel or launch plan in the repo | 2026-12-09 |
| 13 | [finance](nodes/finance.md) | GAP | UNASSIGNED | No unit-economics model; code defaults allow cost with no revenue line | 2026-12-09 |
| 14 | [accounting](nodes/accounting.md) | GAP | UNASSIGNED | Points are a cash-valued liability with no ledger-to-books mapping | 2026-12-09 |

## Cross-node contradictions

1. **Product vs solution.** The contract's value loop needs an account; the only session creator is `/session/dev`, 404 in strict modes (`brandme-gateway/src/routes/v1/index.ts:89-98`). Meanwhile providers, commerce, orchestrator, chain and spatial hold roughly 27k lines with no member-reachable path.
2. **Privacy vs compliance.** Region YAML declares `right_to_erasure: true` (`brandme-core/policies/region/eu-west1.yaml`); the engine that would read it is never called and reads keys the YAML does not define (`brandme-core/policy/region_rules.py:95-115`); erasure itself returns 503 (`brandme_core/read_api/app.py:122-125`).
3. **Finance vs product.** Rewards carry a fixed cash rate and daily earn caps; `apply_credit` has no caller (`brandme_core/domains/rewards/credits.py:179`) and Brand.Me is not merchant of record (`brandme_core/domains/providers/payments/__init__.py:4-5`). The liability is defined; the way to honour or fund it is not.
4. **Continuous build vs infra.** CI is green on `main`, yet green is not enforced (unprotected branch) and the deploy path has no automatic rollback and no schema rollback (`.github/workflows/ci-cd.yml:480`, `brandme-data/spanner/migrations/runner.py:279-311`).
5. **Design vs service design.** In production mode closet, style, add and try-on are replaced by a "not ready" notice (`brandme-frontend/features/closet/SpatialModeGate.tsx:13-25`), so the wardrobe the product is named for does not exist for a real member.
6. **CLAUDE.md drift.** Three rows are stale at `02a837c`; listed in `nodes/engineering.md`.

## Launch order (what unblocks what)

1. Owner: apply rulesets, confirm GCP project, decide the MVP cut (nodes 11, 10, 2).
2. Sign-in, erasure, backup/restore drill (nodes 3, 6, 9). Nothing with real members ships before these.
3. Terms, privacy notice, points funding and ledger mapping (nodes 8, 13, 14) before rewards or commerce are mounted.
