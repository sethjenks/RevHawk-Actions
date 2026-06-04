# RevHawk Actions

Markdown workspace for prototyping **agentic retention and churn actions** before implementation in the [RevHawk](https://github.com/) monorepo (`/Users/sethjenks/dev/RevHawk`).

This repo is documentation and design only—no runnable code, secrets, or real customer PII.

## How to work here

1. Read [`AGENTS.md`](AGENTS.md) (canonical map and routing). Claude Code: [`CLAUDE.md`](CLAUDE.md) redirects there.
2. Demo tenant: [`company/`](company/) (brand + org vars + playbook + support), then [`agents/`](agents/) SOUL for SMS voice.
3. Open [`ACTIONS_INDEX.md`](ACTIONS_INDEX.md) and pick an action under [`actions/`](actions/).
4. Read that room’s `CONTEXT.md`, then **`action_spec.md`** (the fidelity document).
5. Use `fixtures/` for synthetic customer facts and example threads (org vars from `company/COMPANY.md`).
6. Compose behavior from room `skills/` and root [`skills/`](skills/) (channels, data, compliance).

**Only this file is `README.md`.** Every other folder uses `CONTEXT.md` as its index.

## Priority tiers

| Tier | Depth |
|------|--------|
| P0 | Full spec, fixtures, skills tree (`actions/add-autopay`, `actions/cancel-attempt-follow-up`, `actions/fix-billing-info`) |
| P1 | Spec outline + skill stubs under `actions/` |
| P2 | CONTEXT + action_spec skeleton under `actions/` |

## Product code (source of truth)

- Outreach actions: `RevHawk/apps/dashboard/lib/outreach-actions/definitions.ts`
- SMS E2E: `RevHawk/docs/outreach-actions-sms-e2e.md`
- SMS AI skills: `RevHawk/packages/ai/src/skills/sms-autopay/`
