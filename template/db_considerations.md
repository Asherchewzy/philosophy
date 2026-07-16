# Database and Vector Database Design Considerations

Poor storage decisions fail slowly: authorization rules drift, migrations become
irreversible, indexes stop matching the workload, and vector retrieval quality
degrades without a visible error. Use this guide during brainstorming and planning
to make those decisions explicit before choosing a database, ORM, or vector store.

This guide is technology-agnostic. Python examples show interface shapes, not a
required framework. Unchecked prompts are questions to answer, not universal rules.
Recommendations are labelled as:

- **[FACT]** — broadly true across implementations.
- **[HEURISTIC]** — a useful default that should be tested against the workload.
- **[CONTEXT]** — applies only under the stated conditions.

## 1. Begin with the workload and invariants

Do not begin with tables, collections, or vendor features. First define what the
system must preserve and how it will be used.

### Product and domain

- What user actions and business processes need persistence?
- Which terms do domain experts use for those actions and records?
- What is the source of truth for each concept?
- Which module or service owns each decision and write?
- Which invariants must hold after every successful operation?
- Which invalid states should the data model make impossible?
- What may be stale, and for how long?

### Workload

- Expected rows/vectors now, in 12 months, and at the retention limit:
- Read/write ratio and peak requests per second:
- Typical and maximum payload sizes:
- Required p50, p95, and p99 latency:
- Common queries, filters, sorts, joins, and aggregations:
- Batch, streaming, and interactive access patterns:
- Expected burstiness and concurrency:
- Unknown values that require measurement:

**[HEURISTIC]** Design indexes from real access patterns. Indexing every field adds
memory, storage, and write cost while failing to guarantee useful query plans.

### Correctness, security, and lifecycle

- Required consistency: strong, eventual, session, or operation-specific?
- Transaction boundaries and concurrent-write behavior:
- Tenant isolation and authorization rules:
- Encryption, audit, residency, and retention requirements:
- Deletion semantics, including replicas, caches, backups, and vector indexes:
- Recovery point objective (RPO) and recovery time objective (RTO):
- Backup restore test frequency:
- Data classification and fields that must never be embedded:

## 2. Model data around ownership and invariants

### Entities and relationships

- Give stable identities only to things whose identity matters.
- Represent constrained values with explicit types and validation.
- Put each invariant in one authoritative place.
- Decide which relationships require database constraints.
- Record cardinality, optionality, ordering, and delete behavior.
- Distinguish current state from append-only history or audit records.
- Avoid storing the same policy in several schemas or services.

**[HEURISTIC]** Normalize data while writes and invariants dominate. Denormalize a
measured read path when the added synchronization and migration cost is acceptable.

### Identifiers

- Who creates the identifier: client, application, or database?
- Must identifiers be globally unique, sortable, opaque, or human-readable?
- Can an identifier reveal volume, tenancy, or sensitive ordering?
- How are idempotency keys scoped and expired?
- How are external identifiers mapped without becoming primary domain identity?

### Constraints and validation

Use the strongest layer that can enforce a rule for every writer:

1. Database constraints for storage-level facts such as uniqueness, references,
   nullability, and value ranges.
2. Domain types and methods for business transitions and cross-field invariants.
3. Application services for use-case coordination across dependencies.
4. API validation for input shape and useful client feedback.

**[FACT]** API validation alone cannot protect data written by migrations, jobs, or
other services.

## 3. Transactions, concurrency, and distributed writes

- What must commit or roll back as one unit?
- What isolation anomalies would violate the domain?
- Is contention optimistic, pessimistic, or avoided through ownership?
- How are retries bounded, and which operations are idempotent?
- What happens if the process stops between two writes?
- Does a dual write require an outbox, reconciliation job, or redesign?
- What ordering assumptions exist across queues, replicas, or regions?
- How will operators detect and repair partial state?

**[HEURISTIC]** Keep transaction scope aligned with one business operation and as
short as correctness permits. Long transactions hold resources and widen contention.

## 4. Architecture heuristics from DDD, CQRS, and Clean Architecture

The goal is dependency control and readable business behavior, not a prescribed
folder structure.

```mermaid
flowchart LR
    Port["Port: HTTP / job / event"] --> App["Application use case"]
    App --> Domain["Domain rules and invariants"]
    App --> Repo["Repository protocol"]
    Repo --> Adapter["Storage adapter"]
    Adapter --> Store[("DB or VDB")]
```

- **[HEURISTIC] Domain layer:** use when business rules are complex enough to
  benefit from a model that stays valid in memory.
- **[HEURISTIC] Application layer:** coordinate use cases, transactions, and calls
  to external dependencies. Move business scenarios into the domain when this
  layer accumulates policy.
- **[HEURISTIC] Ports and adapters / Clean Architecture:** use small interfaces at
  boundaries when isolating storage or external systems improves testing and change
  safety. Avoid pass-through layers that add vocabulary without hiding knowledge.
- **[HEURISTIC] Repository:** expose domain-oriented operations instead of a generic
  CRUD mirror. Keep transaction and storage mechanics inside the adapter.
