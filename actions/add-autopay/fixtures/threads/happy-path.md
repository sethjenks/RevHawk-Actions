# Thread: happy-path — Add AutoPay

Synthetic SMS thread. No real PII.

*Profile: [`company/BRAND.md`](../../../../company/BRAND.md), [`company/COMPANY.md`](../../../../company/COMPANY.md).*

## Messages

1. **Outbound (system):** Thanks for your recent payment to {{organizationName}}. Enable AutoPay at {{customerPortalUrl}} — takes about a minute.
2. **Customer:** Ok I'll set it up tonight
3. **Agent ({{agentName}}):** Great — the link above walks you through it. Reply if anything looks off on your card.

## Expected outcome

**Converted** — customer enables autopay via portal; FR note optional; dashboard success.
