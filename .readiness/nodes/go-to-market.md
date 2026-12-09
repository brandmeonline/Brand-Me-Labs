# 12 Go to Market — GAP

Revision `02a837c`, verified 2026-12-09. Nothing in this node is evidenced by the repo; everything below is absence, searched by grep across the tree outside `docs/archive/`.

| Artifact | State | Note |
|---|---|---|
| Target customer / ICP | GAP | Zero hits for a customer definition. The spec says adults interested in style (`docs/design/brandme/01-product-experience.md:30`); no segment, geography or size |
| Positioning against alternatives | GAP | Zero hits for "positioning" or any competitor |
| Pricing and packaging | GAP | No price for members, houses or merchants anywhere |
| Acquisition channel | GAP | `referral_activated` rule is defined and not wired (`brandme_core/domains/rewards/rules.py:50`) |
| Launch sequence | GAP | Delivery stages W00–W11 are build order, not a launch plan |
| Feedback instrumentation | GAP | No product analytics (`product.md`) |
| Supply side | UNVERIFIED | Nordstrom/Impact affiliate approval is a prerequisite the code records as not held (`brandme_core/domains/providers/nordstrom.py:3-33`). No signed merchant, house or brand is evidenced |

## Fastest real-world failure
A visitor who likes the onboarding cannot create an account (`service-design.md`), so there is no one to retain, invite or measure. Second: the friend-decision loop needs at least two members who know each other; no invite or referral path is wired, so a solo member's Circle is permanently empty.

## Next 3 (ChatGPT-side framing work, then record here)
1. One-page ICP and positioning brief: who, the job they hire it for, the alternative they use today, why they switch.
2. Pricing hypotheses per side (member free? house or merchant pays for what?), each tied to a line in `finance.md`.
3. Cold-start plan for the two-sided decision loop: wire the invite/referral path or seed circles; define the first 50 members and where they come from.

## Verify
Brief committed under `docs/` with a date and owner · referral rule `wired=True` with tests, or a recorded decision not to · activation and D7 measured for the first cohort.
