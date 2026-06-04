# Actions index

All rooms live under [`actions/`](actions/). Demo tenant profile: [`company/`](company/). See [`actions/CONTEXT.md`](actions/CONTEXT.md) for layout and load order.

| Room folder | Display name | RevHawk slug | Tier | Trigger (default) | Channels | Spec status |
|-------------|--------------|--------------|------|-------------------|----------|-------------|
| [actions/add-autopay](actions/add-autopay/) | Add AutoPay | `autopay` | P0 | Outreach | SMS | draft |
| [actions/fix-billing-info](actions/fix-billing-info/) | Fix Billing Info | `fix-payment-information` | P0 | Outreach | SMS | draft |
| [actions/cancel-attempt-follow-up](actions/cancel-attempt-follow-up/) | Cancel Attempt Follow-up | `cancel-attempt-follow-up` | P0 | Outreach | SMS | draft |
| [actions/win-back](actions/win-back/) | Win-Back | TBD | P1 | NBA / hybrid | SMS, voice | outline |
| [actions/accounts-receivable](actions/accounts-receivable/) | Accounts Receivable | TBD | P1 | NBA / hybrid | SMS, voice | outline |
| [actions/smart-price-increases](actions/smart-price-increases/) | Smart Price Increases | TBD | P1 | Outreach / hybrid | SMS, email | outline |
| [actions/smart-appointment-reminders](actions/smart-appointment-reminders/) | Smart Appointment Reminders | TBD | P2 | Outreach | SMS | skeleton |
| [actions/smart-appointment-follow-up](actions/smart-appointment-follow-up/) | Smart Appointment Follow-up | TBD | P2 | Outreach | SMS | skeleton |
| [actions/upsell-cross-sell](actions/upsell-cross-sell/) | Upsell / Cross Sell | TBD | P2 | NBA | SMS | skeleton |
| [actions/service-experience-outreach](actions/service-experience-outreach/) | Service Experience Outreach | TBD | P2 | NBA | SMS | skeleton |
| [actions/low-review-follow-up](actions/low-review-follow-up/) | Low Review Follow-up | TBD | P2 | NBA | SMS | skeleton |

## Categories (product)

- **Lock In:** add-autopay, fix-billing-info, smart-price-increases
- **Retention:** cancel-attempt-follow-up, win-back
- **Operations:** smart-appointment-reminders
- **Advocacy:** smart-appointment-follow-up, service-experience-outreach, low-review-follow-up
- **Payment risk / growth:** accounts-receivable, upsell-cross-sell
