# 3 Service Design — BLOCKED

Revision `02a837c`, verified 2026-12-09.

## Out-of-happy-path reality
| Journey | What the code does | What the member sees | Evidence |
|---|---|---|---|
| Sign-up / sign-in | Only `/session/dev`; 404 in strict modes | "Account sign-in is not configured… continue as a guest" | `brandme-gateway/src/routes/v1/index.ts:89-98`, `connections.tsx:26`, deviation D-005 |
| Guest → member | One Spanner transaction, idempotent, retry kept. Only persona axes and room theme migrate; guest closet and outfits never do | Closet silently stays on the device | `brandme_core/domains/persona/onboarding.py:131-190`, `guest-draft.ts:14` |
| Sign-out with "clear guest data" | Removes two localStorage keys; IndexedDB items and preview media remain | Data they asked to clear is still there | `persona/onboarding.tsx:37` (F-UX-002) |
| Purchase failure, `outcome_unknown`, refund, webhook replay | Implemented and tested in the domain; no router, entrypoint or reconcile worker | Static "Orders are not connected" | `brandme_core/domains/commerce/service.py:1003-1165` |
| Reward reversal | Function and gateway route exist; domain ops router unmounted; no notification | Console action fails; member would see only a ledger line | `rewards/service.py:252-270` |
| Ownership transfer | Final only after on-chain proof; unproven intents read "Expired"; command service undeployed | Gateway 503; no UI | `rights/commands.py:198-199,284-286`, `brandme-gateway/src/services/rights.ts:45` |
| Account deletion | 503 | UI says unavailable | `privacy.md` |
| Legacy scan with orchestrator down | Brain returns `status: ok` with fabricated `stub_` hashes | A success | `brandme-core/brain/main.py:156-165` |

## Gaps
- Notifications are in-app rows only; no email or push provider (`brandme_core/domains/social/notifications.py:88-96`).
- No member-facing support, dispute or contact path. No operator tool works end to end: console providers/commerce call unmounted routes, moderation and disputes reach a gateway route whose domain router is unmounted, `/dashboard` shows hardcoded stats (`brandme-console/app/dashboard/page.tsx:13-19`).
- No billing path is mounted; Stripe is a test-mode adapter limited to demo/development (`commerce/composition.py:14-15`).

## Next 3
1. Browser OIDC sign-in and reauthentication (audit WP-08). Until it lands nothing else here is testable by a real member.
2. Mount the rewards and social ops routers in the domain app so disputes and moderation have one working operator path; add a support contact to `/me`.
3. Migrate guest closet items at sign-up, and make "clear guest data" clear IndexedDB.

## Verify
A `live-domains` journey that signs in through the IdP, not `/session/dev` · console dispute resolved end to end against the emulator · brain test asserting a non-success status when the orchestrator call fails.
