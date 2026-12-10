# 9 Data — BLOCKED

Revision `02a837c`, verified 2026-12-09.

## Holds up
- Migrations V001–V017 are contiguous, GoogleSQL, applied by a checksum-ledger runner with a reservation registry (`brandme-data/spanner/migrations/README.md`, `tests/foundation/test_migrations.py`).
- Five sampled hot queries are primary-key-prefix or indexed: wardrobe list (`wardrobe/service.py:191`), notifications, decision feed (`social/decisions.py:665`), reward entries, rooms (`social/rooms.py:289`).
- Uniqueness for money, rewards, chain and webhook replays is in the schema (`solution.md`).

## Falsified
| Sev | Finding | Evidence |
|---|---|---|
| BLOCKER | No scripted or scheduled backup, PITR or restore for Spanner, Firestore or the media bucket; no restore drill. The only mention is a manual `gcloud spanner backups create` | `docs/build/deploy/gke-verification-packet.md:710` |
| HIGH | No down path: the runner has `up`, `status`, `verify`, `repair` | `runner.py:279-311` |
| HIGH | A half-applied migration leaves `applying`; services refuse the schema; `repair` marks it applied without checking any DDL. No lock against concurrent runners beyond the ledger insert | `runner.py:206-251,303-309` |
| HIGH | Legacy brain/policy query six tables no migration creates; `schema.sql` is not applied | `brandme-core/brain/main.py:71-74`, `solution.md` |
| MED | `tests/test_consent_graph.py`, `test_provenance.py`, `test_wardrobe.py` do not pass (no fixture applies the legacy schema) | `CLAUDE.md` "What delivers product value today" |
| LOW | `tag_serial_hash` and `receipt_line_ref` lookups scan within one member's rows | `wardrobe/service.py:287,532` |

## Next 3
1. Backup schedule plus a restore drill against a disposable instance, recorded as a runbook in `docs/build/runbooks/` with the measured restore time.
2. Take a backup before every migration in the deploy job; make `repair` compare `INFORMATION_SCHEMA` to the migration before marking applied.
3. Decide the legacy tables: migrate them (V018+) or remove brain/policy from the default profile.

## Verify
Runbook with a dated drill and row counts before/after · a runner test where a failing statement is repaired only after the DDL check passes.