- **[CONTEXT] CQRS:** separate commands from queries when different models make each
  side easier to understand or optimize. A command changes state; a query returns
  data without changing domain state.
- **[CONTEXT] Separate read storage:** add only when measured scale, projection, or
  availability needs justify synchronization and eventual-consistency costs.
- **[CONTEXT] Microservices:** do not split a transactional boundary only to make
  modules smaller. Network calls and distributed transactions add failure modes.

Use business language for operations: `schedule_training` and `cancel_training`
usually communicate more policy than `create_training` and `delete_training`.

## 5. Secure repositories by design

Authorization bugs often appear when a broad repository method returns data and
callers are expected to remember a separate permission check.

**[HEURISTIC]** When access depends on the actor, make the actor and scope explicit
in the operation or provide a repository whose construction already fixes that
scope. Prefer an interface that is difficult to call without authorization data.

```python
from __future__ import annotations

from collections.abc import Callable
from dataclasses import dataclass
from typing import Protocol
from uuid import UUID


@dataclass(frozen=True)
class Actor:
    user_id: UUID
    role: str
    tenant_id: UUID


class Document: ...


class DocumentRepository(Protocol):
    def get_visible(self, actor: Actor, document_id: UUID) -> Document | None: ...

    def update_visible(
        self,
        actor: Actor,
        document_id: UUID,
        change: Callable[[Document], Document],
    ) -> None: ...
```

- Scope reads as well as writes.
- Keep actor and tenant types explicit; avoid untyped dictionaries.
- Do not hide required authorization data in ambient thread/task context.
- Use separate, conspicuously named operations for migrations or support roles.
- Never create a fake user to bypass ordinary permissions.
- Apply defense in depth when the database supports row-, collection-, or
  namespace-level policy.
- Test denied access, cross-tenant access, and privileged paths against real storage.

**[CONTEXT]** Authorization does not always belong inside a repository. If a policy
requires several aggregates or external facts, a domain policy or application use
case may own the decision. The repository should still prevent unscoped access from
becoming the convenient default.

## 6. Query and index design

For every high-value query, record:

- Caller and business purpose:
- Predicate, join, sort, aggregation, and result limit:
- Expected selectivity and rows examined:
- Freshness and consistency requirement:
- Peak frequency and latency SLO:
- Proposed indexes and their write/storage cost:
- Query-plan evidence or benchmark:
- Behavior at expected 12-month volume:

**[HEURISTIC]** Treat connection-pool capacity as a bounded queue, not a throughput
control. Oversized pools can move contention into the database and worsen tail
latency.

Measure p95 and p99, not averages alone. Record query plans, lock waits, pool wait
time, rows scanned versus returned, cache behavior, and index size where supported.

## 7. Vector database design

A vector database stores embeddings for similarity retrieval. **Approximate nearest
neighbor (ANN)** indexes trade exact ranking for lower latency or memory use. Retrieval
quality must therefore be evaluated alongside system performance.

### Corpus and identity

- What source records produce vectors, and which store remains authoritative?
- What is the stable ID for the source, document, chunk, and vector?
- Can one source produce several vector types or embedding versions?
- How are updates, deletes, retention, and legal erasure propagated?
- Can the vector index be rebuilt deterministically from source data?
- What content must be excluded before it reaches an embedding provider?

### Embedding contract

- Model/provider and immutable version identifier:
- Dimensions and numeric precision:
- Dense, sparse, or hybrid representation:
- Distance function: cosine, inner product, Euclidean, or another metric:
- Required normalization:
- Input limits and truncation behavior:
- Batch size, rate limits, latency, and embedding cost:
- Re-embedding trigger and compatibility policy:

**[FACT]** Changing the model, dimensions, preprocessing, or distance assumptions can
make old and new vectors incomparable. Store enough provenance to identify every
vector generation.

### Chunking and metadata

- Chunking unit, target size, overlap, and boundary rules:
- Parent/child relationships and source offsets:
- Metadata needed for authorization, tenancy, filtering, citations, and freshness:
- Filter fields, types, cardinality, and combinations:
- Fields returned with results versus fetched from the source of truth:
- Metadata update behavior when content is unchanged:

**[HEURISTIC]** Index metadata used in frequent filters. A vector index alone may not
serve filtered search efficiently; metadata selectivity can change the best search
strategy.

### Retrieval and ranking

- Top-k requested and candidate count before reranking:
- Exact-search baseline:
- ANN family and tunable build/query parameters:
- Required recall@k, precision@k, MRR, nDCG, or task-specific metric:
- p50/p95/p99 latency and concurrency target:
- Memory, storage, build-time, and ingestion budget:
- Hybrid lexical/vector search and score-combination method:
- Reranker model, timeout, and fallback behavior:
- Minimum score policy, including how it was calibrated:

**[HEURISTIC]** Tune ANN parameters using a labelled query set and an exact-search
baseline. Higher recall commonly costs latency, memory, build time, or a combination
of them.

### Multi-tenancy and failure modes

