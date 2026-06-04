---
layer: company
parent: company
status: draft
---

# Company — demo tenant

Canonical org and escalation variables for prototypes. Brand: [BRAND.md](BRAND.md). Policies: [PLAYBOOK.md](PLAYBOOK.md). Support KB: [SUPPORT.md](SUPPORT.md).

## Variable catalog

| Key | Mustache | Description | Used in |
|-----|----------|-------------|---------|
| `organizationName` | `{{organizationName}}` | Legal or trade name in SMS | Templates, threads, FR payload |
| `customerPortalUrl` | `{{customerPortalUrl}}` | Self-serve portal deep link | Templates, threads |
| `customerServicePhone` | `{{customerServicePhone}}` | General office line | Handoff, SUPPORT |
| `defaultTimeZone` | `{{defaultTimeZone}}` | Quiet hours / scheduling context | Compliance, config |
| `defaultAgentName` | `{{agentName}}` (alias) | Default SMS persona | Threads, inbound |
| `managerName` | `{{managerName}}` | Manager-tier mention | Cancel save, escalation |
| `humanName` | `{{humanName}}` | Real human contact (not SMS persona) | Human escalation |
| `humanTitle` | `{{humanTitle}}` | Job title for handoff copy | Human escalation |
| `humanEmail` | `{{humanEmail}}` | Synthetic contact email | Human escalation |
| `humanPhone` | `{{humanPhone}}` | Human callback line | Human escalation |
| `saveManagerPhone` | `{{saveManagerPhone}}` | Alias → `humanPhone` | Cancel templates |

## Resolved values (demo)

### Organization

| Variable | Demo value |
|----------|------------|
| `organizationName` | Example Pest Control |
| `customerPortalUrl` | `https://portal.example.com/c/demo` |
| `customerServicePhone` | `(555) 010-0200` |
| `defaultTimeZone` | `America/Denver` |

### Human contact

Real person for human-tier escalation—not the SMS persona voice.

| Variable | Demo value | Notes |
|----------|------------|-------|
| `humanName` | James | |
| `humanTitle` | Save Manager | |
| `humanEmail` | `james@example-pest.demo` | Synthetic |
| `humanPhone` | `(555) 010-0300` | |

**Aliases:** `{{saveManagerPhone}}` → `{{humanPhone}}`. Use `{{customerServicePhone}}` for generic “call the office” when not naming `humanName`.

### Agent roster

Identity detail in [`agents/`](../agents/).

| Role | Name | Presence | SOUL |
|------|------|----------|------|
| Default (standard) | Maria | female | [`agents/maria/SOUL.md`](../agents/maria/SOUL.md) |
| Manager (escalation) | James | male | [`agents/james/SOUL.md`](../agents/james/SOUL.md) |

| Variable | Demo value |
|----------|------------|
| `defaultAgentName` | Maria |
| `defaultAgentPresence` | female |
| `managerName` | James |
| `managerPresence` | male |

`{{agentName}}` resolves to Maria; `{{managerName}}` to James.

**Human vs manager:** In this demo, James is both `managerName` (SMS mention) and `humanName` (callback with title/phone/email). Production orgs may split these roles.

## Escalation paths

Policies: [PLAYBOOK.md](PLAYBOOK.md). Do not duplicate in SOUL files—reference this table.

| Tier | Trigger (prototype) | Variables / behavior |
|------|---------------------|----------------------|
| **None** | FAQ, portal link, simple yes/no | Maria; `{{agentName}}` |
| **Agent escalation** | Out of scope, save offer, callback request, asks for supervisor | Offer `{{managerName}}` callback; manager voice rare in SMS—usually third-person |
| **Human escalation** | Hostile, legal threat, repeated failure, “talk to a person”, STOP after handoff | `{{humanName}}`, `{{humanTitle}}`, `{{humanPhone}}`, `{{humanEmail}}`; fallback `{{customerServicePhone}}` |

**Example lines**

- Agent tier: “I can have {{managerName}}, our save manager, call you back if that helps.”
- Human tier: “For account help, contact {{humanName}}, our {{humanTitle}}, at {{humanPhone}} or {{humanEmail}}.”

## Example resolved outbound

Thanks for your recent payment to {{organizationName}}. Enable AutoPay at {{customerPortalUrl}} — takes about a minute.

## Not in this file

Action- or customer-specific fields stay in room fixtures: `paymentProfileSummary`, `churnSegment`, `yChurnScore`, `activeActionSlug`.

## Constraints

- Synthetic demo only; no real PII.
- Align field names with RevHawk monorepo where applicable (`customerPortalUrl`, `customerServicePhone` per [`skills/compliance/logic.md`](../skills/compliance/logic.md)).
