# 7 Risk — AT-RISK

Revision `02a837c`, verified 2026-12-09. Security detail: `docs/audits/2026-11-01/claude-opus-02/evidence/security/findings-independent.json` (26 findings; deltas below).

| # | Sev | Risk | Blast radius | Control today | Evidence |
|---|---|---|---|---|---|
| 1 | HIGH | Tag deploy runs migrations then `helm upgrade --wait` without `--atomic`; a failed DDL batch leaves an `applying` row and every schema-asserting service refuses to start | Whole environment down, manual exit only | `repair` marks applied without checking DDL | `.github/workflows/ci-cd.yml:480-481`, `brandme-data/spanner/migrations/runner.py:206-251,303-309` |
| 2 | HIGH | No runtime kill switch for purchases, model calls or chain writes | Cannot stop a bad behaviour without a redeploy | Boot-time mode, per-subject `ProcessingFreezes` | grep, 2026-12-09 |
| 3 | HIGH | `main` is unprotected; any writer can push unreviewed code, and every push publishes images with a long-lived key | Supply chain | none | `continuous-build.md` |
| 4 | MED | A gateway started with explicit `development` needs no emulator; `IDENTITY_PROVIDER` defaults to `dev`; `/session/dev` then mints a session for any identity, and the Origin check is skipped when the header is absent | Full account takeover if one env var is wrong | Helm values say sandbox/production only (helper UNVERIFIED) | `brandme-gateway/src/middleware/mode.ts:47-53`, `config/index.ts:77`, `routes/v1/index.ts:94` |
| 5 | MED | Model budgets ($1 task, $5 member/day, $50 environment/day) live in an in-memory ledger: reset on restart, multiplied per replica. The environment cap is also a denial of service: ten members at their cap stop the assistant for everyone | Cost and availability | Planner is demo/development only | `orchestrator/model_planner.py:72-83`, `orchestrator/budget.py:53` |
| 6 | MED | Rate limiter and assertion replay cache are per process | Limits double at 2 replicas | documented | `rateLimiter.ts:56` |
| 7 | MED | Brain fabricates success hashes on orchestrator failure | False provenance shown as verified | none | `brandme-core/brain/main.py:156-165` |
| 8 | MED | `.mcp.json` runs `@21st-dev/magic@latest` unpinned with the key in argv | Developer machines | none | `.mcp.json:6-8` |
| 9 | MED | Governance records a caller-supplied `reviewer_user_id` as approver | Forged approvals | Refuses strict modes at import | `brandme-governance/governance_console/main.py:42,150` |
| 10 | LOW | Gateway exits on SIGTERM without draining | Dropped requests on every rollout | none | `brandme-gateway/src/index.ts:106-107` |
| 11 | LOW | Vendor concentration: Spanner, one model provider, Midnight Preprod never observed | Lock-in | adapters exist | `CLAUDE.md` chain row |

## Next 3
1. Add `--atomic` and a pre-deploy Spanner backup step; make `repair` verify the DDL it blesses.
2. One config-reloadable switch per side effect (purchase execute, model call, chain write), checked at the call site.
3. Refuse `development` on the gateway unless an emulator host is set, matching the Python preflight.

## Verify
Gateway test: `BRANDME_MODE=development` without emulator env exits non-zero · switch test per side effect · deploy dry run on a throwaway database with a deliberately failing migration.
