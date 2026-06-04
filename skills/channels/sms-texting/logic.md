# SMS orchestration logic

## Outbound (outreach queue)

1. Customer enrolled → `OutreachMessageQueueItem` created
2. Scheduler picks due items respecting caps and time zone
3. Pre-dispatch gates (customer validity, Twilio campaign, project outreach facts)
4. `generate-initial` (or templated initial) → send via Twilio
5. Log outcome; update queue row

## Inbound (webhook)

1. Twilio POST → webhook handler
2. Load active action enrollments for phone number
3. **`resolve-action-context`** — which action is this reply about? (descriptions + history; multi-action supported)
4. Fetch Field Routes facts at webhook layer (payment profile, customer info)
5. Build processed payload for agent (**no direct FR API from LLM**)
6. **`should-continue-replying`** — continue, silent, or handoff
7. If continue: **`generate-reply`** → send SMS
8. If handoff: callback messaging; no hallucinated policy answers
9. If silent: stop automated replies per policy

## Data boundary

Field Routes reads happen before the LLM turn. The model receives structured facts only.

## Enrollment (upstream)

Customer characteristics (churn rating, last payment, etc.) drive eligibility and enrollment in the database—not per-message ad hoc enrollment.
