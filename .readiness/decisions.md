# Readiness decisions (append-only)

Format: date · node · decision · rejected alternative · reversal trigger. Never edit a past entry; supersede it.

| ID | Date | Node | Decision | Rejected | Reverse when |
|---|---|---|---|---|---|
| R-001 | 2026-12-09 | all | Audit `main` (`02a837c`), not the session base `44aacea` (444 commits behind). Owner chose this. | Audit the stale base; audit both and diff | Never; stale-base findings were discarded |
| R-002 | 2026-12-09 | all | `.readiness/` is a scorecard over the existing record. Code truth stays in `CLAUDE.md`, program state in `docs/build/implementation-status.md`, engineering findings in `docs/audits/2026-11-01/`. Node files point there instead of copying. | A second status system that restates them | The two drift: then delete the duplicate here |
| R-003 | 2026-12-09 | all | `CLAUDE.md` is not cut to 80 lines in this change. `CONTRIBUTING.md` makes it the per-service map with file:line rows; it only gains a pointer to this folder. | Rewrite it lean now | Owner approves moving the service table to `docs/build/` in its own PR |
| R-004 | 2026-12-09 | all | Status words: BLOCKED (cannot launch until fixed), GAP (artifact does not exist), AT-RISK (exists, falsified in part), VERIFIED (evidence named). No percentages (`CONTRIBUTING.md` Documentation). | Percent-ready scores | — |

| R-005 | 2026-12-10 | product | Build the full end-to-end product; the MVP is a capability profile extracted from it, not a scope cut. Owner decision. | A reduced-scope MVP build; a fork | The profile mechanism cannot isolate a capability cleanly |
| R-006 | 2026-12-10 | finance, accounting | Rewards credit is funded by Brand.Me and applied to the merchant's order, with Brand.Me clearing it. Built as a platform-funded amount moved by a licensed processor; Brand.Me does not hold member funds. Owner direction; structure is this plan's reading of it, pending counsel. | Merchant-funded credit; Brand.Me holding and forwarding funds itself; crypto escrow now | Counsel rejects the structure, or the Stage 7 non-custodial escrow spike shows a better rail |
| R-007 | 2026-12-10 | compliance | Legal entity Brand Me LLC; United States only at launch. | Multi-region launch | A second region is opened |
| R-008 | 2026-12-10 | compliance, risk | Catalogue and passport content comes only from certified parties. No open user-generated content at launch; adult-only and harmful-content enforcement arrive with it. Owner decision. | Open UGC at launch | UGC capability is scheduled (Stage 8) |
| R-009 | 2026-12-10 | full-stack-infra | Use the existing GCP project. `lux-realestate-app` is the one CI evidence shows working; a Brand Me project is unverified from this session. | Create a new project now | Owner reports a Brand Me project id |
| R-010 | 2026-12-10 | continuous-build | The agent may open and close pull requests as the plan needs. Merging stays with the owner. | Ask per PR | Owner withdraws it |

## Open decisions (owner's to make; each blocks the node named)

The four questions of 2026-12-09 were answered on 2026-12-10 (R-005 to R-009). Current open questions are at
the end of `plan.md`.

| Node | Question | Why it blocks |
|---|---|---|
| compliance | Does member-written content (decision notes, comments, room posts, photos) ship at MVP? | The domains already store it; R-008 says no open UGC |
| full-stack-infra | Is there a Brand Me GCP project, and what is its id? | R-009 defaults to `lux-realestate-app` |
| finance | Launch points rate and caps | `rewards/credits.py:60` is a dev default |
| service-design | Identity provider and email provider | Stages 2 and 3 |
