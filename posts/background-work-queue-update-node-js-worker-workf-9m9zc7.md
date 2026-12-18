# Background Work Queue Update: Node.js Worker Workflow Reliability Explained

Short answer: update a background queue by writing the business change and a durable delivery intent in one database transaction. Let a separate worker publish intent IDs, accept duplicate wake-ups, and make the receiver call idempotent with a stable key. A queue acknowledgement records that the worker saved its handoff; it cannot prove that a remote resident notification happened.

For a property-management shipment update, this boundary is the useful design decision. The queue wakes work. The application database records what must happen. Recovery then becomes a replay problem with explicit evidence instead of a guessing game after a crash.

## What must remain true after a worker dies?

Start with an invariant, not a scheduler setting: every committed shipment event has either a durable delivery intent for each selected subscriber or a recorded policy decision explaining why that intent is absent. The worker may die before acknowledgement, after publication, or while a receiver is processing a request. None of those failures should erase the intent.

The transaction updates the shipment row and inserts its fanout records together. Each record contains the property, shipment, source event version, recipient, and notification kind. A uniqueness constraint on that business identity turns redelivery of the parent queue message into a repeatable transaction. The second execution finds the same intent rather than creating a second resident notification.

This is a deliberate reliability trade. The database transaction is local and testable; the remote delivery remains a separate effect. Holding the transaction open during an HTTP request would consume local resources without making the receiver part of the transaction. A cron entry can trigger a sweep, but the crontab specification does not provide this atomicity or a delivery ledger.

The audience also needs a contract. Capture a subscriber snapshot for a shipment fanout, or recheck eligibility at send time. A snapshot gives a stable set for replay; a live check can honor a later opt-out but may skip someone who was in the original set. Record the choice with the intent so an operator can explain an apparent omission.

## How should a background worker update its work queue safely?

Use the queue as a notification channel for committed intent IDs. A dispatcher reads ready intents and publishes a small message, then records publication progress. If it crashes between those operations, the same ID can be published twice. The consumer therefore needs at-least-once-safe behavior: claim an intent with a lease or conditional state transition, perform the remote call, and commit the result only if its claim is still current.

Publication state and delivery state are different facts.

“Published” means another worker was told to look. “Completed” means the receiver returned an outcome that matches the contract. Keep states such as ready, leased, retryable, completed, and investigation-required distinct. Lease expiry allows another worker to recover; it does not cancel an HTTP request already in flight, so a late first worker must not overwrite a newer result.

The receiver boundary is where many queue updates become ambiguous. A timeout may follow a receiver commit. Retrying a POST can therefore repeat the effect; HTTP does not make POST idempotent merely because a client retries it. Agree on a stable idempotency key, its scope, the request-body matching rule, and how long the receiver retains the key. If that agreement is unavailable, classify the outcome as uncertain and reconcile using the receiver's evidence rather than labeling it a confirmed failure.

Commit intent first. Resolve transport evidence later.

## Can an old worker and a new worker share the queue?

Migration is part of reliability.

Queue messages should carry identifiers that both versions understand while records are being upgraded. Add new columns or states before deploying code that requires them, and keep the old reader able to ignore fields it does not use. Drain or expire leases intentionally; an abandoned lease is a recovery input, not proof that the work was completed.

For a staged Node.js deployment, make the durable intent schema the compatibility boundary. Version the payload when its meaning changes, preserve the original event version, and write a replay command that accepts an intent ID rather than reconstructing a shipment from mutable current data. That command should be safe to run twice and should emit the same stable idempotency key.

The smallest useful fixture exposes the receiver contract explicitly. These curl requests are illustrative: the local service must implement the path, header semantics, and durable key-to-body matching before they have operational meaning.

