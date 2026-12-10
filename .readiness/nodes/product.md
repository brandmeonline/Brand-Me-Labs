# 2 Product — GAP

Revision `02a837c`, verified 2026-12-09.

## Reality
- Value proposition is stated: "Be More U" (`docs/design/brandme/01-product-experience.md:5-14`).
- The contract is one undivided plan, W00–W11, 150 MUST requirements; the kickoff forbids reducing scope (`docs/design/brandme/CLAUDE_BUILD_PROMPT.md`, `06-delivery-verification.md:15-111`).
- 5 of 150 acceptance IDs have a recorded result; 3 pass (`docs/build/evidence/results.json`).

## Gaps
| Sev | Gap | Evidence |
|---|---|---|
| BLOCKER | No MVP cut, no non-goals list, no prioritised backlog | `docs/build/orchestration/next-plans-20261025.md` is per-lane sequencing only |
| HIGH | No activation event; the north-star is a "candidate", unvalidated, no target; no retention target | `01-product-experience.md:315-321` |
| HIGH | No product analytics anywhere; event catalogs are domain events | grep posthog/segment/amplitude/gtag: none; `brandme_core/events/catalogs.py:29-33` |
| HIGH | Effort is inverted against the first-session loop | below |

Rough lines of code by reachability (2026-12-09):
- First-session loop (persona): backend 5,072, frontend 357. Shipped, development identity only.
- Unmounted: providers 5,872, commerce 5,255, orchestrator 2,407.
- No UI: `brandme-chain` 4,596 TS + 1,170 Compact.
- Device-only and gated off in production: spatial 5,733, closet 2,012.

Feature state: `docs/audits/2026-11-01/codex-01/REQUIREMENTS_TRACEABILITY.md`; delta at HEAD is in `service-design.md`.

## Next 3
1. Owner writes the cut: one loop (onboard → style card → one friend decision → return next day), with everything else listed as a non-goal for v0. Record through `docs/build/deviations.md`.
2. Define activation (candidate: saved profile + first decision asked or answered in session one) and D7 return; add the two events to the domain catalog before any UI analytics vendor.
3. Freeze new work in unmounted lanes until node 3's sign-in exists.

## Verify
A deviations entry naming the cut · two event types in `brandme_core/events/catalogs.py` with tests · `results.json` rows for the cut's acceptance IDs.
