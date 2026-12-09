# 5 Engineering — AT-RISK

Revision `02a837c`, verified 2026-12-09. Prior work: `docs/audits/2026-11-01/` (both packs and `claude-opus-02/RECONCILIATION.md`).

## Gate run, 2026-12-09 (local, code identical to `02a837c`)
Toolchain as pinned (Node 24.21.0, pnpm 10.34.6, Python 3.11) except the Spanner emulator: 1.5.53, not the pinned 1.5.45 (no Docker daemon; gcloud component used). Run without `BRANDME_REQUIRE_EMULATORS=1`, which CI sets; all emulators were up.

| Gate | Result |
|---|---|
| `pnpm install --frozen-lockfile` | exit 0 |
| `pnpm check` | 12/12 steps, 17m34s |
| pytest `tests/` | 2233 passed, 20 skipped, 17 xfailed, 0 failed |
| gateway vitest | 189/189 |
| packages | design-system 20, contracts 5, provider-contracts 17, firestore-rules 6/6 |
| `pnpm smoke` | passed |
| chain tests / `test:spanner` | 90/90 / 28/28 |
| frontend `test:ui` / `test:gateway`, `next build` | 33/33 / 13/13, pass |
| console type-check, `next build` | pass |
| `scripts/regression/run_all.sh` | 11/11 |
| **`pnpm lint` (root) and chain lint** | **exit 2**: ESLint finds no config for `brandme-chain` |
| **`pytest brandme-cube/tests`** | **1 failed, 1 passed** |

Not run: Playwright browser, visual and live-domain suites; `spatial-validation`; `test:midnight:*`; Helm validation; image builds (no Docker daemon).

What a green run does not verify:
- 17 strict-xfail tests (`tests/conftest.py` `QUARANTINE`, owner `unowned-legacy`): the legacy consent graph (6), provenance chain (6) and Firestore wardrobe cube (5). `CLAUDE.md` lists the first two as what delivers product value today.
- 20 skips, all credential or binary gated: AP2 SDK oracle 6, stripe-mock wire shape 6, live Stripe 5, live model 3.

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| HIGH | Green does not mean reachable: the largest tested domains (commerce, providers, orchestrator) have no production caller, so their tests verify code no member can run | `solution.md` F-ARCH-001 |
| MED | `pnpm lint` fails at the root because `brandme-chain` has no ESLint config; no CI job runs it, so nobody noticed | `pnpm --filter @brandme/chain lint`, exit 2 |
| MED | Live-credential suites (`tests/test_commerce_stripe_live.py`, `tests/test_commerce_model_live.py`) are skipped without keys, so Stripe test mode and the real model have no CI evidence | PR #71 parked |
| MED | Policy service defines two handlers for the same routes; the shadowed copies are permissive (S2-SEC-005) | `brandme-core/policy/main.py` |
| MED | `brandme-cube`: the one real test fails (`db_pool=` passed where `CubeService.__init__` takes `spanner_pool`); the only passing test is `assert True`. CI runs `compileall` on cube, not pytest | `brandme-cube/tests/test_service.py`, `brandme-cube/src/service.py:63` |
| LOW | `packages/firestore-rules` reports 0 tests and exits 0 when Firestore is down; only `BRANDME_REQUIRE_EMULATORS=1` catches it | gate run |

## CLAUDE.md drift at `02a837c`
1. Frontend row says the live journeys include "wardrobe intake"; the test POSTs to the API and never drives `/add` (`brandme-frontend/lib/testing/verify-live-domains.mjs:70`).
2. Console row says the gateway does not mount `/ops/*`; it does (`brandme-gateway/src/routes/v1/social.ts:179`), and the missing mount is now in the domain service.
3. The "What runs end-to-end today" diagram labels the gateway "broken — see below" (`CLAUDE.md:76`), while "Known broken imports" says none and the service table calls it REAL.

## Next 3
1. Fix the three drifted rows in `CLAUDE.md` in their own PR, with file:line.
2. Add the chain ESLint config and put `pnpm lint` in the foundation gate; fix or delete the cube test; delete the shadowed policy handlers.
3. Run the two live suites once against Stripe test mode and the model with owner-supplied keys; record the run.

## Verify
`pnpm check` · `python -m pytest tests -q --timeout=300 -ra` · counts recorded here with the date.
