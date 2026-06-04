---
layer: tool
parent: skills/channels/sms-texting
status: draft
---

# SMS texting (platform)

Outbound and inbound SMS via Twilio, outreach queue, and LLM agent skills. Action-specific copy and timing live in **room** `skills/outreach-flow/`.

## Structure

- `config.md` — global send windows, queue, transport (not action-specific timing)
- `logic.md` — webhook orchestration
- `instructions/` — shared prompt sections (all LLM skills)
- `llm-skills/` — resolve-action-context, should-continue-replying, generate-initial, generate-reply
- `templates/` — platform-level patterns (opt-out, inbound)

## RevHawk references

- `apps/dashboard/app/api/twilio/webhook/route.ts`
- `apps/dashboard/lib/sms/inbound-llm-auto-reply.ts`
- `packages/ai/src/skills/sms-autopay/`
- `docs/outreach-actions-sms-e2e.md`

## Meeting notes

[Granola transcript (2026-06-04)](https://notes.granola.ai/t/be070f99-721d-4627-be54-3da42fcd7970-00demib2)
