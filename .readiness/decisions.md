# Readiness decisions (append-only)

Format: date · node · decision · rejected alternative · reversal trigger. Never edit a past entry; supersede it.

| ID | Date | Node | Decision | Rejected | Reverse when |
|---|---|---|---|---|---|
| R-001 | 2026-12-09 | all | Audit `main` (`02a837c`), not the session base `44aacea` (444 commits behind). Owner chose this. | Audit the stale base; audit both and diff | Never; stale-base findings were discarded |
| R-002 | 2026-12-09 | all | `.readiness/` is a scorecard over the existing record. Code truth stays in `CLAUDE.md`, program state in `docs/build/implementation-status.md`, engineering findings in `docs/audits/2026-11-01/`. Node files point there instead of copying. | A second status system that restates them | The two drift: then delete the duplicate here |
| R-003 | 2026-12-09 | all | `CLAUDE.md` is not cut to 80 lines in this change. `CONTRIBUTING.md` makes it the per-service map with file:line rows; it only gains a pointer to this folder. | Rewrite it lean now | Owner approves moving the service table to `docs/build/` in its own PR |
| R-004 | 2026-12-09 | all | Status words: BLOCKED (cannot launch until fixed), GAP (artifact does not exist), AT-RISK (exists, falsified in part), VERIFIED (evidence named). No percentages (`CONTRIBUTING.md` Documentation). | Percent-ready scores | — |

## Open decisions (owner's to make; each blocks the node named)

| Node | Question | Why it blocks |
|---|---|---|
| product | What is the MVP cut of the 150-requirement contract, and what is explicitly out? | Spec forbids scope reduction (`docs/design/brandme/CLAUDE_BUILD_PROMPT.md`); 16k+ lines of commerce/chain/spatial code sit unreachable while sign-in is missing |
| finance | Who funds a points credit applied to a merchant's order when Brand.Me is not merchant of record? | `rewards/credits.py:60` fixes 1 point = 1 cent; no revenue line exists to cover it |
| compliance | Which legal entity, which launch regions, adults-only enforced how? | No terms, privacy notice or licence file exists to review |
| full-stack-infra | Is `lux-realestate-app` the intended GCP project for images? | `.github/workflows/ci-cd.yml:41`; unconfirmed per `docs/build/implementation-status.md` Blockers |
