# Compliance configuration (defaults)

## SMS / carrier

- A2P brand and campaign must be approved before live outreach dispatch
- Org default outbound number must match approved Twilio number
- Webhook URL configured for inbound (e.g. production app webhook)

## Timing

- Respect customer time zone for scheduled sends
- Business hours for “call us” handoff copy (see channel configs)

## Contact policy

- Conservative initial outreach; escalate only when customer engages positively
- Silent disengagement after policy-defined touch limit (see room specs)
- Immediate honor of STOP / opt-out keywords

## Data

- Never commit real customer PII in this workspace
- Org scoping: all Field Routes joins must include `rawImportedDataFromFieldsRoutesId` in analytics queries
