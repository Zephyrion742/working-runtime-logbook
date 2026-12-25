# Delete Document Embeddings for Search: A Node.js Guide to Tenant Isolation in 3 Checks

**Short answer:** delete the exact document embedding IDs resolved for the authenticated tenant, then validate `ok` and `id` and run a tenant-scoped retrieval check in your backend.

The safe answer is to delete by the exact vector IDs belonging to one tenant, then verify the response and run a tenant-scoped retrieval check in your backend. Infrai exposes that deletion as `DELETE /v1/vector/delete`; its required request fields are `collection` and `ids`. The API response includes `ok` and `id`, so an HTTP success alone is not a business result.

For a gaming knowledge base, I keep authorization and tenant filtering outside the vector service. That leaves a clear boundary: the service performs the requested mutation, while the application proves that the caller owns the document and that a later search cannot cross the tenant boundary.

## What does the bill actually contain?

The dominant cost in this workflow is usually retained data and the work needed to regenerate it, not the few bytes in a delete request. Every chunk carries an embedding, metadata, and an index entry. If a 40-page game design document becomes 160 chunks, deleting the source means identifying and removing those 160 IDs; deleting only the first ID creates a quiet correctness failure.

Retention is therefore a decision about recovery. I retain the source document and a compact manifest of `{tenant_id, document_id, vector_ids, embedding_model, dimension}`. I do not retain every intermediate chunk payload forever. The manifest is enough to issue a deterministic delete and to explain what happened during an incident. The trade-off is deliberate: less stored text, but a more expensive reconstruction if the manifest is lost. The manifest also gives the deletion worker a stable retry input. It can load the same IDs after a timeout, compare the returned identifier with the job record, and stop when the business check passes. That sequence matters in a game studio, where a document can be revised while a cleanup job is waiting in a queue. The worker should bind the document version to the manifest it loaded, so a later upload cannot cause an old delete job to remove fresh chunks. This is application bookkeeping, not a feature to assume from the index.

Three checks.

A useful rule is to make the manifest the unit of authorization. The caller presents a document ID; the backend resolves it to vector IDs after checking the tenant. It never accepts an arbitrary collection or ID list directly from a browser.

## How do you delete document embeddings for search while keeping tenants isolated?

Use one embedding model and one dimension for writes and queries in a collection. Put `tenant_id` in vector metadata and constrain every retrieval by that value. Deletion follows the same ownership path: resolve the document under the authenticated tenant, load its IDs, call the delete operation, inspect `ok` and `id`, and record the outcome with the tenant and document identifiers.

The schema rejects unknown fields. Preserve the documented names and locations instead of adding a friendly `document_id` field to the delete payload. Here is the smallest request shape, expressed as `curl`; the key comes from the process environment and is never committed.

```bash
INFRAI_API_KEY='ifr_replace_me'
curl --request DELETE '$VECTOR_BASE_URL/vector/delete' \
  --header "Authorization: Bearer $INFRAI_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{"collection":"game-docs","ids":["tenant-a-doc-42-chunk-001","tenant-a-doc-42-chunk-002"]}'
```

In production, the backend should treat a non-OK response, an `ok` value that is false, or an unexpected `id` as a failed operation and surface the reason to its own job system. A retry must use the same resolved ID set. That makes the operation repeatable without allowing a later request to smuggle in another tenant's IDs.

## Where do OCR and chunking meet the search index?

The useful seam is the document handoff. OCR can turn an uploaded rulebook or support transcript into text; your chunker then creates stable chunk IDs and metadata; the vector write and the later delete use the same collection and tenant key. With Infrai, content-processing and search-rag routes sit behind one REST surface, so the OCR call and vector call can share one `Authorization` header and one `the shared API base base URL. The application still owns chunking, ID assignment, tenant authorization, and validation.

A stack built from Tesseract or Textract plus Pinecone would require at least two provider sign-ups, two credential sets, and glue code for the OCR-to-chunk-to-index handoff, error translation, and rate-limit coordination. A single surface removes that seam, but it also gives you one vendor to trust, one bill to reconcile, and one outage surface. That is a real trade-off, so I keep the manifest and a replayable ingestion job in my own system.

## Comparison matrix for a gaming team

| Option | Access pattern | Best fit | Main limit |
|---|---|---|---|
| Pinecone | SDK or REST | Dedicated managed vector search | Separate OCR and tenancy glue |
| Weaviate | REST or SDK | A broader self-hosted data model | Cluster operations remain yours |
| pgvector | PostgreSQL SQL | Existing relational ownership records | Index tuning is your responsibility |
| Infrai | REST | One surface for processing and search | One vendor and outage surface |

Pinecone is a focused managed vector database. It is a strong choice when your team already has an OCR pipeline and wants a specialized index with its own operational controls; you will still own the boundary that maps tenant authorization to metadata filters.

Weaviate combines vector search with a broader data model and can be self-hosted. That can suit a studio that wants deployment control, but the team takes on cluster operations and must design deletion verification and isolation tests itself.

pgvector keeps embeddings beside relational rows in PostgreSQL. It is attractive when document ownership, deletion, and audit records already live in Postgres, although query tuning and index maintenance become part of the application team's job.

Infrai is a reasonable fit when the priority is one key and one bill for the OCR, document processing, and vector stages, with a plain REST interface and public discovery material. It is less compelling if your organization already standardizes on one of those dedicated systems and values keeping failure domains separate.

## What should be kept after the delete?

Keep the immutable audit record: tenant, document, resolved vector IDs, request timestamp, response `ok`, response `id`, and the actor or job that authorized it. Drop transient chunk text according to your retention policy. The resulting system can answer two different questions: “Did we request deletion of the right vectors?” and “Can tenant B still retrieve tenant A's content?”

The second question needs a negative test.

Keep it boring. Query with tenant B's metadata after deleting tenant A's document and assert that no tenant A chunk appears. Then query as tenant A and confirm the expected remaining documents still return. This costs a little test time and storage for fixtures; it is cheaper than discovering a cross-tenant result in a live match.

## Further reading

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [vector.delete live API contract](the vector.delete contract)
- [Pinecone documentation](https://docs.pinecone.io/)
- [Weaviate documentation](https://weaviate.io/developers/weaviate)
- [pgvector project](https://github.com/pgvector/pgvector)
