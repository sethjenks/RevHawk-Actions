---
layer: actions
parent: actions
status: draft
---

# Actions

Eleven action rooms—each a self-contained prototype for one RevHawk retention or churn workflow.

## Roster

See [`ACTIONS_INDEX.md`](../ACTIONS_INDEX.md) for display names, slugs, tiers, and channels.

| Tier | Rooms |
|------|--------|
| P0 | [add-autopay](actions/add-autopay/), [cancel-attempt-follow-up](actions/cancel-attempt-follow-up/), [fix-billing-info](actions/fix-billing-info/) |
| P1 | [win-back](actions/win-back/), [accounts-receivable](actions/accounts-receivable/), [smart-price-increases](actions/smart-price-increases/) |
| P2 | [smart-appointment-reminders](actions/smart-appointment-reminders/), [smart-appointment-follow-up](actions/smart-appointment-follow-up/), [upsell-cross-sell](actions/upsell-cross-sell/), [service-experience-outreach](actions/service-experience-outreach/), [low-review-follow-up](actions/low-review-follow-up/) |

## Per-room layout

| File / folder | Purpose |
|---------------|---------|
| `CONTEXT.md` | Short index; links to spec and skills |
| `action_spec.md` | Fidelity document (who, how, outcomes) |
| `fixtures/` | Synthetic facts and example SMS threads (P0) |
| `acceptance.md` | Prototype-done checklist (P0) |
| `skills/` | Action-specific composition of platform tools |

## Demo tenant profile

Org and brand variables: [`company/`](../company/) (`BRAND.md`, `COMPANY.md`). Inbound FAQ patterns: [`company/SUPPORT.md`](../company/SUPPORT.md). SMS voice: [`agents/`](../agents/).

Fixtures: outbound/system lines use Mustache from `company/COMPANY.md`; see profile links in each thread file header.

## Load order

1. [`company/BRAND.md`](../company/BRAND.md) → [`company/COMPANY.md`](../company/COMPANY.md) (when copy uses org vars)
2. Room `CONTEXT.md`
3. `action_spec.md`
4. `skills/CONTEXT.md` → local `logic.md` / `templates/`
5. Root [`skills/`](../skills/CONTEXT.md) for platform channels, data, compliance
