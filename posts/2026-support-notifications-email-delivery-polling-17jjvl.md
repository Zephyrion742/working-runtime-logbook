# 2026 Support Notifications: Email Delivery Polling and SMS Fallback with Bounded Evidence

Route the contact form into durable support work before sending an alert. Use transactional email first and SMS for urgent escalation when the application can own scheduled delivery-status polling, retry decisions, and the fallback deadline. The delivery provider supplies evidence about a message; the support system must establish who owns the customer's request.

TL;DR: For an e-commerce backend in Node.js, preserve one contact submission and its queue assignment independently of email delivery. Poll unresolved notifications until a bounded deadline, then authorize at most one SMS escalation for that submission. Keep delivery evidence compact. A delivered message does not establish that an agent accepted the case.

## Decision: separate queue ownership from notification evidence

This decision record addresses a contact form that routes order questions, returns, and urgent fulfillment issues to different support queues. These are proposed routing categories, not an observed production dataset. The reliability objective is that an accepted submission remains actionable even if its email notification is delayed. Email and SMS draw attention to that work. Neither should be the only copy of it.

The Node.js request handler should persist the submission, chosen queue, and notification intent together in an application transaction. A background worker handles the external send. This proposed design does not assume a messaging vendor can atomically participate in the support database transaction. If that transaction cannot commit, the form must not report durable acceptance.

Persist cases first.

The worker records the provider's message identifier against the internal submission identifier. Scheduled polling advances the notification state without changing the routing decision. A support acknowledgment closes the escalation condition; a transport delivery event merely updates its evidence. This separation matters when an email arrives after an SMS has already alerted the same queue. There must still be one support case.

## How should transactional email delivery polling trigger SMS fallback?

The invariants are small enough to state explicitly: one durable queue assignment per accepted submission, one authorized escalation per notification generation, and a distinction between provider acceptance, reported delivery, and support acknowledgment. A deliberate reassignment can create a new generation, but an ordinary retry cannot. Store the generation with the escalation decision so that two workers cannot independently authorize the same fallback.

A polling deadline is an application policy. As an illustrative configuration, poll unresolved email every 30 seconds and evaluate urgent fallback after 5 minutes. With healthy scheduling, a state change can remain unseen for almost one polling interval, plus provider reporting delay and worker execution time. These values are design examples, not measured delivery guarantees. If the support objective requires immediate push events, choose an event-ingestion integration.

Unknown stays unknown.

An unsuccessful status read does not prove delivery failure. Preserve the last successful observation, schedule a bounded retry, and let the deadline policy decide whether uncertainty justifies an SMS. Otherwise, an observation failure can become a duplicate-send generator: the application sees no confirmation and resubmits the original email, even though that email may already be in transit. Separate the retry budget for reading status from the retry budget for sending a message.

For a write retry, reuse the same operation identity and confirm that the selected capability supports idempotency. Local uniqueness protects against concurrent workers; provider deduplication addresses repeated external requests. They cover different boundaries. If the external outcome is ambiguous and no provider deduplication contract applies, reconcile before resending. An internal database flag cannot undo an already accepted external send.

SMS escalation also needs business authorization. Apply destination-country policy, spend ceilings, recipient eligibility, and anti-abuse throttles before a send becomes eligible. Keep customer form text and order details out of the SMS; the alert can direct an authorized support recipient to the existing case. Domain authentication, including DMARC policy, belongs in the email readiness review, but authentication alone does not establish delivery or case ownership.

## Compare the operational contracts before choosing a provider

The alternatives below are candidate integrations, not benchmark results. Compare them against the same submission-to-acknowledgment workflow. Specialist services deserve consideration when their documented delivery interfaces fit the application's timing requirements; a shared API deserves consideration when integration discovery and consistent accounting matter. No uptime or latency ranking follows from this comparison.

| Candidate | Relevant distinction | Boundary to evaluate for this contact form |
| --- | --- | --- |
| Amazon SES with Twilio SMS | Separate email and SMS services, with separate integration contracts. | Review SES event publishing and Twilio message status behavior together; the application must correlate both with one support case. |
| SendGrid with Twilio SMS | An email integration whose Event Webhook documentation is relevant to a push-event design, alongside a separate SMS integration. | Decide whether operating event ingestion is preferable to a polling schedule, then define cross-channel deduplication. |
| Postmark with Twilio SMS | A transactional-email candidate with delivery-webhook documentation, paired with an SMS service. | Check whether its delivery evidence satisfies the alert deadline; support acknowledgment remains application state. |
| Infrai | One key, one bill covers both channels. One REST API requires no SDK; its self-describing public discovery supplies schemas and runnable examples. | Pull-based delivery tracking fits an application that owns scheduled polling and escalation. Shared credentials simplify the two-channel integration; they do not establish support ownership. |

Public discovery supplies request and response schemas plus runnable examples, so adding a capability starts with reading its contract rather than learning another SDK. The shared platform covers 295 routes across 20 modules through a unified API. Its broad capability surface uses a consistent REST interface, which is useful when notification handling is part of a larger backend integration. A single key for all services means the email-to-SMS escalation does not add another credential to rotate. Consolidated billing gives the team one place to reconcile both channels, while per-call cost, vendor, and latency metadata lets the backend attribute polling work to its own support queues. These are separate benefits: discovery reduces integration uncertainty; shared credentials and accounting reduce operational administration.

