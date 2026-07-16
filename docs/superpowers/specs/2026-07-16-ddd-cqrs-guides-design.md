# DDD, CQRS, and Clean Architecture Guides Design

## Goal

Create three concise, standalone Markdown guides for junior engineers who need
practical structure before learning the formal pattern vocabulary:

- `guides/domain_driven_design.md`
- `guides/cqrs.md`
- `guides/ddd_cqrs_clean_architecture.md`

The guides will explain how growing codebases lose clear ownership of business
rules and how DDD, CQRS, and Clean Architecture address different parts of that
problem. They will remain stack-neutral; short pseudocode and directory examples
will communicate structure without prescribing a framework.

## Shared writing approach

Each guide will:

- open with the maintenance failure the pattern addresses;
- define new terms before using them;
- use an online bookstore as the primary running example;
- use a document/RAG application as a secondary mapping where useful;
- distinguish broadly applicable guidance from context-dependent choices;
- include at least one concrete before/after example or flow diagram;
- explain when the pattern is unnecessary or commonly over-applied;
- end with a small adoption checklist; and
- link related guides without requiring readers to read them in order.

The prose will favor practical rules over pattern history. Advanced concepts such
as aggregates, event sourcing, separate read databases, and microservices will be
introduced only to correct common misconceptions or mark an optional next step.

## Guide 1: Domain-Driven Design

`guides/domain_driven_design.md` will explain DDD as organizing code and language
around the business domain rather than frameworks or storage technologies.

Sections will cover:

1. the failure mode of technology-centered folders as a system grows;
2. domain concepts and business language;
3. feature-oriented boundaries such as `books`, `orders`, `reviews`, and
   `inventory`;
4. thin delivery adapters, application services, domain behavior, and
   repositories;
5. a bookstore purchase flow and a document-ingestion mapping;
6. entities, value objects, and aggregates as optional tools for complex rules;
7. common mistakes, including anemic folder reshuffling and generic repositories;
8. a gradual adoption checklist.

## Guide 2: CQRS

`guides/cqrs.md` will define CQRS as separating operations that change state from
operations that return data. It will not equate CQRS with event sourcing, message
buses, microservices, or two databases.

Sections will cover:

1. why one service model becomes awkward when read and write workflows differ;
2. command and query definitions;
3. bookstore command and query examples;
4. document ingestion versus semantic search;
5. separate handlers and models while retaining one process and one database;
6. optional evolution toward asynchronous commands or read projections;
7. consistency, duplication, and operational costs of separate read storage;
8. cases where plain CRUD is clearer;
9. a gradual adoption checklist.

## Guide 3: How the patterns work together

`guides/ddd_cqrs_clean_architecture.md` will explain the pragmatic Three Dots Labs
interpretation while translating its Go examples into stack-neutral bookstore and
RAG examples.

The central model is:

```mermaid
flowchart LR
    Port[HTTP, job, or event adapter] --> Command[Command handler]
    Port --> Query[Query handler]
    Command --> Domain[Domain model]
    Command --> Repository[Repository interface]
    Adapter[Database adapter] -. implements .-> Repository
    Query --> ReadModel[Read model interface]
    ReadAdapter[Read adapter] -. implements .-> ReadModel
    Adapter --> Store[(Database)]
    ReadAdapter --> Store
```

The guide will assign one responsibility to each pattern:

- DDD expresses business language, behavior, and invariants in the domain model.
- CQRS gives each application use case a focused command or query handler.
- Clean Architecture controls dependency direction so business code does not
  depend on HTTP, database, or vendor details.

It will explain that commands normally coordinate domain behavior and persistence,
while queries may bypass the domain model and return purpose-built data. Both may
use the same database. Separate query storage is a later optimization whose
synchronization and eventual-consistency costs require evidence.

The guide will use `template/db_considerations.md` as the local reference for
ownership, invariants, repositories, authorization boundaries, and database
trade-offs. It will cite the original Three Dots Labs articles for DDD Lite, basic
CQRS, Clean Architecture, and their combined example.

## Correctness and review

The documentation will be checked for:

- valid Markdown headings, lists, code fences, Mermaid syntax, and local links;
- consistent terminology across all three files;
- no implication that folder structure alone implements DDD;
- no implication that CQRS requires separate databases or event sourcing;
- dependency arrows that point from adapters toward application/domain
  abstractions, not the reverse;
- examples in which business rules stay out of HTTP and storage adapters;
- citations placed beside claims derived from Three Dots Labs; and
- no changes to unrelated existing files.

## Acceptance criteria

The work is complete when all three files exist, can be read independently, use
the approved examples, agree on pattern boundaries, and pass the documentation
checks above. No application code, framework setup, or database changes are in
scope.