- Namespace, partition, collection, or filter isolation strategy:
- Protection against cross-tenant results:
- Noisy-neighbor and per-tenant quota controls:
- Replication, consistency, and regional placement:
- Behavior while an index is building or rebuilding:
- Backpressure for ingestion and embedding failures:
- Detection and repair of missing, duplicated, or stale vectors:
- Fallback when vector search or the embedding service is unavailable:

## 8. Migrations, backfills, and model changes

Every state-changing rollout needs a forward path, compatibility window, verification,
and recovery path.

1. Define old and new schemas or embedding contracts.
2. Make readers compatible before changing writers when possible.
3. Bound batch size, locks, retries, and load.
4. Make the operation idempotent and resumable.
5. Record progress and failed item IDs.
6. Verify counts, constraints, checksums, retrieval metrics, and application behavior.
7. Keep rollback or roll-forward instructions executable.
8. Remove compatibility code only after the old representation is no longer used.

**[CONTEXT]** Dual writes may support a migration window, but they introduce partial
failure. Prefer a single authoritative write plus change capture, outbox, or replay
when the system already supports one of those mechanisms.

## 9. Testing and verification

Match each risk to the narrowest test that can expose it.

| Layer | Purpose | Typical dependencies |
| --- | --- | --- |
| Domain unit | Invariants and edge cases | None |
| Repository integration | Queries, constraints, transactions, permissions | Real DB/VDB |
| Component | One service through its public port | Real local storage; external services replaced |
| End-to-end | A few critical cross-service contracts | Deployed system |
| Vector offline evaluation | Retrieval/ranking quality | Versioned corpus and labelled queries |
| Load/recovery | Tail latency, contention, failover, restore | Production-like topology and volume |

- Do not unit-test a database driver through mocks.
- Do not make end-to-end tests carry all business edge cases.
- Give parallel integration tests isolated tenants, schemas, IDs, or transactions.
- Wait for readiness conditions; fixed sleeps create slow or flaky tests.
- Test restore procedures, not only backup creation.
- Compare ANN results with exact search on a representative sample.
- Version the VDB evaluation corpus, queries, relevance labels, and embedding model.
- Set regression thresholds before evaluating a new index or embedding model.

## 10. Copyable templates

### A. Database design record

```text
Goal:
Domain language and use cases:
Source of truth and owner:

Invariants:
Consistency and transaction boundaries:
Security and tenant isolation:
Retention, deletion, RPO, and RTO:

Workload:
- Current / 12-month volume:
- Read/write ratio and peak rate:
- Critical queries:
- p95/p99 targets:
- Unknowns to measure:

Candidate designs:
- Option A / trade-offs:
- Option B / trade-offs:

Choice and why:
Rejected complexity:
Migration and rollback:
Verification:
```

### B. Entity or table design

```text
Name and business meaning:
Owner:
Identity and lifecycle:
Fields and constrained types:
Relationships and cardinality:
Database constraints:
Domain invariants:
Authorization rules:
Common access patterns:
Indexes and measured evidence:
Delete and retention behavior:
Expected growth:
```

### C. Repository contract

```text
Aggregate or data owned:
Callers:
Domain-oriented operations:
Actor/tenant scope:
Transaction ownership:
Errors exposed to callers:
Idempotency behavior:
Storage details hidden:
Integration tests:
Privileged operations and safeguards:
```

### D. Vector collection specification

```text
Use case and source of truth:
Document / chunk / vector IDs:
Embedding model, version, dimensions, precision:
Preprocessing and chunking:
Distance function and normalization:
Metadata schema and filter fields:
Tenancy and authorization:

Index:
- Exact or ANN family:
- Build parameters:
- Query parameters:
- Memory/storage/build budget:

Quality and performance:
- Evaluation dataset version:
- recall@k / MRR / nDCG target:
- p95/p99 latency target:
- Exact-search baseline:

Update/delete propagation:
Re-embedding/backfill plan:
Fallback and recovery:
```

### E. Migration or re-embedding plan

```text
Old contract:
New contract:
Compatibility window:
Source of truth:
Batching and rate limits:
Idempotency and resume token:
Progress and error recording:
Reader/writer rollout order:
Verification queries and metrics:
Rollback or roll-forward trigger:
Cleanup conditions:
```

### F. Verification plan

```text
Correctness risks and tests:
Security risks and tests:
Data-quality checks:
Query plans / exact-search baseline:
Load shape and data volume:
p50/p95/p99 latency targets:
Pool, lock, CPU, memory, disk, and cost signals:
Backup/restore or rebuild exercise:
Canary and rollback thresholds:
```

## References

- Three Dots Labs, [How to use basic CQRS in Go](https://threedots.tech/post/basic-cqrs-in-go/)
- Three Dots Labs, [Combining DDD, CQRS, and Clean Architecture in Go](https://threedots.tech/post/ddd-cqrs-clean-architecture-combined/)
- Three Dots Labs, [Microservices test architecture](https://threedots.tech/post/microservices-test-architecture/)
- Three Dots Labs, [Repository secure by design](https://threedots.tech/post/repository-secure-by-design/)
- pgvector, [vector similarity search for Postgres](https://github.com/pgvector/pgvector)
- Qdrant, [Indexing](https://qdrant.tech/documentation/manage-data/indexing/)
