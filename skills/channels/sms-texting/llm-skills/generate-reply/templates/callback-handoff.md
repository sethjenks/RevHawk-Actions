# callback-handoff

**When:** Customer requests callback, supervisor, or human help.

**Variables:** `{{managerName}}`, `{{humanName}}`, `{{humanTitle}}`, `{{humanPhone}}`, `{{humanEmail}}`, `{{customerServicePhone}}`, `{{saveManagerPhone}}` (alias of `{{humanPhone}}`)

**Escalation:** [`company/COMPANY.md`](../../../../../../company/COMPANY.md), [`company/PLAYBOOK.md`](../../../../../../company/PLAYBOOK.md)

---

Manager tier: offer callback from {{managerName}} when room spec allows.

Human tier: For account help, contact {{humanName}}, our {{humanTitle}}, at {{humanPhone}} or {{humanEmail}}. Fallback: {{customerServicePhone}}.
