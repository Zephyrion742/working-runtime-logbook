# SMS API Delivery Telemetry: Retaining Webhook and Polling Status for Healthtech Notices

The telemetry bill for a healthtech compliance notice includes stored SMS API status observations from polling or webhook receipt, searchable fields, and the delivery record that must survive an investigation. Consider a hypothetical workload: 20,000 SMS notices daily, 24 retained observations per notice, and 800 bytes per observation. Keeping those observations for 14 days means 5.376 GB of raw data, excluding indexes and replication. Repetition is the dominant term in this storage model. The figures are design assumptions, not measurements or a legal retention schedule.

Short answer: compare webhook and polling delivery status by testing what remains explainable after diagnostic data expires. Preserve the required evidence for every compliance notice; give repeated observations a separate, bounded lifetime. Delivery reliability comes first. A smaller telemetry footprint is useful only if an unresolved notice still has an owner, a deadline, and an honest record of what is known.

For a Node.js app-alert service, the important distinction is the information contract around each observation. A callback supplies an incoming observation; a polling worker requests one. Neither mechanism, by itself, defines what a delivery status proves. Evaluate those definitions before deciding how much data to retain.

## What SMS API delivery status survives a failed reconciliation?

Begin the comparison with a single notice whose outcome remains unknown. Require the integration proposal to explain how an operator will identify it, determine which checks succeeded, and decide what happens next. A stream of payloads does not answer those questions until the application assigns meaning to them.

Define the claim first.

For this proposed design, the durable record links an internal notice reference and notice version to an external message identifier. It also retains the observed state, when the application observed it, and the provenance used to interpret it. Keep the last successful status check separate from the last attempted check. Otherwise, an attempted reconciliation can appear to be fresh evidence even when it produced no usable observation. These are proposed schema requirements; the compliance owner must establish which evidence and retention period the actual notice requires.

The application should distinguish submission acceptance, documented transport delivery, and recipient acknowledgment. Do not translate an API's status into a stronger claim than its documentation supports. In particular, a transport delivery field cannot establish that a patient read a compliance notice unless the documented evidence actually supports that interpretation.

That distinction shapes the comparison. For webhooks, request documentation for event identity, authentication, retry behavior, ordering, and any replay capability. For polling, request the queryable lifetime, query limits, and whether the response describes current state or historical transitions. Leave undocumented capabilities marked as unresolved evaluation questions. A simpler interface can still require substantial application bookkeeping.

## A replay drill determines the retention boundary

Before selecting a diagnostic lifetime, rehearse an investigation with the original response bodies removed. This makes retention a testable operational decision. It also creates a common evaluation method for callback and polling integrations without assuming that they expose equivalent features.

Use the same hypothetical notice in each integration test. Arrange an ordinary state observation, repeat it, then interrupt processing before the evidence write completes. Later, supply an observation that conflicts with the application's current interpretation. The test harness should state the expected durable record at each interruption point, including what remains unknown. These are cases to construct, not claims about a particular provider's behavior.

| Drill condition | Webhook acceptance question | Polling acceptance question |
| --- | --- | --- |
| Repeated observation | Can repeated receipt avoid inventing another transition? | Can an unchanged response update check bookkeeping without inventing another transition? |
| Interrupted evidence write | What permits another processing attempt under the documented receipt contract? | Can the worker resume without losing its unresolved-notice schedule? |
| Missing observation at the notice deadline | Is a documented replay or query path available, or must the notice be escalated? | Can another permitted check resolve the notice within the deadline? |
| Conflicting evidence | Is provenance sufficient to review the interpretation? | Does the available response preserve enough information for review? |

Do not make receipt order the universal conflict rule. Instead, specify which documented evidence supports each state change and retain the mapping version that produced the interpretation. A later software release should not silently change what an older record claims.

Now remove the diagnostic bodies and repeat the investigation. If the team can identify the notice but cannot explain why it was marked delivered, the proposed evidence schema is insufficient. Keeping payloads longer may postpone that discovery; it does not repair the schema.

For the polling side of this drill, the following curl invocation saves a temporary observation. Set the environment variable to the candidate's documented HTTPS status resource and configure its documented authentication separately. The ten-second timeout is a test choice. No API route or response schema is assumed, and command success must not be interpreted as delivered status.

