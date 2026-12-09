# 1 Design — AT-RISK

Revision `02a837c`, verified 2026-12-09. Prior work: `docs/audits/2026-11-01/codex-01/USER_FLOWS.md`.

## Reality
- Route-level `loading/error/not-found` exist once, at `brandme-frontend/app/`; in-page states come from `components/ui/resource-state.tsx:6-15`. Gateway-backed routes (`/today`, `/me*`, `/circle*`, `/inbox`, `/rewards`, `/me/data`) have loading, empty, error and disabled states.
- Colour, radius, motion and z-index tokens are generated from `docs/design/brandme/contracts/design-tokens.json` with a drift check (`brandme-frontend/lib/design-tokens.ts:2-17`). Type and spacing tokens are not emitted.
- axe (WCAG 2.1 AA) runs in CI (`.github/workflows/consumer-ui.yml:52-53,104`).

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| HIGH | `/scan` and `/governance` render hardcoded passports and escalations with no mode gate | `brandme-frontend/lib/demoData.ts:47-118`, `app/scan/page.tsx:1` |
| HIGH | Closet, style, add use device IndexedDB only; items added never reach `/today`, which reads `/wardrobe/items` | `features/closet/repository.ts:267`, `features/.../today.tsx:10` |
| HIGH | In sandbox/production those routes are replaced by a "not ready" notice | `features/closet/SpatialModeGate.tsx:13-25` |
| BLOCKER | `/discover` can only error against the real gateway: catalog router unmounted | `brandme-gateway/src/routes/v1/index.ts:135-152` |
| MED | Failed persona preview silently cleared; failed friends load also shows the empty state | `looking-glass.tsx:52`, `circle.tsx:37,44` |
| MED | Every 401 links to a page that says sign-in is not configured | `resource-state.tsx:13`, `connections.tsx:26` |
| MED | 268 px literals and 54 font sizes hardcoded in `app/globals.css`; 54 raw hex in TSX | grep, 2026-12-09 |
| HIGH | axe does not cover `/start` steps, `/add`, `/style`, `/try`, `/scan`, `/governance` | `consumer-ui.yml`; `spatial-validation.yml` a11y UNVERIFIED |
| MED | No visual baselines for closet, style, add, try, start, circle, social | `brandme-frontend/lib/testing/baselines/` |

## Next 3
1. Delete or mode-gate `/scan` and `/governance` (they predate the contract and misstate provenance).
2. Add the uncovered routes to the axe run; emit type and spacing tokens from the contract.
3. Give `/discover`, `/orders`, `/assistant` one honest "not connected" state until node 4 mounts them.

## Verify
`pnpm check` (token drift) · `consumer-ui.yml` `shell` and `live-domains` jobs · `grep -rn demoData brandme-frontend/app` returns nothing.
