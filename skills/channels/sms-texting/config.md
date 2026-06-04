# SMS platform config (global)

Action-specific rules (e.g. autopay only after payment) belong in `actions/{room}/skills/outreach-flow/config.md`.

## Transport

- Live Twilio: worker `OUTREACH_QUEUE_DISPATCH_ENABLED=true`
- Dashboard Inbox: simulated transport only

## Queue / scheduler

- Repeating scheduler (~5 min) when outreach queue feature enabled
- Default daily initial cap when org config missing (see pipeline docs)

## Twilio / org

- A2P brand and campaign approved
- Default outbound number matches org Twilio config
- Inbound webhook configured

## Messaging

- Max segments / length guards (see `check-message-length`)
- Normalize em dashes in outbound body

## Time

- Per-customer time zone required for scheduling
- Send only in allowed local windows (see `skills/compliance/`)
