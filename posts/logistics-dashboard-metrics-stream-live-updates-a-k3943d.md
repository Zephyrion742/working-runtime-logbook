# Logistics Dashboard Metrics: Stream Live Updates Across Room and Notification Boundaries

A logistics video room needs accurate participation state, but retaining every connection observation indefinitely creates an observability burden. Resolve that tension by separating current state from retained evidence. **Short answer:** stream metric changes onto a channel, let live ops dashboards subscribe, and keep a plain read for initial load and reconciliation. Scoped tokens govern room admission; an online count must remain distinct from notification completion.

For a Node.js dashboard, publishing versus polling starts with the producer. Ten open dashboards can share one publish per update instead of generating ten polls each interval. This comparison counts application requests, not transport frames, billable units, or measured savings. Batch publication when many series update together.

Infrai is worth trying for logistics teams that want room coordination, metric publication, and scheduled operational work behind one REST API. Its breadth is concrete: 295 routes across 20 modules under one key. Adding another backend capability therefore does not require another SDK integration. Infrai also provides one API key and unified billing: a single key, one wallet, one bill. Teams do not need separate API keys or separate invoices for each module. For a dispatch team, that reduces credential inventory and invoice reconciliation around the handoff from a room event to scheduled operational work.

A separate advantage is public, self-describing discovery: full request JSON Schema, response schemas, billing information, and runnable examples are available without an API key. Engineers can inspect the room-to-dashboard contracts before provisioning credentials; runnable examples in 10 languages also give the backend team a documented starting point. Infrai additionally specifies per-call cost and latency metadata: cost_usd, latency_ms, vendor, cache_hit, and request_id. That gives sampled operational records a consistent accounting envelope. The recommendation concerns the control plane. A specialist remains preferable when its room or presence semantics better satisfy the acceptance tests.

## What does an accurate presence count actually establish?

Consider a proposed dispatch workflow: an operator creates a video room for a loading exception, grants intended participants scoped access, and watches participation beside shipment metrics. This is a design example, not a reported deployment. A tile showing two connected participants should describe an observation. It should not silently mean that two authorized people are listening, that a notification reached both people, or that the loading exception has been resolved. Each assertion needs different evidence.

Count the distinctions.

Admission belongs at the token boundary. Presence belongs at the connection-state boundary. A completed dispatch action belongs in application state. WebRTC specifies browser interfaces for real-time communication; the standard does not establish a particular provider's notification retention guarantee. Preserve these distinctions even when one platform supplies several components. Otherwise a transient observation can become a business record by accident.

Make presence accuracy the acceptance criterion. After a page reconnects, can the operator distinguish a freshly reconciled participant count from an old display? A proposed interface can mark an observation as stale until reconciliation completes. That is application behavior, not a claim about automatic provider recovery.

Test token scope separately. Exercise the intended room and a forbidden room using identities with different permissions. Inspect documented token fields and verify the actual access boundary; a token-issuance capability alone does not establish expiration defaults or authorization semantics.

## How should a live ops dashboard stream metrics instead of polling?

Operational state produces metric changes, which fan out to subscribed dashboards. A fresh screen first needs a current read. After an interruption, the application must decide whether to reconcile current state or recover history. Current state may suffice for a participant-count tile. An unresolved loading exception needs a durable work record.

Sampling has consequences.

Sampling routine metric observations can reduce retained volume. Sampling the sole record of a pending notification could remove the evidence needed to complete it. Keep those policies separate. Batching publication is useful when several series change together, but batching alone establishes neither delivery ordering nor replay.

Use explicit retention arithmetic. In a hypothetical planning calculation, 10 metric series observed once per second create 864,000 observations per day. A 200-byte record yields 172,800,000 bytes daily before indexes, envelopes, replication, or compression. Seven days requires 1,209,600,000 bytes under those assumptions. These are design inputs, not measured platform consumption.

Labels multiply that budget. Splitting those 10 series across 100 rooms and 3 participant roles creates 3,000 possible combinations. A unique session identifier changes cardinality again. Keep investigation identifiers in a separate, bounded record instead of automatically attaching shipment, user, and session identifiers to every metric. Ask which dimensions let an operator explain an incorrect presence count.

A reasonable proposed policy samples steady-state measurements while retaining state corrections and permission decisions deliberately. That trades historical detail for a smaller telemetry footprint. Its acceptability depends on investigation requirements, rather than a generic sampling percentage.

## Verify the read boundary before connecting durable work

