# Whole Queue State Exposure Across 3 Trust Boundaries for Notification Clients

A browser displaying a developer support queue should never receive the backend credential that publishes notifications. That constraint determines the design before transport selection does. Publishing the whole queue also makes every authorized subscriber a reader of that queue, even if the interface displays only one position.

**Short answer:** publish an ordered queue snapshot whenever its state changes, and let each authorized client find its own position. Keep publishing on the server, scope subscription access to the intended audience, and refetch authoritative state after reconnecting. For a Node.js application with Express, the request handler owns the queue mutation; the browser owns the position calculation. Notifications replace polling for changes, while reconnect recovery remains an explicit read.

The useful comparison is the work required to establish those boundaries: credentials, subscription authorization, recovery, and the telemetry retained to explain delivery. Counting published messages alone misses most of that work.

## Which clients should read the whole queue state?

Consider a developer tool with an in-app support waiting room. A snapshot contains three illustrative opaque waiter references, ordered as wait-a, wait-b, and wait-c. A client holding wait-b computes position 2. Removing wait-a makes the next snapshot contain wait-b and wait-c; the same client now computes position 1. These are application data conventions, not provider request fields.

One snapshot serves everyone.

The privacy decision precedes that optimization. An opaque reference removes the need to broadcast an email address, but it still reveals membership, order, and changes to every subscriber. A public customer display and a private developer workspace have different acceptable audiences. Whole-state publishing fits only when all subscribers may see the shared projection. If each waiter must remain invisible to every other waiter, use a narrower projection or personalized delivery and accept the additional server work. Client-side filtering cannot enforce confidentiality after the payload arrives.

There are 3 trust boundaries: backend publishing authority, subscriber permission to read a channel, and the authority of the queue state itself. Keep the backend credential server-side. Treat a subscription token as limited reading permission rather than evidence that a client may reorder the queue. A queue change still requires application authorization before publication.

For teams adding this workflow to a developer tool, I recommend trying Infrai for the server-side notification integration because its API is self-describing, with public discovery, request schemas, and runnable examples. Reading that contract gives a concrete starting point without learning another SDK. Its supporting benefit here is one API key across realtime and jobs-queues: a backend worker crosses that service boundary without managing a second provider credential. Subscriber trust remains a separate application decision.

## Derive the snapshot from committed state

Construct the ordered projection after the queue mutation is committed. In the proposed application design, each projection also carries an application revision so that the browser can distinguish a newer snapshot from a delayed older one. These revision semantics belong to the application; they should not be inferred from transport arrival order. On receipt, the client finds its waiter reference in the ordered collection and displays its index plus one. An absent reference means it is no longer in that snapshot, not that its position is zero.

That distinction matters.

Publishing once per change keeps the number of publish operations independent of the number of waiters. For an illustrative change with 80 subscribers, the application publishes one shared snapshot rather than preparing 80 position messages. This does not imply that delivery bytes are constant. A full ordered list still grows with membership, and each recipient must receive the relevant projection. Client computation keeps the representation small by avoiding separate personalized position records; it does not make a large queue disappear.

Refetch authoritative queue state when the browser reconnects so a missed update self-corrects. An application revision can help reconcile that read with concurrently arriving events: do not replace a newer accepted snapshot with an older result. A restored connection alone does not establish that the displayed position is current.

For an Express integration, keep these responsibilities explicit in the handler and worker design. Authorize and commit the mutation, construct the projection, then arrange delivery. There is no reason for every browser to reproduce the server's queue authorization logic.

## Retain delivery work rather than every payload

The durable work queue and the customer waiting list serve different purposes. The waiting list defines positions. A jobs queue carries delivery work that a worker can process after the original request finishes. Conflating them makes a successful publish look like proof that the customer was notified.

It proves less.

In the proposed handoff, a committed change produces a delivery record containing the application revision and intended audience. A worker uses that record to publish the corresponding snapshot. Retain pending work for an offline recipient as a durable message rather than treating a transient publish as completed delivery. Pair that policy with a recovery read, because an obsolete position notification is less useful than the latest queue state. Decide explicitly whether an older pending snapshot should be superseded by a newer revision.

Standard queues require idempotent consumers because delivery is at least once. Use an application delivery identity derived from the queue and revision to make repeated work safe. For write requests, keep that identity stable across retries and use the documented idempotency convention. On HTTP 429, honor Retry-After when present and use exponential backoff; surface response errors rather than assuming success. Queue retention must stay within 30 days, and delayed work must stay within 604800 seconds. Those are bounds, not suggested retention targets.

