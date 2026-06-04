---
layer: room
parent: actions/cancel-attempt-follow-up
revhawk_slug: cancel-attempt-follow-up
status: draft
---

# Action spec: Cancel Attempt Follow-up


## 1. Summary

Save customers who recently attempted to cancel.

| Field | Value |
|-------|-------|
| RevHawk slug | `cancel-attempt-follow-up` |
| Tier | P0 |
| Trigger model | Outreach |
| Status | draft |

## 2. Trigger model

**Outreach Action** — enrollment via Actions UI or automated eligibility (TBD).

## 3. Eligibility

- Field Routes: customer phone present; subscription active (TBD refine)
- Churn: prioritize elevated propensity where configured (TBD thresholds)
- Exclusions: already on autopay / already resolved (action-specific)

## 4. Channels

Primary: **SMS**. Secondary: none at prototype stage.

## 5. Cadence

- Initial outbound after eligibility confirmed
- Follow-ups: conservative; respect silent disengagement
- Max touches: TBD per org config

Urgent but conservative; hand off to Save Manager when needed.

## 6. State machine

```mermaid
stateDiagram-v2
  [*] --> Eligible
  Eligible --> Enrolled: operator_or_rules_enroll
  Enrolled --> Scheduled: queue_item_created
  Scheduled --> Sent: dispatch_success
  Sent --> Replied: inbound_sms
  Replied --> Converted: goal_met
  Replied --> Silent: policy_stop
  Replied --> Handoff: callback_or_save_manager
  Sent --> OptOut: stop_keyword
  Converted --> [*]
  Silent --> [*]
  Handoff --> [*]
  OptOut --> [*]
```

## 7. Outcomes matrix

| Customer signal | Agent behavior | FR writeback | Dashboard |
|-----------------|----------------|--------------|-----------|
| Positive enrollment | Confirm; apply autopay/payment update | Note + subscription update | Success |
| Questions in FAQ scope | Short answer | Optional note | In progress |
| Out of scope | Callback handoff | Note | Handoff |
| STOP / hostile | Opt out | Note | Closed |
| No response after N touches | Silent | None | Closed |

## 8. Operator experience

- Actions UI: configure caps, autopilot, eligibility
- Inbox: simulated or live SMS thread
- Save Manager: Yes — escalate cancel saves

## 9. Metrics

- Success: TBD (e.g. autopay enabled / payment method updated)
- Recommended count / success rate placeholders in `definitions.ts` until Phase C wiring

## 10. Platform dependencies

- Demo profile: `company/BRAND.md`, `company/COMPANY.md`, `company/PLAYBOOK.md`, `company/SUPPORT.md`; SMS personas `agents/`
- `skills/channels/sms-texting`
- `skills/data/field-routes`
- `skills/data/churn-model`

## 11. Code alignment

- Definition: `RevHawk/apps/dashboard/lib/outreach-actions/definitions.ts` (slug `cancel-attempt-follow-up`)
- Pipeline: `processOutreachSchedulerJob`, `processOutreachDispatchJob`
- SMS AI (autopay today): `packages/ai/src/skills/sms-autopay/`
- Gap: multi-action SMS router; generic instructions vs per-action packs

## 12. Open questions

- Final eligibility rules per org
- Exact churn score thresholds
- Multi-action phone conflict rules
- Company-specific tone packs
