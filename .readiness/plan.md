# Ultra plan: full end-to-end, with an extractable MVP

Written 2026-12-10 against `main` `02a837c`. Owner decisions behind it: `decisions.md` R-005 to R-010.
Scorecard: `status.md`. This file is the sequence; node files hold the evidence and the task detail.

## How the MVP stays extractable (the one structural rule)

Every feature area is a **capability** with one state: `unconfigured`, `sandbox`, `verified`, `degraded`,
`suspended` or `unsupported`. The vocabulary already exists for providers
(`docs/design/brandme/05-commerce-agents-connectors.md:11`) and `/me` already reports one capability from
configuration (`brandme-gateway/src/routes/v1/me.ts:32-56`). Stage 1 extends that to all areas and adds
**profiles**: a named set of capabilities in one config file. `full` is everything; `mvp` is a subset.
The same switch is the runtime kill switch (`nodes/risk.md` #2) and the source of honest "not connected"
states in the UI (`nodes/design.md`). Nothing is deleted or forked to make the MVP; it is a profile.

| Capability | Stage | In `mvp` profile |
|---|---|---|
| identity (sign-in, sessions, erasure, export) | 2 | yes |
| persona (onboarding, style card, Today) | 3 | yes |
| wardrobe, outfits (member-backed closet) | 3 | yes |
| decisions, circle, inbox, notifications | 3 | yes |
| rewards points (earn, ledger, disputes) | 3 | yes |
| rewards credit (points → credit on an order) | 6 | no |
| catalog, commerce, orders, assistant | 6 | no |
| rights, passport, transfer (Midnight) | 7 | no |
| spatial closet, AR, try-on | 8 | no |
| flow, houses, rooms, editorial | 8 | no |

## Stages

Each stage has an exit gate stated as evidence. A stage starts only when the one before it has exited,
except Stage 5, which runs beside 1–4 because it waits on people, not code.

| # | Stage | Nodes | Exit gate | Sessions |
|---|---|---|---|---|
| 0 | Unblock and guard | 11, 5 | CI green on `main`; rulesets applied; root `pnpm lint` passes; `CLAUDE.md` drift fixed | 3 |
| 1 | Capability spine | 4, 7, 2 | `/me` reports every capability from one profile file; `mvp` and `full` both boot; flipping a capability to `suspended` stops its side effect without a redeploy | 3 |
| 2 | Identity and account lifecycle | 3, 6 | Browser journey signs in through the identity provider; erasure journey empties every inventoried table and the media bucket; purge jobs run in the composition | 5 |
| 3 | Core loop connected | 1, 3, 4, 2 | A member adds an item in `/add` and sees it on `/today`; a friend decision settles a reward; activation and D7 events recorded; one operator dispute resolved end to end; email notification sent in sandbox | 6 |
| 4 | Operable | 9, 10, 11 | Restore drill recorded with measured time; sandbox deploy of the `mvp` profile with database-touching probes, four alerts firing in a test, automatic rollback shown | 5 |
| 5 | Legal and money foundation | 8, 13, 14, 12 | Terms and privacy notice linked in the app; counsel's written answers on the three COUNSEL items; unit-economics assumptions and event-to-account mapping committed | 2 + people |
| — | **MVP launch gate** | all | Stages 0–5 exited; `status.md` shows no BLOCKED node for `mvp` capabilities | 1 |
| 6 | Commerce and credit | 4, 13, 14, 3 | Stripe test-mode run recorded; order with a Brand.Me-funded credit clears to the merchant and reverses on refund, with journal entries matching the ledger; durable model cost ledger | 7 |
| 7 | Rights and chain | 4, 3, 1 | Rights command process deployed in sandbox; transfer journey in the browser; one Preprod write observed to finality | 5 |
| 8 | Spatial, try-on, social rooms | 1, 6, 8 | Member-backed spatial closet; try-on with a contracted provider, consent and 24 h purge verified; moderation path live before any free-text room ships | 6 |
| 9 | Full launch | 12, 7, 10 | Production environment; DR drill; external security test; `status.md` all VERIFIED or accepted in writing | 3 |

"Sessions" is the token budget unit: one session loads this file's stage row, one node file and the target
code, makes one PR, and ends. About 46 sessions to the full launch, 25 to the MVP gate.

## Stage detail: steps, needs, resources

**Stage 0 — Unblock and guard**
1. Dependency PR: `next` 15.5.29, `ws` 8.23.x, `@effect/platform` override or SDK bump; update `docs/build/compatibility-lock.md`.
2. Chain ESLint config; `pnpm lint` into the foundation gate; fix or delete the cube test; `CLAUDE.md` drift rows.
3. `CODEOWNERS`, Dependabot, actions pinned by SHA, audit severity floor.
- Needs from you: apply the rulesets in `docs/build/security/branch-protection.md` (repo admin; this session's token cannot).

**Stage 1 — Capability spine**
1. ADR and profile file (`mvp`, `full`); gateway `/me` summary generated from it.
2. Domain-side check at each side effect (purchase execute, model call, chain write, credit apply); reloadable without redeploy.
3. Frontend reads capabilities: unmounted areas show one "not available" state; delete `/scan` and `/governance` demo pages.
- Needs: none. Resources: none.

**Stage 2 — Identity and account lifecycle**
1. Browser OIDC sign-in and reauthentication (audit WP-08).
2. Refuse `development` on the gateway without an emulator.
3. Erasure: compose the deletion registry into a strict-mode process; route `/me/deletion`.
4. Deploy `persona.jobs` and `persona.ingress` in compose and chart.
5. Guest closet migration at sign-up; "clear guest data" clears IndexedDB.
- Needs from you: choice of identity provider and a tenant (Google Identity Platform fits the existing GCP project; Auth0 or Clerk are alternatives), redirect domains, a domain name.
- Resources: IdP client id and secret via the credential manifest.

**Stage 3 — Core loop connected**
1. Member-backed wardrobe repository behind the closet UI (F-ARCH-006).
2. Real candidate and wardrobe sources for recommendations (F-ARCH-003).
3. Mount rewards and social ops routers; console dispute and moderation screens connected; support contact on `/me`.
4. Transactional email provider for notifications.
5. Activation and D7 events in the domain catalog; a sink for them.
6. Brain fails closed; legacy brain/policy tables migrated or the services leave the default profile.
- Needs from you: activation definition sign-off (proposal in `nodes/product.md`); email provider account (Postmark, SendGrid or SES) and sending domain; whether member free text (decision notes, comments) ships at MVP — see open question below.

**Stage 4 — Operable**
1. Backup schedule and restore drill runbook; backup before every migration; `repair` verifies DDL.
2. Readiness probes that touch Spanner; metrics endpoint per process; four alerts.
3. Chart covers every `mvp` process; workload identity for image publishing; `--atomic`.
4. Sandbox deploy recorded in the verification packet.
5. Durable rate limiter and replay cache (Redis or Spanner) for more than one replica.
- Needs from you: run the owner steps of `docs/build/deploy/gke-verification-packet.md` (project owner shell), set `BM_DEPLOY_ENABLED`, confirm the project id (below).
- Resources: GCP project with billing, Spanner instance, GKE cluster, Artifact Registry, Secret Manager, a DNS zone.

**Stage 5 — Legal and money foundation (parallel)**
1. Counsel: terms, privacy notice, the clearinghouse structure (below), stored-value treatment of points, try-on photo consent, subprocessor agreements.
2. Accountant: points liability and breakage policy, credit-on-order entries, chart-of-accounts mapping.
3. You (ChatGPT-side drafting, then commit): ICP and positioning brief, pricing hypotheses, unit-economics model, cold-start plan.
4. Me: `SECURITY.md`, licence inventory, subprocessor list, remove the dead region engine or scope it to US.
- Needs from you: a US fintech/consumer counsel and an accountant; Brand Me LLC formation documents and EIN for the processor account.

**Stage 6 — Commerce and credit**
1. Mount catalog, commerce and providers behind capabilities; service entrypoint and reconcile worker.
2. Stripe Connect test-mode run (reopen PR #71): Brand Me LLC as platform, merchants as connected accounts.
3. Clearing ledger: Brand.Me funding account, credit applied as a platform-funded amount on the order, transfer to the merchant, reversal on refund; `apply_credit` wired.
4. Durable model cost ledger; assistant mounted behind its capability.
5. Order, refund and `outcome_unknown` states in the UI; console commerce operations connected.
6. Affiliate path (Impact/Nordstrom) only after programme approval.
7. Monthly export tying `RewardEntries` and `Orders` to the account mapping.
- Needs from you: Stripe account for Brand Me LLC with Connect enabled; at least one certified merchant willing to onboard in test mode; Anthropic API key; launch points rate and caps from the Stage 5 model.

**Stage 7 — Rights and chain**
1. Rights command process in compose and chart; wallet-side operation journal (packet Q16).
2. Passport and transfer UI; proxy allow-list for `rights`.
3. Preprod finality run.
4. Spike, written only: non-custodial on-chain escrow as an alternative clearing rail (R-006).
5. Cardano anchoring: build or record as out of scope.
- Needs from you: Blockfrost token, funded Preprod seeds.

**Stage 8 — Spatial, try-on, rooms**
1. Spatial closet on the member repository; remove the production gate.
2. Try-on provider contract and adapter; consent and purge evidence.
3. Rooms, Flow, houses reachable from the app, with reports, blocks and moderation live first.
4. Type and spacing tokens; axe and baselines for every route.
- Needs from you: try-on provider choice and contract; asset rights for the garment library; moderation policy and, if free text or photos between members ship, age enforcement.

**Stage 9 — Full launch**
Production environment, DR drill, external security test, first cohort, go/no-go from `status.md`.

## Funding model (R-006), as it will be built

Brand.Me issues the credit and funds it. On an order, the member pays the merchant's price less the credit
through the processor; Brand.Me pays the credit amount to the merchant from its own platform balance in the
same clearing run. Brand.Me never holds a member's money. The processor (Stripe Connect) moves the funds, so
Brand Me LLC acts as a marketplace platform and funder of a promotion, not as a bank.

Why this shape: "clearinghouse" done by holding and forwarding customer funds yourself is money transmission
in the US (federal registration plus state licences). Running it through a licensed processor is the standard
way to get the same result without that. Counsel confirms before Stage 6; this is COUNSEL item 1.

This reverses one line in the code: the payments module says Brand.Me is never merchant of record
(`brandme_core/domains/providers/payments/__init__.py:4-5`). Under Connect the merchant can still be the
seller of record while Brand.Me is the platform. Stage 6 step 2 settles which charge type that means.

The crypto path (Brand.Me or a contract holding funds as a neutral third party) is deferred to the Stage 7
spike. Custodial escrow carries more licensing than the card path, not less; only a non-custodial contract
is worth evaluating.

## Open questions that change the plan

1. **Member-written content.** You said content comes only from certified parties and is not user-generated
   yet. The shipped domains already store member free text and photos: decision notes and comments, room
   posts, wardrobe notes, try-on photos (`nodes/privacy.md` inventory). Default in this plan: catalogue and
   passport content is certified-party only; structured decision responses ship at MVP; free-text comments,
   room posts and member photos stay `unsupported` until Stage 8's moderation step.
2. **GCP project.** CI has pushed images to `lux-realestate-app` successfully, so that project exists and
   works. This session has no Google credentials, so whether a Brand Me project also exists is unverified.
   Run `gcloud projects list` once and tell me the id; until then the plan uses `lux-realestate-app`.
3. **US only.** The EU policy file and its GDPR flags are out of scope for launch; California's CCPA and
   state biometric laws are in scope. Stage 5 step 4 removes or relabels the EU file.
