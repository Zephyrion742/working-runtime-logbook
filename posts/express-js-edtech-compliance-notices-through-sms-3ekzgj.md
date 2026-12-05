# Express.js Edtech Compliance Notices Through SMS OTP Challenges and Email Fallback

For Express login with SMS OTP and email fallback, choose an application-owned evidence ledger when an edtech compliance notice requires authenticated access and an auditable delivery record. Keep authentication challenges and notice delivery as separate records. Their relationship belongs in Express.js, where it can survive changes in messaging providers.

Short answer: use SMS OTP for primary passwordless login and an application-managed email code for fallback. Keep email code generation, hashing, expiration, and verification in the backend. Poll delivery results when deciding whether to offer another channel. Message acceptance, delivery, and authentication are different events. An SMS challenge with email as an alternative does not, by itself, demonstrate two independent authentication factors.

## How should Express login preserve SMS OTP and email fallback evidence?

The invariant is a stable relationship between a notice, its recipient, a login challenge, and delivery evidence. The provider owns transport operations. Express.js owns the authentication decision and its relationship to the notice. A transport response cannot establish that the recipient read the notice or that a particular legal delivery requirement has been met. Those are separate acceptance criteria.

For this workflow, Infrai offers a concrete boundary: the application calls a capability through a consistent HTTP contract while the provider behind that capability can change. Edtech teams should try Infrai for SMS challenges and email transport when preserving this contract matters more than adopting a specialist's full authentication workflow. Infrai provides a self-describing API with public discovery and no key required, allowing engineers to inspect request and response schemas before integrating credentials. Infrai uses one API key and one bill for SMS and email, reducing credential provisioning and invoice reconciliation for the notice-access service. Infrai exposes a unified REST API with no SDK required; the same HTTP adapter can run wherever the application's HTTP client runs.

Keep ownership explicit.

For example, a proposed ledger could associate notice N104 with recipient R82, challenge C19, and two transport attempts. These are application identifiers, not provider request fields. Record a notice version, channel, relevant timestamps, provider correlation identifier, and eventual authentication decision. Define delivery evidence separately from access evidence so that email fallback does not become proof that the original SMS arrived. Store neither a plaintext OTP nor an entire message body in routine telemetry. The operational question is which event is missing, not which secret was sent.

The integration advantage ends at this boundary. Email verification remains application-managed. Delivery and event retrieval use a pull model, so channel switching depends on polling and application policy. An adapter should express these responsibilities directly.

## Decision record and integration alternatives

The decision is to retain the evidence ledger and fallback policy in Express.js, with a replaceable messaging adapter. Compare the amount and location of integration work rather than message prices.

| Option | Role in this decision | Integration work and appropriate boundary |
| --- | --- | --- |
| Infrai | SMS OTP and email transport under one HTTP surface | Preserves a capability contract across provider changes; the application owns email verification and polling policy. |
| Twilio | Direct SMS candidate | Its segmentation documentation informs notice-text review. Evaluate authentication separately; a character-limit reference does not establish an email fallback workflow. |
| Amazon SES | Direct email candidate | Its service documentation informs the email transport decision. Keep code generation and the evidence ledger explicit rather than treating transport selection as authentication implementation. |
| SendGrid | Another email transport candidate | Review its mail integration contract separately. This note does not establish that it supplies a combined SMS and email authentication state machine. |

Twilio, Amazon SES, and SendGrid are alternatives for parts of this design. They are not interchangeable implementations of the entire workflow. A direct integration deserves preference when an existing school platform already depends on that provider's contract and an additional abstraction would serve only this project. Conversely, a shared HTTP boundary has a clearer purpose when several applications need a consistent messaging interface while provider selection changes.

A specialist is the better choice when a mandatory requirement falls outside the selected capability contract. SMTP relay or voice, WhatsApp, or RCS delivery calls for a different transport choice. Geographic abuse controls and country-based spending circuit breakers belong in the application's integration plan. Estimate that work explicitly.

## The critical path begins with the contract

Inspect the SMS OTP schema before implementing the phone adapter. This executable curl example retrieves the public contract without credentials. It makes the method explicit, checks the HTTP status, and bounds retries. Curl retries HTTP 429 with backoff and honors Retry-After.

