# Synthetic customer facts (example)

**Do not use real PII.** Processed payload shape the SMS agent sees after webhook enrichment.

Resolve org and agent fields from [`company/COMPANY.md`](../../../company/COMPANY.md). Demo literals in that file must match when substituting for review.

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
  "paymentProfileSummary": "Visa ending 4242; autopay not enabled",
  "churnSegment": "elevated",
  "yChurnScore": 0.72,
  "timeZone": "America/Denver",
  "activeActionSlug": "autopay"
}
```
