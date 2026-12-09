# 8 Compliance — GAP

Revision `02a837c`, verified 2026-12-09. This file lists what the repo shows. It is not legal advice; items marked COUNSEL need a lawyer's answer.

## Exists
- Affiliate disclosure string beside commercial links (`brandme_core/domains/providers/nordstrom.py:39`).
- Rewards are non-cashable, non-transferable by schema (`V005 ck_re_kind`; `rewards/credits.py:8-17`).
- Surveys exclude sensitive categories by declared purpose (`rewards/surveys.py:4-8`).
- Hash-chained audit log (legacy compliance service) and per-domain audit events (`tests/test_commerce_audit_coverage.py`).
- `package.json` declares `"license": "PROPRIETARY"`.

## Gaps
| Sev | Gap | Evidence |
|---|---|---|
| BLOCKER | No terms of service, privacy notice, cookie notice or consent text anywhere in the tree | grep, 2026-12-09 |
| BLOCKER | Erasure and retention are not operable (`privacy.md`) while region YAML asserts `right_to_erasure: true`, `data_retention_days: 730`, `data_localization` | `brandme-core/policies/region/eu-west1.yaml:35-54` |
| HIGH | The region rules engine is never called by the policy endpoint, and reads `gdpr_applies`, `ccpa_applies`, `embargo`, `requires_human_review`, none of which any YAML defines. The compliance block is decorative | `brandme-core/policy/region_rules.py:95-115`, `policy/main.py:31,102` |
| HIGH | No DPIA, record of processing, subprocessor list or DPA references (model provider, Stripe, GCP) | grep: zero hits |
| HIGH | Try-on processes photos of a person's body. Consent is recorded, purge is undeployed. Biometric-privacy exposure (BIPA-style statutes) COUNSEL | `V003 TryOnConsents`, `privacy.md` |
| HIGH | Points with a fixed cash rate and one-year expiry: stored-value, unclaimed-property and promotions rules COUNSEL | `rewards/credits.py:60-62` |
| MED | "Adults only" is a spec constraint (`docs/design/brandme/01-product-experience.md:30`); enforcement at sign-up UNVERIFIED (no sign-up exists) | — |
| MED | Third-party asset and catalogue rights: eight demo garment models ship in `brandme-frontend/public/demo/garments/` with a `public/demo/rights.json`; whether it covers every asset as the spec requires (`06-delivery-verification.md:57`) is UNVERIFIED | — |
| MED | No `LICENSE`, `SECURITY.md`, `CODEOWNERS`, Dependabot config; no third-party licence inventory | `ls`, 2026-12-09 |
| LOW | EU Digital Product Passport is cited as context only (`07-repository-audit-sources.md:174`); no conformance claim is made, so none is owed yet | — |

## Next 3
1. Owner names the legal entity and launch regions; counsel answers the three COUNSEL items before rewards or try-on reach real members.
2. Delete the region YAML compliance block and the dead engine, or wire it; do not ship text that claims rights the system cannot perform.
3. Add `SECURITY.md`, `CODEOWNERS`, a subprocessor list and a licence inventory (`pnpm licenses list`, `pip-licenses`) as evidence artifacts under `docs/build/security/`.

## Verify
Documents exist and are linked from the app footer · `grep -rn gdpr_applies` has a caller or no hits · licence inventory committed with a date.
