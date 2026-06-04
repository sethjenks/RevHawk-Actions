---
layer: brand
parent: company
status: draft
---

# Brand

Market-facing positioning for the demo pest-control tenant. Operational variables live in [COMPANY.md](COMPANY.md).

## Brand voice

| Field | Demo value | Mustache (optional) |
|-------|------------|---------------------|
| `brandTone` | Professional | `{{brandTone}}` |
| `brandVibe` | Elegant | `{{brandVibe}}` |
| `targetAudience` | Homeowners in suburban markets who value reliability over lowest price | — |
| `valueProposition` | Worry-free pest protection with respectful service and clear billing | — |
| `brandIdentity` | Trusted local expert—not a discount spray-and-go vendor | — |
| `keyMetrics` | Retention rate, autopay adoption, cancel-save rate, NPS (prototype placeholders) | — |
| `competitiveNotes` | vs national chains: local accountability and named technicians; vs DIY: safety, guarantees, and consistent treatment | — |

## Usage

- [`agents/`](../agents/) SOUL files operate within this tone and vibe.
- Room `action_spec.md` **Metrics** sections may reference key metrics here instead of redefining.
- [`skills/channels/sms-texting/instructions/tone-guidelines.md`](../skills/channels/sms-texting/instructions/tone-guidelines.md) points here for org-level voice.
