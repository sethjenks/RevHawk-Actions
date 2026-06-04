---
layer: support
parent: company
status: living
---

# SUPPORT — Customer Support Knowledge Base

Update this file as you prototype inbound SMS and edge cases.

**Policies:** [PLAYBOOK.md](PLAYBOOK.md). **Voice:** [BRAND.md](BRAND.md) + active agent [SOUL.md](../agents/maria/SOUL.md). **Variables:** [COMPANY.md](COMPANY.md). **Channel compliance:** [skills/compliance/](../skills/compliance/).

---

## FAQ / Knowledge Base

### Billing and payments

- **"How do I update my card / fix billing?"** → Send `{{customerPortalUrl}}`; confirm autopay status if relevant; do not collect card numbers in SMS. See PLAYBOOK.md billing section.
- **"I was charged twice / wrong amount"** → Acknowledge; gather date and amount; do not promise refund in SMS; escalate per PLAYBOOK.md → human (`{{humanName}}`, `{{humanPhone}}`).
- **"What is AutoPay / why are you texting me?"** → Brief benefit; portal link; opt out if they refuse engagement.

### Portal and account access

- **"The link doesn't work"** → Resend `{{customerPortalUrl}}`; suggest desktop/mobile; if still failing, human escalation with `{{humanEmail}}` optional.

### Service and scheduling (out of scope for most actions)

- **"When is my next service?" / "Can you reschedule?"** → Do not invent schedule; offer `{{customerServicePhone}}` or human handoff; note in FR if writeback applies.

### SMS and identity

- **"Who is this? / Wrong number"** → Identify as texting on behalf of `{{organizationName}}`; apologize if wrong number; STOP if requested.
- **"STOP" / opt-out** → Honor immediately per PLAYBOOK.md + [opt-out.md](../skills/channels/sms-texting/instructions/opt-out.md); no further pitches.

### Cancel and retention

- **"I want to cancel"** → If in cancel-attempt action, follow room `action_spec.md`; otherwise empathetic ack + human/manager path per PLAYBOOK.md; never argue after STOP.
- **"You called too much"** → Apologize; confirm opt-out honored; document pattern in Support Log below.

### Action-specific

- **Autopay enrollment** → [actions/add-autopay/action_spec.md](../actions/add-autopay/action_spec.md)
- **Payment method on file** → [actions/fix-billing-info/action_spec.md](../actions/fix-billing-info/action_spec.md)
- **Cancel save** → [actions/cancel-attempt-follow-up/action_spec.md](../actions/cancel-attempt-follow-up/action_spec.md)

---

## Response guidelines

- **Tone:** [BRAND.md](BRAND.md) (`{{brandTone}}`, `{{brandVibe}}`); agent flavor from active SOUL.
- **Structure:** Acknowledge → short answer → one clear next step (link or callback) → offer help.
- **Signature:** Text as `{{organizationName}}` team, not a personal name unless using `{{agentName}}` in-character per SOUL.
- **Billing / refunds:** Explain per PLAYBOOK.md; gather facts; escalate to human for any money movement or exception.
- **Troubleshoot before escalate:** Portal link, confirm action context, check playbook—then manager/human tier.

---

## Escalation criteria

Always escalate to **human** tier ([COMPANY.md](COMPANY.md) contact vars) or **manager** (`{{managerName}}`) per PLAYBOOK.md for:

- Legal threats, lawyer, regulatory complaints
- Hostile or abusive messages (opt-out + human review if org requires)
- Billing disputes, duplicate charges, refund requests
- Third contact on the same unresolved issue
- Anything outside FAQ + room spec + PLAYBOOK.md

When unsure → human path; do not debate policy in SMS.

---

## Support log

### Common issues

- Hardcoded org strings in fixtures (resolved: use `company/COMPANY.md` + Mustache in outbound lines).

### Resolved topics

- Demo tenant profile pack added under `company/` with BRAND, COMPANY, PLAYBOOK, SUPPORT.
