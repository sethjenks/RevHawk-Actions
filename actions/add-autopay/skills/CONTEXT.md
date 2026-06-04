---
layer: room-skills
parent: actions/add-autopay/skills
revhawk_slug: autopay
status: draft
---

# Skills index — Add AutoPay

## Root platform tools

- `skills/channels/sms-texting`
- `skills/data/field-routes`
- `skills/data/churn-model`
- `skills/compliance/`

## Local skills

| Folder | Purpose |
|--------|---------|
| eligibility/ | Who enters this action |
| outreach-flow/ | Cadence, channels, templates |
| outcomes-and-writeback/ | Terminal states and FR notes |

## Load order

Room `CONTEXT.md` → `action_spec.md` → this file → local `logic.md` / `templates/` → root tools as needed.
