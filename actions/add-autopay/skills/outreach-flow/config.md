# Outreach flow config — Add AutoPay

**Action-specific timing (not global SMS):**

| Knob | Default | Notes |
|------|---------|-------|
| `sendAfterPayment` | true | Do not send initial until payment event confirmed in FR |
| `initialDelayHours` | ~24 | Overnight batch → next-day send window |
| `maxFollowUps` | 2 | After initial + portal nudge |
| `followUpIntervalDays` | 3 | Conservative |

Global send windows, Twilio, and queue behavior: `skills/channels/sms-texting/config.md`.
