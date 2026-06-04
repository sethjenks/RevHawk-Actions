---
layer: tool
parent: skills
status: draft
---

# Platform skills catalog

Shared capabilities composed by action rooms. Action-specific behavior lives under `actions/{room}/skills/`.

## Load order

1. `skills/compliance/` when designing any outbound or inbound touch
2. `skills/data/` for customer facts and churn prioritization
3. `skills/channels/` for message delivery and LLM conversation
4. `skills/agents/` for MCP / external Claude tooling

## Channels

| Folder | Purpose |
|--------|---------|
| [channels/sms-texting](channels/sms-texting/) | Twilio SMS, webhook, four LLM skills, instructions |
| [channels/voice-agent](channels/voice-agent/) | Voice outreach agent (stub) |
| [channels/email](channels/email/) | Email outreach (stub) |

## Data

| Folder | Purpose |
|--------|---------|
| [data/field-routes](data/field-routes/) | Read/write customer, subscription, route, plan, service data |
| [data/churn-model](data/churn-model/) | Churn propensity segments and prioritization |

## Agents

| Folder | Purpose |
|--------|---------|
| [agents/mcp-claude](agents/mcp-claude/) | RevHawk MCP + Claude; tool boundaries |

## Compliance

| Folder | Purpose |
|--------|---------|
| [compliance](compliance/) | TCPA, opt-out, A2P, time zones, silent disengagement |
