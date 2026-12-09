# 11 Continuous Build — BLOCKED

Revision `02a837c`, verified 2026-12-09.

## Holds up
- Seven workflows. On every PR: `ci-cd.yml` (foundation `pnpm check` + `pnpm smoke`, all of `tests/` with emulators, gateway, chain, frontend, security scan, five image builds), `workspace-guard.yml`, `module-regression.yml`. Path-filtered: `chain-tests.yml`, `consumer-ui.yml`, `deploy-validate.yml`, `spatial-validation.yml`.
- No `continue-on-error` anywhere; `|| true` appears only on diagnostics (`ci-cd.yml:261,511,520-522`).
- One pnpm pin, one Node pin, frozen lockfile, enforced by `scripts/check-workspace.mjs`.
- Last 20 runs on `main` (newest 2026-11-03): all success. No run in the five weeks since.

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| BLOCKER | `main` is unprotected and the repo has zero rulesets, so no check is required to merge. The spec exists but is unapplied | `gh api …/branches/main` → `protected: false`; `…/rulesets` → `[]` (2026-12-09); `docs/build/security/branch-protection.md` |
| HIGH | Every push to `main` publishes images with a long-lived service-account key, no approval | `ci-cd.yml:308,366,382` |
| HIGH | Rollback is manual: `helm upgrade --wait` without `--atomic`; schema cannot roll back | `ci-cd.yml:480-481`, `data.md` |
| HIGH | `pnpm audit --prod` has no severity floor, so green depends on the advisory feed, not the commit (F-SEC-008). Observed 2026-12-09: PR #88 (Markdown only, lockfile identical to `main`) fails `Test Frontend` on 9 advisories published since 2026-11-03 (`ws` high; `next` <= 15.5.28 and `@effect/platform` moderate). `main` is red on this step for every PR until the pins move. Trivy fails only on CRITICAL with a fix | `ci-cd.yml:120,543`; run 48376975500 |
| MED | Twelve of thirteen actions are pinned by major tag, not SHA | workflows |
| MED | No `CODEOWNERS`, no Dependabot | `ls .github` |
| — | Deploy job: `v*` tags, `vars.BM_DEPLOY_ENABLED == 'true'`, `environment: sandbox`. Whether that environment requires reviewers is UNVERIFIED. No production deploy job exists | `ci-cd.yml:400-403` |
| — | The `live-domains` browser job runs a test-only composition with an HMAC assertion, not the deployable app; "wardrobe intake" is a direct API POST, not the `/add` UI | `brandme-frontend/lib/testing/dev-gateway.mjs:23-44`, `verify-live-domains.mjs:70` |

## Next
0. Dependency PR: `next` 15.5.29, `ws` 8.23.x, and an override or SDK bump for `@effect/platform`; update `docs/build/compatibility-lock.md`.
1. Owner applies the rulesets in `docs/build/security/branch-protection.md` (required checks, one review, no force-push).
2. `--atomic` on the deploy; pin actions by SHA; add `CODEOWNERS` and Dependabot.
3. Give `pnpm audit` a floor and Trivy a HIGH threshold with the existing triage file as the allow-list.

## Verify
`gh api repos/brandmeonline/Brand-Me-Labs/rulesets --jq length` ≥ 1 · a PR with a failing check cannot merge · a sandbox deploy with a broken image rolls back on its own.