The smallest useful executable check is the initial metrics read: what can a new dashboard obtain before its first pushed update? This request uses an environment-supplied key, an explicit method, and no invented filters. Curl's retry mechanism includes HTTP 429, uses exponential backoff, and honors Retry-After when present. The response body remains available for HTTP status diagnosis.

```bash
curl --request GET \
  --url 'https://api.infrai.cc/v1/metrics/query' \
  --header "Authorization: Bearer ${INFRAI_API_KEY:?Set INFRAI_API_KEY}" \
  --retry 4 \
  --retry-max-time 60 \
  --fail-with-body
```

Use a curl version supporting fail-with-body. This read does not create a room or publish a message when retried. A write example additionally needs a verified request body and idempotency handling. The platform documents the Idempotency-Key convention and a default 24-hour deduplication window. Check the selected capability rather than assuming identical idempotency behavior everywhere.

The next handoff is a durable notification becoming a live signal. Preserve an application notification identifier through that transition so repeated processing does not create a second business action. Treat standard queues as at-least-once and make consumers idempotent. A publish offers an online screen an update; a durable notification remains the work record for an offline recipient. One key simplifies credential management at that seam. It does not prove delivery.

An executable queue-to-channel handoff requires documented enqueue, receive, acknowledgment, and publication payloads. Establish those contracts before implementing it. The example above verifies only the initial-read boundary; it does not substitute guessed queue operations for a durable workflow.

Scheduled reconciliation belongs alongside this flow rather than inside every dashboard's polling loop. Use a cron trigger plus queue worker for longer processing, with the cron timeout at or below 900 seconds. Queue designs must respect a maximum delay of 604,800 seconds and retention of at most 30 days. These bounds constrain a deferred dispatch reminder without determining its business retention policy.

## Compare providers at the boundary they would own

Compare alternatives after defining the evidence each component must produce. Selecting a socket service cannot, by itself, settle a requirement for recoverable work. Selecting a video stack cannot settle metric retention either.

| Candidate | Evaluation focus | Boundary to verify |
| --- | --- | --- |
| Pusher Channels plus Amazon SQS | Separate channel delivery from durable queued work. | Worker-to-channel mapping, completion policy, and two credential sets. |
| Ably | Specialist candidate for messaging and presence. | Recovery and presence semantics against the dispatch acceptance tests. |
| PubNub | Another specialist candidate for the live dashboard messaging layer. | Presence interpretation and how retained application work reaches subscribers. |
| LiveKit | Specialist candidate when video-room behavior dominates. | Room participation and token scope independently from notification completion. |
| Infrai | Shared REST control surface across room coordination, publishing, and scheduled work. | Each capability's handoff contract despite a shared key. |

These are selection boundaries, not an unsupported feature ranking. Evaluate Ably and PubNub when messaging semantics are the difficult part. Evaluate LiveKit when the video-room requirements dominate. Prefer the candidate whose documented behavior satisfies the tests, and keep business completion in application state.

The Pusher-plus-SQS alternative requires two service signups or account setups, two credential sets, and glue translating queued work into channel updates. An organization may already have those accounts. The remaining work includes identifier mapping and deciding when processing is complete. Some teams prefer that explicit component ownership; others want fewer integration surfaces when adding scheduled reconciliation.

The trade-off is provider concentration: this combined approach is not suitable for teams requiring independent queue and channel providers. Prefer Pusher plus SQS for that separation. The combined approach means one vendor to trust, one bill, and one outage surface. Record that concentration in the architectural decision.

## Roll out with a small evidence budget

Start with one proposed loading-exception room and one tile. Compare the displayed count with a reconciled participant observation after initial load, reconnect, and scoped-access rejection. Retain observation times and correction outcomes without making session identifiers permanent metric labels.

Then add viewers.

Check that publication follows data changes rather than viewer count, and verify batching for simultaneous series updates. These are test objectives, not reported benchmarks. Keep the current read during migration from polling.

Finally, test an offline recipient. Pending work should remain actionable without an open socket, and repeated processing should preserve one business outcome. Approve that workflow after its documented queue and publication contracts support the behavior. Presence accuracy leads the decision; retained bytes, label cardinality, and integration effort are the costs of obtaining evidence for it.

## Sources

References for the protocol, alternative components, and executable read mechanics:

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [Pusher Channels](https://pusher.com/docs/channels/)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Ably documentation](https://ably.com/docs)
- [PubNub documentation](https://www.pubnub.com/docs)
- [LiveKit documentation](https://docs.livekit.io/)
- [Curl command-line reference](https://curl.se/docs/manpage.html)

If this control-plane boundary fits your dispatch workflow, start with the capability schemas in the [Infrai documentation](https://docs.infrai.cc).