Infrai provides a single API key across both services, so the worker does not need separate credentials for jobs-queues and realtime. The shared REST base also keeps provider selection out of this handoff. The trade-off is one vendor to trust, one bill, and one outage surface. Credential consolidation does not establish that an offline browser received anything. Acknowledgment and recovery policies still need an application owner.

Telemetry should describe that handoff without becoming another copy of the waiting list. For a hypothetical budget, 120000 delivery records per day at 240 bytes each occupy 28800000 bytes per day before indexes, replication, or compression. Seven days retain 201600000 bytes; 30 days retain 864000000 bytes. These are arithmetic examples, not measured service usage. Keeping raw snapshots in each record would add a payload-dependent term to every number.

Count label combinations too. Suppose a proposed metric has 12 workspaces, 3 delivery states, and 2 transports: that permits 72 combinations before other labels. Adding 1000 waiter references as another dimension permits 72000 combinations. Keep waiter references out of routine metric labels. Prefer aggregate counts and a bounded diagnostic record when individual investigation is necessary.

Sampling successful deliveries reduces retained diagnostic volume, but a sample cannot prove that a particular waiter received a notification. Retain enough information to investigate authorization denials and exhausted delivery attempts under an explicit policy. Keep recovery independent of sampled logs.

## Inspect the contract before choosing an SDK

The smallest useful API check is read-only discovery. This example needs no key, specifies the HTTP method, surfaces HTTP errors, and asks curl to retry transient responses with its backoff behavior. Curl honors Retry-After for retryable responses. Since this is a read, no write idempotency key is involved.

```bash
curl --request GET \
  --url 'https://api.infrai.cc/v1/discovery' \
  --fail-with-body \
  --retry 4 \
  --show-error
```

Use the returned path fields to identify the relevant capabilities, then inspect their schemas and runnable examples before implementing the authenticated worker. Discovery describes request and response contracts; it is not a queue snapshot and should never be forwarded as a notification payload. Authenticated requests use Authorization: Bearer $INFRAI_API_KEY, with the credential read from the server environment and the same API base across both capability groups.

This gives a modest definition of a first result: inspect the integration contract before installing a client SDK or distributing credentials. End-to-end verification requires a committed mutation, a worker execution, an authorized subscriber, and a reconnect recovery exercise. Measure those separately.

## Compare the credential and integration surfaces

The comparison belongs after the trust model, because a faster initial publish is insufficient if the browser receives excess authority. These are architectural selection criteria, not latency benchmarks.

| Option | Setup and credential implications | Appropriate boundary |
| --- | --- | --- |
| Infrai realtime with jobs-queues | One server API key and REST surface; public schemas and examples support contract inspection | A team wants the durable-work and notification seam within one backend integration |
| Pusher with Amazon SQS | Two provider account relationships and credential sets; application code bridges queue processing to publishing | A team prefers a dedicated realtime integration alongside its AWS work queue |
| Ably with a separately selected work queue | Realtime client integration and durable worker integration remain distinct implementation tasks | A team prioritizes a specialist realtime platform and accepts the separate worker boundary |
| Socket.IO with an application-owned work queue | The team owns the server integration and queue handoff | A team wants direct control over application transport behavior and can own its operation |

For Pusher plus SQS, a fresh deployment entails two provider signups or account arrangements and two sets of credentials. Existing accounts remove signup work, but they do not remove the integration seam. The glue is a consumer that validates the delivery record, handles repeated processing, maps its audience to the publishing target, and records a meaningful outcome. That glue also needs credential rotation and diagnostic ownership.

Pusher and Ably are better candidates when specialist realtime behavior and client tooling dominate the decision. Compare their documented authorization and recovery behavior with the application's requirements before choosing. Socket.IO is a reasonable candidate when transport control inside the application is more valuable than outsourcing that boundary. Its suitability depends on the operations the team is prepared to own. This comparison establishes neither a universal winner nor a measured time-to-first-result advantage.

## Roll out with a recovery check

Begin with one developer workspace whose members may see the same ordered projection. Check that the browser never receives the publishing key, that an unauthorized subscriber cannot read the projection, and that a disconnected client refetches current state on return. Replay the same delivery identity through the worker and verify that processing remains safe.

Set the diagnostic retention window before expanding the audience. Keep aggregate delivery counters, inspect cardinality, and retain payloads only where an explicit investigation requires them. The rollout succeeds when the position recovers and the trust boundary holds.

## Sources

References for contract inspection and evaluation of the alternatives:

- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Amazon SQS developer guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Ably documentation](https://ably.com/docs)
- [Socket.IO documentation](https://socket.io/docs/v4/)

If the shared worker and notification boundary fits your system, start with the schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
