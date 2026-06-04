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
  "paymentProfileSummary": "Quarterly plan; cancel flow started",
  "churnSegment": "high",
  "yChurnScore": 0.81,
  "timeZone": "America/Denver",
  "activeActionSlug": "cancel-attempt-follow-up"
}
```
