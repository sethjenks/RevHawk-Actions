---
layer: room
parent: actions/add-autopay
revhawk_slug: autopay
status: draft
---

# Add AutoPay

**Category:** Lock In. **Audience:** pest-control operator retention and CS teams.

## Goal

Increase autopay enrollment after payment events.

## Process (summary)

Eligibility (FR + churn) → enroll → schedule SMS → initial/follow-up → inbound agent → outcome / writeback.

## Documents

| File | Purpose |
|------|---------|
| [action_spec.md](action_spec.md) | Full fidelity prototype |
| [acceptance.md](acceptance.md) | Definition of done |
| [fixtures/](fixtures/) | Synthetic facts and threads |
| [skills/CONTEXT.md](skills/CONTEXT.md) | Room skill index |

## What good looks like

Measurable conversion without compliance issues; conservative tone; clear handoff paths.

## What to avoid

Cross-org data joins; aggressive pitching on cancel saves; hallucinating policy; ignoring opt-out.

## AI behavior

Read this file, then `action_spec.md`, then `skills/CONTEXT.md`. Do not load other rooms.
