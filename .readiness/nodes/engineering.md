# 5 Engineering — AT-RISK

Revision `02a837c`, verified 2026-12-09. Prior work: `docs/audits/2026-11-01/` (both packs and `claude-opus-02/RECONCILIATION.md`).

## Evidence on record
- Last recorded gate counts on `main`-equivalent content: Test Core 2194 passed, 20 skipped, 17 xfailed (run 41523044806); gateway 169/169; chain 90/90; `pnpm smoke` 7/7 (`docs/build/implementation-status.md` Acceptance evidence).
- CI on `main` at `02a837c`: Build/Test/Deploy, Consumer UI, Module Regression, Workspace guard, Deploy manifests all green (2026-11-03).
- Local re-run of the gates at this revision: IN PROGRESS when this file was written; counts are added below when it completes.

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| HIGH | Green does not mean reachable: the largest tested domains (commerce, providers, orchestrator) have no production caller, so their tests verify code no member can run | `solution.md` F-ARCH-001 |
| MED | Three legacy suites named in older docs do not pass; known-broken tests are quarantined as xfail | `CLAUDE.md` "What delivers product value today"; `tests/conftest.py` `QUARANTINE` |
| MED | Live-credential suites (`tests/test_commerce_stripe_live.py`, `tests/test_commerce_model_live.py`) are skipped without keys, so Stripe test mode and the real model have no CI evidence | PR #71 parked |
| MED | Policy service defines two handlers for the same routes; the shadowed copies are permissive (S2-SEC-005) | `brandme-core/policy/main.py` |
| LOW | `brandme-cube` tests are one placeholder and one mocked unit test | `brandme-cube/tests/test_api.py` |

## CLAUDE.md drift at `02a837c`
1. Frontend row says the live journeys include "wardrobe intake"; the test POSTs to the API and never drives `/add` (`brandme-frontend/lib/testing/verify-live-domains.mjs:70`).
2. Console row says the gateway does not mount `/ops/*`; it does (`brandme-gateway/src/routes/v1/social.ts:179`), and the missing mount is now in the domain service.
3. The "What runs end-to-end today" diagram labels the gateway "broken — see below" (`CLAUDE.md:76`), while "Known broken imports" says none and the service table calls it REAL.

## Next 3
1. Fix the three drifted rows in `CLAUDE.md` in their own PR, with file:line.
2. Delete the shadowed policy handlers.
3. Run the two live suites once against Stripe test mode and the model with owner-supplied keys; record the run.

## Verify
`pnpm check` · `python -m pytest tests -q --timeout=300 -ra` · counts recorded here with the date.
