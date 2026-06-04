# Synthetic customer facts (example)

**Do not use real PII.**

Resolve org and agent fields from [`company/COMPANY.md`](../../../company/COMPANY.md).

```json
{
  "organizationName": "{{organizationName}}",
  "customerPortalUrl": "{{customerPortalUrl}}",
  "customerServicePhone": "{{customerServicePhone}}",
  "defaultAgentName": "{{agentName}}",
  "managerName": "{{managerName}}",
  "humanName": "{{humanName}}",
  "humanTitle": "{{humanTitle}}",
  "humanEmail": "{{humanEmail}}",
  "humanPhone": "{{humanPhone}}",
  "saveManagerPhone": "{{humanPhone}}",
  "paymentProfileSummary": "Visa ending 4242; last charge failed",
  "churnSegment": "elevated",
  "yChurnScore": 0.68,
  "timeZone": "America/Denver",
  "activeActionSlug": "fix-payment-information"
}
```
