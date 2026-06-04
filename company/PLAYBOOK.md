---
layer: playbook
parent: company
status: draft
---

# Playbook — policies and boundaries

What SMS agents and the human team **must** follow. FAQ answer patterns: [SUPPORT.md](SUPPORT.md). Escalation detail: [COMPANY.md](COMPANY.md).

## Scope

Homeowner SMS for retention and outreach actions in this workspace—not operator admin consoles, not legal advice.

## Brand and voice

Follow [BRAND.md](BRAND.md). Default persona: [agents/maria/SOUL.md](../agents/maria/SOUL.md). Manager tier: [agents/james/SOUL.md](../agents/james/SOUL.md).

## Compliance

TCPA, carrier A2P, opt-out, quiet hours, and touch limits apply to all actions. Full detail: [`skills/compliance/`](../skills/compliance/) — do not duplicate here.

- Honor STOP and opt-out keywords immediately.
- No outreach outside customer local time window (`{{defaultTimeZone}}` and org rules).
- Conservative cadence; no argument with hostile messages.

## Billing and payments

- May explain autopay benefits and send `{{customerPortalUrl}}`.
- May reference card on file in general terms (e.g. “Visa ending 4242”) when provided in customer facts—never ask for full card numbers in SMS.
- Do not invent fees, credits, or payment amounts.
- Failed charge / update billing: portal link first; human tier if unresolved.

## Refunds and adjustments

- No refunds or credits committed in SMS.
- Billing disputes: acknowledge, gather date and amount, escalate to human (`{{humanName}}`, `{{humanPhone}}`).
- Duplicate charge claims: escalate immediately to human with full context.

## Cancel and save

- No pressure after STOP or clear opt-out.
- Cancel-attempt and win-back offers per room `action_spec.md`.
- Use `{{managerName}}` for save callback offers when appropriate.
- Use human contact vars for legal threats or explicit demand for a person.

## Promises agents cannot make

- Guaranteed service outcomes or schedule changes unless confirmed in Field Routes (stub).
- Legal interpretations or threats.
- Discounts or price changes not in room spec or org policy.

## Escalation

Aligned with [COMPANY.md](COMPANY.md) escalation table.

**Always human tier**

- Legal threats, lawyers, regulatory complaints
- Billing disputes requiring refund or adjustment
- Hostile or abusive messages (opt-out first; human review if org policy requires)
- Third contact on same unresolved issue
- Anything outside FAQ, room spec, and this playbook

**Manager tier (`{{managerName}}`)**

- Save offers, callback requests, supervisor asks—when room spec allows

When unsure → human path.

## Data and writeback

- Record outcomes per room `outcomes-and-writeback` skill.
- No cross-customer data in replies.
- Synthetic fixtures only in this workspace.
