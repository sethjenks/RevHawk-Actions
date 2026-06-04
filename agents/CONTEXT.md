---
layer: agent-soul
parent: agents
status: draft
---

# SMS personas

Root-level agent identity files for **homeowner SMS** in action prototypes.

**Not** [`skills/agents/`](../skills/agents/) — that folder is MCP / external Claude tooling.

## Roster

Mirrors [company/COMPANY.md](../company/COMPANY.md).

| Role | Agent | SOUL |
|------|-------|------|
| Default | Maria | [maria/SOUL.md](maria/SOUL.md) |
| Manager (escalation) | James | [james/SOUL.md](james/SOUL.md) |

Human contact (James as real person with title/phone) is in `company/COMPANY.md`—not a SOUL file.

## Load order

1. [company/BRAND.md](../company/BRAND.md) → [company/COMPANY.md](../company/COMPANY.md) → [company/PLAYBOOK.md](../company/PLAYBOOK.md)
2. Active agent SOUL (Maria default; James when escalated to manager voice)
3. Room `action_spec.md` for action-specific goals

Read SOUL before writing agent lines in fixtures or SMS instructions.
