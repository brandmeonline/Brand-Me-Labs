# 4 Solution — AT-RISK

Revision `02a837c`, verified 2026-12-09. Prior work: `docs/audits/2026-11-01/codex-01/PRODUCT_ARCHITECTURE.md`, findings F-ARCH-*.

## Holds up
- Idempotency is enforced by the database, not memory: `CommerceIdempotencyKeys`, `PurchaseOperationsByProviderKey`, `OrdersByProviderRef`, `Ap2UsedMandates`, `RewardEntriesByCause`, `ChainOperationsByIdempotencyKey`, `ProviderWebhookReceipts`, `InboxReceipts` (PKs and unique indexes in `brandme-data/spanner/migrations/`).
- Money-moving calls carry a key derived from a persisted operation key; unknown outcomes resolve by read (`brandme_core/domains/providers/payments/__init__.py:16-21`).
- Modes are explicit; a missing `BRANDME_MODE` refuses boot (`brandme_core/config.py:127-141`).

## Falsified (status against the 2026-11-01 audits)
| ID | Status | Finding | Evidence at HEAD |
|---|---|---|---|
| F-ARCH-001 | OPEN | Commerce, assistant, providers have no non-test caller | `brandme-gateway/src/routes/v1/index.ts:135-152`; `commerce/http_api.py:638` |
| F-ARCH-002 | OPEN | `persona.jobs` and `persona.ingress` are in neither compose nor Helm: deadlines, reward settlement and the 24 h media purge never run when deployed | `brandme-infra/helm/brandme/templates/core-workloads.yaml:60` |
| F-ARCH-003 | OPEN | Recommendations run with empty candidate and wardrobe sources | `persona/app.py:80`, `persona/service.py:133-140` |
| F-ARCH-007 | OPEN | Region rules engine never invoked | `brandme-core/policy/main.py:31,102` |
| F-BR-002 | CHANGED | `/transfers` mounted; `rights_commands` deployed nowhere | `routes/v1/index.ts:139` |
| F-BR-004 | OPEN | `apply_credit` has no caller | `rewards/credits.py:179` |
| S2-SEC-003 | OPEN | Brain returns success with `stub_` hashes when the orchestrator fails | `brandme-core/brain/main.py:156-165` |
| new | HIGH | Brain and policy (default compose profile) query `Assets`, `Users`, `ConsentPolicies`, `ProvenanceChain`, `FriendsWith`, `Owns`; V001–V017 create none | `brain/main.py:71-74`, `docker-compose.yml:98-107` |
| new | MED | Browser proxy allow-list omits `flow`, `houses`, `rooms`, `media`, `try-on`, `rights`, `ops`, so mounted routes are unreachable from the app | `brandme-frontend/lib/server/gateway-proxy.ts:3-6` |
| F-SEC-006 | OPEN | Rate limits and assertion replay cache are per process; gateway runs 2 replicas | `rateLimiter.ts:56`, `values.yaml:102` |

## Next 3
1. Deploy `persona.jobs` and `persona.ingress` (compose and chart). Without them the shipped loop's timed effects never fire.
2. Make brain fail closed: return an error status, never fabricated hashes. Then decide whether brain/policy leave the default profile, since their tables do not exist.
3. ADR: mount commerce behind a mode flag or archive it (ties to `product.md` cut).

## Verify
`pnpm smoke` with the two processes in the composition · a brain test for the failure path · `docker compose config --services` lists them.