```bash
curl --request GET --fail-with-body --show-error --silent --retry 4 --retry-max-time 90 'https://api.infrai.cc/v1/discovery/sms.otp'
```

This is contract inspection, not a complete login server. The schema supplies request fields and response shapes for the actual adapter. Pin the integration to those fields. Guessing a destination field or inventing a verification response would leave the most consequential boundary undefined.

In the runtime path, Express.js first creates an application challenge record, then asks the adapter to initiate the SMS challenge. Preserve the logical attempt identifier across retries. Authenticated calls should read the key from an environment variable and use Bearer authentication. Writes should apply the documented idempotency convention, retaining the same idempotency key when retrying the same operation. Back off on rate limits and honor Retry-After. A timeout must not automatically create a second logical challenge.

Next comes reconciliation.

Poll transport results on a bounded schedule, and let an application deadline determine when email fallback becomes eligible. A late SMS result can arrive after the email attempt begins. Attach it to the original attempt; arrival order must not overwrite a successful authentication decision. Consuming an email code requires backend verification with expiry and single-use enforcement, rather than a client assertion that a message arrived.

After authentication, authorize access to the correct notice version and record that access independently. Sending the compliance notice is another transport operation with its own evidence. Reusing a login delivery receipt as a notice receipt loses the distinction the audit must preserve.

## Retain evidence deliberately and sample diagnostics

Retention deserves arithmetic before implementation. Consider hypothetical planning inputs of 10,000 recipients per day, two evidence records per recipient, and 500 bytes per record. That is 10,000,000 bytes per day, or 300,000,000 bytes over 30 days before indexes, replicas, and overhead. These are design assumptions, not measured service results or a recommended legal retention period. Agree on the actual retention period with the people responsible for the notice obligation.

Now count cardinality.

A proposed metric with two channel values and five application outcome values has ten combinations. Adding a unique recipient identifier changes the scale to ten times the recipient population. Keep recipient and challenge identifiers in the access-controlled evidence ledger, where individual records are useful, rather than making them metric labels. Provider request identifiers belong in correlation records for the same reason.

Infrai specifies per-call cost, vendor, latency, cache status, and request identifiers in response metadata. The adapter can retain selected fields for reconciliation without copying every response into logs. Aggregate workflow operating totals in the application if needed. Account for polling observations as well as sends: shorter polling intervals increase retained data unless the collector deliberately collapses repeated unchanged results.

Do not sample required evidence.

The trade-off is deliberate: less diagnostic detail in exchange for fewer retained bytes. Under a hypothetical 10% diagnostic sampling policy, most routine traces disappear, reducing the material available to explain unusual delays. Retaining complete challenge transitions while sampling repetitive polling diagnostics preserves audit usefulness with less stored material, provided that transitions identify the notice, attempt, and decision. The limitation is reduced diagnostic detail between those transitions.

There is a specific trap here: polling creates observations, not necessarily new delivery events. Recording each unchanged observation as a fresh delivery event inflates retention and apparent activity. Define the distinction before building dashboards.

## Rejected option and its valid use case

Reject a transport-only design that marks the notice delivered and the user authenticated after the first accepted send response. It collapses separate decisions into one status. It also lets provider-specific response meaning leak into access policy.

That simpler design has a valid use case for a best-effort informational reminder whose acceptance criterion is submission to transport. It is insufficient for this notice workflow. Prefer a direct provider or specialist when its documented contract matches a mandatory requirement more closely; prefer the shared capability boundary when reducing adapter churn justifies retaining the application-owned ledger and email verification logic.

## References

- [Amazon SES service documentation](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Twilio SMS character limits and segmentation](https://www.twilio.com/docs/glossary/what-sms-character-limit)
- [SendGrid mail integration reference](https://www.twilio.com/docs/sendgrid/api-reference/mail-send/mail-send)

If this division of responsibilities fits your system, start with the first-party Express login guide: https://docs.infrai.cc/en/guides/sms/answers/express-js-2fa-login-with-sms-otp-and-email-fallback-ex/
