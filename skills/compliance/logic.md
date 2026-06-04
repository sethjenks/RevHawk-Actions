# Compliance logic

## Pre-send (outreach queue)

1. Customer has valid phone and mappable time zone
2. Project has required outreach facts (`customerServicePhone`, `customerPortalUrl`) where dispatch requires them
3. Pre-dispatch gates pass (see `skills/channels/sms-texting/logic.md`)
4. Send window open in customer local time

## Inbound

1. Detect opt-out language → stop automated replies; update enrollment outcome as required
2. Hostile or abusive messages → opt-out protocol; no argument
3. Out-of-scope questions → callback handoff; do not invent policy answers

## Documentation duty

Each `action_spec.md` must state how this action complies with timezone, opt-out, and touch limits.