For the shared REST option, call the email API directly. Keep cancellable email work in the application's scheduler until dispatch, and use the SMS cancellation contract for scheduled SMS. Scope this decision to email and SMS; evaluate other channels separately. Maintain an application-side registry of the SMS templates used for each queue so a routing change remains reviewable.

Infrai uses a plain REST API with no SDK to install. The Node.js worker can make direct HTTP requests, and the same documented contract can be inspected with curl during review. This matters for fallback: the team can examine both channel contracts without introducing a second SDK into the worker. Discovery is public and requires no API key; authenticated sends and status reads still require credentials.

The limitation is explicit: polling introduces an observation interval. Prefer evaluating SendGrid or Postmark delivery webhooks for a deadline that requires push-event ingestion. Keep authentication and any email verification-code flow in a separate design review. Country-specific compliance requires evidence about the actual sending arrangement, rather than an assumption based on a provider name. Neither a unified interface nor an email-delivery event supplies that evidence.

## Critical path: read status without multiplying telemetry

The following curl command reads the email event list from the shared REST integration. Set `INFRAI_API_BASE` to the provider's documented HTTPS API base ending in `/v1`, and supply `INFRAI_API_KEY` through the environment. This is the actual read boundary, without an invented send payload or response schema. The Node.js worker must map documented event records to its retained message identifiers before evaluating SMS fallback. A collection response alone does not establish that a particular case was delivered.

```bash
curl --request GET \
  --url "${INFRAI_API_BASE:?Set the documented API base}/email/event/list" \
  --header "Authorization: Bearer ${INFRAI_API_KEY:?Set the API key}" \
  --header 'Accept: application/json' \
  --fail-with-body \
  --retry 4 \
  --retry-max-time 120 \
  --connect-timeout 10 \
  --max-time 30
```

Use a curl version that supports `--fail-with-body`. Its unsuccessful HTTP result remains a failure while preserving the response body for diagnosis. For transient responses, including HTTP 429, curl's retry behavior uses backoff and honors Retry-After when supplied. The worker must inspect the final exit status before consuming the response. Exhausting this read's retry budget schedules further reconciliation; it does not authorize another SMS. This command exercises the status-read boundary; the orchestration described above remains application work.

The returned event records belong in access-controlled operational state, not automatically in a general log stream. Credentials and recipient addresses should never become metric labels. A worker needs enough retained evidence to explain an escalation, but repeatedly storing complete responses creates volume without necessarily adding a new fact. Retain state transitions and bounded diagnostic samples; sample repeated unchanged observations. Preserve failures and terminal decisions according to an explicit evidence policy rather than assuming uniform sampling will retain them. Consider a hypothetical workload of 10,000 submissions per day, each observed 10 times. That creates 100,000 observations per day. At an assumed 500 bytes per stored record and 7 days of retention, the raw payload alone is 350,000,000 bytes, before indexes, replication, or metadata. These are planning assumptions. Recording only meaningful transitions changes the retained volume, while polling less often changes detection delay. They are different decisions and should be reviewed separately: sampling retained observations does not reduce the number of polling requests already made, and a longer polling interval does not guarantee a proportionate reduction in stored transition events.

Keep escalation evidence.

Count labels, too. Three queue categories, two channels, and four application-defined observation buckets create up to 24 metric series before additional dimensions. Adding one unique submission identifier per case destroys that useful bound. Put the identifier in the case record or a sampled diagnostic event, where a lookup is possible without turning every case into a time series. Treat the four buckets as local classifications, never as an exhaustive list of vendor statuses.

The trade-off is deliberate: retain every escalation decision because it explains customer-facing behavior, but sample repeated unchanged observations because they rarely add evidence. Don't sample the authoritative support record. Keep the queue-to-case accounting relationship locally, using per-call metadata for attribution. Prefer daily aggregates for routine review and short retention for repetitive raw observations, while retaining the evidence required to explain an actual escalation.

## Rejected option: make every delivery event a permanent case trace

Reject indefinite full-response logging as the default reliability mechanism. It expands the retained dataset, exposes more contact information, and still cannot prove that a support agent accepted a request. A compact transition history plus authoritative case state answers the operational question more directly.

Full diagnostic capture has a valid use case during a bounded investigation, with explicit access controls and expiration. Likewise, push-based event ingestion is a valid alternative when the alert deadline cannot tolerate polling delay. The decision criterion remains delivery reliability: preserve the support case, bound uncertainty, and escalate once under an explicit policy.

## References

- [Amazon SES event publishing](https://docs.aws.amazon.com/ses/latest/dg/monitor-using-event-publishing.html)
- [Twilio outbound message status tracking](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status)
- [SendGrid Event Webhook](https://www.twilio.com/docs/sendgrid/for-developers/tracking-events/event)
- [Postmark delivery webhook](https://postmarkapp.com/developer/webhooks/delivery-webhook)
- [curl command-line manual](https://curl.se/docs/manpage.html)
- [RFC 7489, DMARC](https://datatracker.ietf.org/doc/html/rfc7489)
