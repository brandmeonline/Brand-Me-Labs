# 6 Privacy — BLOCKED

Revision `02a837c`, verified 2026-12-09.

## Data inventory (from migration DDL, `brandme-data/spanner/migrations/`)
| Class | Columns |
|---|---|
| Identity | `Members.handle`, `Members.display_name`, `MemberIdentities.subject` (V001) |
| Member free text | `WardrobeItems.user_notes/care_notes/size_label/receipt_line_ref` (V003), `OutfitVersions.notes`, `DecisionResponses.note`, `DecisionComments.body`, `RoomPosts.body`, `MemberReports.note`, `RewardDisputes.message`, `SurveyResponses.answers`, `PersonaCards.card` |
| Photos and media | `MediaObjects.storage_ref/content_hash`, `TryOnConsents` (V003) |
| Payment references | `Orders.provider_order_ref/payment_status` (V007); no card data by design |
| Replay stores holding bodies | `IdempotencyRecords.principal_ref/response_body` (V001) |
| Not stored | Email, postal address, body measurements, card numbers, device or camera data |

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| BLOCKER | Account erasure is not available. `POST /me/deletion` relays to the read API, which answers 503 to every privacy mutation; `request_deletion`/`run_deletion` have no non-test caller; the all-domain registry is demo/development only | `brandme-gateway/src/routes/v1/privacy.ts:104-113`, `brandme_core/read_api/app.py:122-125`, `domains/privacy/privacy.py:250,286`, `privacy/composition.py:42-46` |
| HIGH | The 24 h media purge lives in `persona/jobs.py:48`, which is deployed nowhere. Try-on photos would be kept indefinitely | `solution.md` F-ARCH-002 |
| MED | Retention is enforced on `Sessions` only (V001:74) and the outbox (hourly CronJob). No policy for free text, media or `IdempotencyRecords.response_body` | `core-workloads.yaml:87-97` |
| MED | "Clear guest data" leaves IndexedDB items and preview media on the device | `persona/onboarding.tsx:37` |
| LOW | 17 `logging.getLogger` uses bypass the central redactor (`brandme_core/logging.py:195,237-258`); gateway logs the NATS URL and event payloads | `brandme-gateway/src/services/nats.ts:19,83` |
| LOW | No per-member consent gate specific to model calls. The planner is demo/development only and prompts take no member ids (`orchestrator/transcript.py:9-14`), so this bites only when the assistant is mounted | `orchestrator/model_planner.py:283-297` |

## Holds up
Per-domain deletion handlers and export exist with tests (`tests/test_privacy*.py`, `tests/test_my_data_composition.py`); restore barrier against resurrecting deleted subjects (`privacy/privacy.py:443-492`); try-on consent is a table, not a flag.

## Next 3
1. Compose the deletion registry into a strict-mode process and route `/me/deletion` to it (F-ARCH-004).
2. Deploy `persona.jobs` so the media purge runs; add row-deletion policies for idempotency bodies.
3. Route the 17 loggers through the redactor; stop logging the NATS URL.

## Verify
Emulator journey: create member with wardrobe item, photo and reward entry → delete → every table in the inventory and the media bucket return nothing for the subject → restore attempt refused.
