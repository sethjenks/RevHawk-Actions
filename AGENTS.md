# RevHawk Actions — Agent map

**Who:** RevHawk team. **Goal:** High-fidelity prototypes of agentic actions for pest-control retention (proactive + reactive churn).

**Audience:** Any coding agent (Claude, Codex, Gemini, Cursor, etc.). This file is the canonical workspace map. [`CLAUDE.md`](CLAUDE.md) points here for Claude Code compatibility.

## Product models

| Model | Use when |
|-------|----------|
| **Outreach Action** | Campaign enrollment, queue, scheduler/dispatch, Actions UI |
| **Recommended Action (NBA)** | Rules-engine recommendations; may pair with outreach later |

Document the model in each room’s `action_spec.md`. Monorepo: `definitions.ts`, `rules-engine/ARCHITECTURE.md`.

## Workspaces

- **`company/`** — demo tenant: `BRAND.md`, `COMPANY.md`, `PLAYBOOK.md`, `SUPPORT.md`; see [`company/CONTEXT.md`](company/CONTEXT.md)
- **`agents/`** — SMS personas (`maria/`, `james/` SOUL files)—**not** `skills/agents/` (MCP)
- **`actions/`** — 11 action rooms; see [`actions/CONTEXT.md`](actions/CONTEXT.md) and [`ACTIONS_INDEX.md`](ACTIONS_INDEX.md)
- **`skills/`** — platform: `compliance/`, `channels/`, `data/`, `agents/`
- **`experiments/`** — cross-action hypotheses (optional)
- **`MEMORY.md`** — session scratchpad (decisions, log); not tenant config

## Routing

| Task | Go to | Read first |
|------|--------|------------|
| Demo tenant / org variables | [`company/`](company/) | `CONTEXT.md` → `BRAND.md` → `COMPANY.md` |
| SMS persona / voice | [`agents/`](agents/) | `CONTEXT.md` → `maria/SOUL.md` (default) |
| Inbound FAQ / support tone | [`company/SUPPORT.md`](company/SUPPORT.md) | `PLAYBOOK.md` |
| Session context / recent changes | [`MEMORY.md`](MEMORY.md) | `Key Decisions` → `Session Log` |
| Pick an action | [`actions/`](actions/) → `{room}/` | `CONTEXT.md` → `action_spec.md` |
| Roster / slugs | [`ACTIONS_INDEX.md`](ACTIONS_INDEX.md) | — |
| Example conversations / facts | `actions/{room}/fixtures/` | `customer-facts.example.md`, `threads/` |
| Action-specific agent logic | `actions/{room}/skills/{skill}/` | `CONTEXT.md` → `logic.md` → `templates/` |
| Platform SMS / voice / email | `skills/channels/{tool}/` | `CONTEXT.md` |
| Field Routes / churn data | `skills/data/{tool}/` | `CONTEXT.md` |
| MCP / external Claude | `skills/agents/mcp-claude/` | `CONTEXT.md` (not root `agents/`) |
| Compliance (all channels) | `skills/compliance/` | `CONTEXT.md` |
| Tool catalog | `skills/` | `CONTEXT.md` |

## Load order (demo profile + SMS)

When prototyping outbound SMS or reviewing fixtures:

1. [`company/BRAND.md`](company/BRAND.md)
2. [`company/COMPANY.md`](company/COMPANY.md) — Mustache org/contact vars
3. [`company/PLAYBOOK.md`](company/PLAYBOOK.md)
4. [`company/SUPPORT.md`](company/SUPPORT.md)
5. Active [`agents/{name}/SOUL.md`](agents/CONTEXT.md) (default Maria)
6. Room `action_spec.md` and room `skills/`

## CONTEXT frontmatter (required)

```yaml
---
layer: actions | room | room-skills | tool | llm-skill | instructions | brand | company | playbook | support | agent-soul | memory
parent: path/from/repo/root
revhawk_slug: optional
status: draft | review | aligned-with-code
---
```

## Naming

- Fidelity doc: `action_spec.md`
- Logs: `YYYY-MM-DD_log.md`
- Experiments: `experiments/NNN-hypothesis.md`
- Skill folders: `config.md`, `logic.md`, `templates/*.md`

## Constraints

- Markdown only; no secrets; **no real PII** in `fixtures/`
- Link to RevHawk monorepo for implementation truth
- Action-specific timing (e.g. autopay after payment) belongs in **room** `skills/`, not global SMS config

## Multi-agent testing

Use this same map when running the workspace in **Codex**, **Gemini**, or other agents. Do not fork routing per vendor—update `AGENTS.md` (and linked `CONTEXT.md` files) once. Room behavior and tenant vars live under `company/` and `actions/`; vendor-specific MCP tooling stays under `skills/agents/mcp-claude/`.
