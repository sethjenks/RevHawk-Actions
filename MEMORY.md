---
layer: memory
parent: .
status: living
---

# MEMORY — Working Memory

Scratchpad for this workspace. Update as you learn during sessions.
**Stable source of truth:** [`AGENTS.md`](AGENTS.md) (workspace map), [`company/`](company/) (brand + tenant), [`ACTIONS_INDEX.md`](ACTIONS_INDEX.md), room `action_spec.md` files—not this file.

---

## Key Decisions

- **Workspace model:** Markdown-only prototypes; implementation truth in RevHawk monorepo (`definitions.ts`, outreach SMS docs).
- **Product models:** Outreach Action vs Recommended Action (NBA)—document per room in `action_spec.md`.
- **Demo tenant:** `company/BRAND.md`, `COMPANY.md`, `PLAYBOOK.md`, `SUPPORT.md`; variables `{{organizationName}}`, etc.
- **SMS personas:** Root `agents/{name}/SOUL.md` (Maria default, James manager); human contact in `company/COMPANY.md` only.
- **Escalation:** Routine → agent tier → human tier (see `company/COMPANY.md` matrix).
- **Fixtures:** Outbound/system lines use Mustache; customer/agent lines literal unless templated.
- **Conventions:** Only root `README.md`; folders use `CONTEXT.md`; no real PII in fixtures.

---

## Workspace Status

### Action rooms ([`ACTIONS_INDEX.md`](ACTIONS_INDEX.md))

| Tier | Room | Spec | Fixtures | Notes |
|------|------|------|----------|-------|
| P0 | add-autopay | draft | threads + facts | Profile vars wired |
| P0 | fix-billing-info | draft | threads + facts | Profile vars wired |
| P0 | cancel-attempt-follow-up | draft | threads + facts | Manager escalation in happy-path |
| P1 | win-back, accounts-receivable, smart-price-increases | outline | — | |
| P2 | five skeleton rooms | skeleton | — | |

### Platform skills (`skills/`)

| Area | Status | Notes |
|------|--------|-------|
| `channels/sms-texting/` | partial | llm-skills, instructions, templates |
| `compliance/` | stub | |
| `channels/voice-agent`, `email` | stub | |
| `data/field-routes`, `data/churn-model` | stub | |
| `agents/mcp-claude/` | stub | MCP tooling—not SMS personas |

### Profile layer (`company/`, `agents/`)

| Artifact | Status |
|----------|--------|
| `company/BRAND.md` | draft |
| `company/COMPANY.md` | draft |
| `company/PLAYBOOK.md` | draft |
| `company/SUPPORT.md` | living |
| `agents/maria/SOUL.md` | draft |
| `agents/james/SOUL.md` | draft |

---

## Monorepo Alignment

| Workspace slug | Monorepo / product | Aligned? | Notes |
|--------------|-------------------|----------|-------|
| `autopay` | `definitions.ts` | partial | SMS pack in `sms-autopay/` |
| `fix-payment-information` | | TBD | |
| `cancel-attempt-follow-up` | | TBD | |

**Open alignment gaps:**

- Multi-action SMS router vs single autopay skill pack in code.

---

## Experiments

| ID | Hypothesis | Status | Link |
|----|------------|--------|------|
| — | — | — | [`experiments/CONTEXT.md`](experiments/CONTEXT.md) |

---

## Session Log

### Heartbeat — 2026-06-04

- Implemented brand/company/agent identity wiring: `company/` pack, root `agents/` SOUL files, `MEMORY.md`, P0 fixture Mustache refactor, map and SMS instruction updates.

### Sessions 1–N (summary)

- Initial map: 11 action rooms under `actions/`, platform `skills/`, P0 full rooms.

---

## Known Issues

- None tracked after profile wiring.

---

## Next Actions

1. Align P1 room specs with `company/` variables when those rooms deepen.
2. Sync `role-purpose` / tone content from RevHawk `sms-autopay` when code alignment pass runs.

---

## What Worked

- Single `company/` folder for BRAND + COMPANY + PLAYBOOK + SUPPORT keeps tenant config discoverable.
- Separating root `agents/` from `skills/agents/` avoids MCP vs SMS persona confusion.

---

## What Didn't

- (none logged yet)