```bash
curl --fail-with-body --silent --show-error \
  --request POST \
  'http://localhost:8080/deliveries' \
  --header 'Content-Type: application/json' \
  --header 'Idempotency-Key: property-17:shipment-42:event-6:resident-83' \
  --data '{"property_id":"property-17","shipment_id":"shipment-42","event_id":"event-6","recipient_id":"resident-83","status":"arrived"}'

curl --fail-with-body --silent --show-error \
  --request POST \
  'http://localhost:8080/deliveries' \
  --header 'Content-Type: application/json' \
  --header 'Idempotency-Key: property-17:shipment-42:event-6:resident-83' \
  --data '{"property_id":"property-17","shipment_id":"shipment-42","event_id":"event-6","recipient_id":"resident-83","status":"arrived"}'
```

The two calls represent one intended effect.

Matching repeats should return a consistent result; reusing the key with a different body should be a contract error. Test the crash windows directly: stop a worker after the transaction commits but before acknowledgement, after publication but before publication progress is saved, and after the receiver commits but before local success is recorded. Recovery should leave one durable intent and one receiver effect, with ambiguity visible when the receiver cannot prove either outcome. Extend the same test across a deployment: leave a claimed intent with the old worker, let its lease expire, and allow the new worker to claim it. Then release the delayed old request. Verify both the receiver's duplicate suppression and the database's protection against a stale result. These are separate guarantees; passing one test does not establish the other.

## What evidence should the scheduler retain?

Reliability still has a storage budget. Count the dominant multiplier before selecting retention. Suppose a property platform processes 10,000 shipment updates per day and each update targets 80 subscribers. That is 800,000 delivery intents before retries. If one diagnostic attempt is 600 bytes, retaining one attempt per intent produces 480 MB per day, or 6.72 GB over 14 days, before indexes and replicas. These are planning assumptions, not measured traffic or a service quote.

Keep authoritative intent and outcome records until their recovery window closes. Detailed request bodies and traces can have a shorter diagnostic window, subject to privacy requirements. Sampling 1% of 800,000 successful first attempts retains 8,000 records, or 4.8 MB per day before overhead. Sampling reduces diagnostic storage; it does not reduce the number of deliveries or permit sampling away completion evidence.

Cardinality deserves the same discipline.

A metric label containing a delivery ID creates a new series for every recipient. Use bounded labels such as operation, outcome, and a controlled attempt bucket. Put the high-cardinality ID in the ledger or a selectively retained trace. The observability bill is a design constraint: keep fewer labels on purpose and accept that an unsampled successful request may have no detailed trace after its diagnostic window.

Choose the sweep interval from the delivery-latency objective. A five-minute sweep bounds one recovery path differently from a one-hour sweep, but neither interval proves completion. Measure the age of the oldest ready intent, retry delay, lease expiry, and the count of investigation-required outcomes. Those measures expose whether scheduling, storage, or the receiver contract is the limiting factor.

This design is not suitable for disposable updates whose loss is explicitly acceptable: the limitation is the durable write, dispatcher, and reconciliation overhead required for each intended effect. A transient queue can serve that weaker delivery contract. For shipment notifications that require recovery evidence, accept the extra operational work and define who owns uncertain outcomes.

Stop retaining exhaustive success traces after the diagnostic window closes. Preserve the compact delivery identity and outcome for the supported replay horizon. When an investigation arrives later, that choice costs transport-level detail: the ledger can establish the recorded result, but it cannot reconstruct an unsampled request's path.

## References

- HTTP Semantics, idempotent methods and request semantics: https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2
- crontab(5), Linux manual page: https://man7.org/linux/man-pages/man5/crontab.5.html
- Transactional outbox pattern: https://microservices.io/patterns/data/transactional-outbox.html
- Prometheus instrumentation guidance on label cardinality: https://prometheus.io/docs/practices/instrumentation/#do-not-overuse-labels

## Further reading

- https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2
- https://man7.org/linux/man-pages/man5/crontab.5.html
- https://microservices.io/patterns/data/transactional-outbox.html
- https://prometheus.io/docs/practices/instrumentation/#do-not-overuse-labels