```bash
curl --silent --show-error --fail \
  --proto '=https' \
  --max-time 10 \
  --header 'Accept: application/json' \
  --output status-observation.json \
  "${SMS_STATUS_URL:?Set SMS_STATUS_URL to the documented HTTPS status resource}"
```

A callback-plus-query design is a candidate only where the documented API supports both mechanisms with compatible identifiers and meanings. Otherwise, the recovery action must reflect the available contract. Unknown stays unknown.

This exercise also clarifies the Node.js implementation boundary: receiver or worker, normalization, durable evidence, and operator escalation need distinct responsibilities. Require the receiver's success response to follow the durable acceptance point defined by the implementation. Require the polling worker to preserve its schedule through interruption. Test those boundaries before deployment rather than treating a successful request as proof that the workflow is reliable.

## Count the metric combinations before deployment

The opening workload stores 480,000 observations daily. Suppose a revised, explicitly hypothetical design retains two evidence records per notice at 400 bytes each. Fourteen days would then hold 224 MB of raw evidence. This arithmetic assumes those records satisfy the evidence requirement; it excludes diagnostics and database overhead. Measure actual transition counts and serialized sizes before using it for capacity planning.

The change is retention selection.

Switching transport does not establish the same result. A webhook receiver can retain every repeated body, while a polling worker can retain required transitions and overwrite permitted check bookkeeping. Compare those actual storage policies. Otherwise, an apparent webhook-versus-polling comparison is merely comparing two logging defaults.

Metric labels need their own budget. In the same hypothetical workload, using a unique message identifier as a label introduces 20,000 distinct identifier values daily. For a proposed metric with two channels, four normalized outcomes, and three environments, the bounded combination space is 24. Adding 20,000 distinct message values could expand that space to 480,000 combinations if every combination occurs. Actual populated series depend on the data; the multiplication is a schema review exercise, not a measured series count.

Keep identifiers in the controlled evidence lookup. Aggregate monitoring can instead track unresolved notices, reconciliation failures, and the age of the oldest unresolved notice using bounded dimensions. Operators still need a route from an aggregate alert to the relevant evidence records. Removing high-cardinality labels without providing that lookup merely transfers the work to the incident responder.

Sampling creates a different boundary. In this design, required delivery evidence is retained for every covered notice. Routine diagnostic observations may be sampled under an approved policy, but the resulting sample cannot answer whether an arbitrary notice was delivered. Record the sampling policy and distinguish missing diagnostics from missing evidence.

## Make deletion an explicit acceptance test

Give the proposed retention change a deployment criterion: after diagnostic expiry, an operator must still be able to explain each retained delivery claim and find every overdue unresolved notice. Run that check against repeated observations, unsuccessful reconciliation attempts, and conflicting evidence. Assign the escalation queue to a team before reducing retention.

Deletion has consequences.

One limitation of short diagnostic retention is that, after raw bodies expire, a parser dispute may be impossible to reproduce exactly. Retained provenance and mapping versions can explain the application's decision without preserving every original byte. This trade-off is not suitable for a workflow that requires byte-for-byte replay beyond that window. Such a workflow needs an approved evidence archive that preserves the required bodies; diagnostic sampling cannot satisfy that requirement by chance.

For this healthtech workflow, the deliberate deletion target is full bodies of unchanged observations once the approved evidence and check bookkeeping are durable. Message identifiers also leave aggregate metric labels. The accepted cost is reduced historical debugging detail. The acceptance condition is continued delivery accountability within the notice deadline, with incomplete evidence visible rather than translated into success.

## References

The references below establish adjacent security boundaries, not SMS delivery semantics. The OWASP Forgot Password Cheat Sheet concerns recovery flows; it does not set this notice's audit retention period. RFC 7208 defines SPF for email sender authorization, so it cannot validate an SMS delivery claim. Where email and SMS share a notifications service, keep those scopes separate. Candidate-specific status meanings and retention obligations remain inputs to the acceptance tests above, to be established from the actual API contract and applicable notice policy.

## Further reading

- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- RFC 7208, Sender Policy Framework: https://datatracker.ietf.org/doc/html/rfc7208
