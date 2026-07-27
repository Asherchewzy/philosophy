# Span Taxonomy Reference

Consistent span naming patterns by boundary type.
Goals: stable names, low-cardinality, predictable nesting.

---

## Core Naming Rules

1. **Span names must be low-cardinality**

   - No IDs, raw SQL, prompt text, or user input
   - Use route templates, not actual paths

2. **Use consistent patterns**

   - `HTTP {method} {route}` for HTTP
   - `DB {operation}` for database
   - `{domain}.{operation}` for internal

3. **Names should be grep-able**
   - Easy to search in trace UI
   - Consistent prefix by boundary type

---

## Ingress (HTTP Server)

### Pattern

```
HTTP {method} {http.route}
```

### Examples

| Span Name                        | Notes                     |
| -------------------------------- | ------------------------- |
| `HTTP GET /v1/orders/{order_id}` | ✅ Templated route        |
| `HTTP POST /v1/translations`     | ✅ Resource endpoint      |
| `HTTP GET /v1/users/12345`       | ❌ ID in name (high-card) |
| `HTTP GET /health`               | ✅ Health check           |

### Key Attributes

- `http.request.method`
- `http.route` (templated, mandatory)
- `http.response.status_code`

---

## Domain / Internal Operations

### Pattern

```
{domain}.{operation}
```

### Examples

| Span Name                      | Use Case             |
| ------------------------------ | -------------------- |
| `orders.create`                | Creating a new order |
| `orders.validate`              | Validation logic     |
| `auth.verify_token`            | Token verification   |
| `auth.check_permissions`       | Authorization check  |
| `pricing.compute_quote`        | Business logic       |
| `translation.extract_segments` | Domain operation     |
| `translation.merge_results`    | Aggregation step     |

### Guidelines

- Keep domain names bounded (match your service boundaries)
- Use verbs that describe the operation
- Avoid including IDs or dynamic data

---

## HTTP Client (Outbound)

### Pattern

```
HTTP {method}
```

Or with stable route (if available):

```
HTTP {method} {templated_route}
```

### Examples

| Span Name                                    | Notes                                  |
| -------------------------------------------- | -------------------------------------- |
| `HTTP POST`                                  | ✅ Simple, with peer.service attribute |
| `HTTP GET /api/v1/users/{id}`                | ✅ If route is templated               |
| `HTTP GET https://api.example.com/users/123` | ❌ Full URL (high-card)                |

### Key Attributes

- `http.request.method`
- `peer.service` (logical dependency name)
- `http.response.status_code`
- `server.address` (careful with cardinality)

---

## Database

### Pattern (Minimum)

```
DB {db.operation}
```

### Pattern (With Table - if bounded)

```
DB {db.operation} {table}
```

### Examples

| Span Name                          | Notes             |
| ---------------------------------- | ----------------- |
| `DB SELECT`                        | ✅ Minimum viable |
| `DB SELECT orders`                 | ✅ Table included |
| `DB INSERT translations`           | ✅ Table included |
| `DB UPDATE`                        | ✅ Generic update |
| `DB SELECT * FROM orders WHERE...` | ❌ Query in name  |

### Key Attributes

- `db.system` (postgresql, mysql, etc.)
- `db.operation` (SELECT, INSERT, UPDATE, DELETE)
- `db.name` (database name)
- `peer.service` (logical DB cluster name)

### Query Grouping

For analytics, use stable query fingerprints:

```python
# Good - attribute for query pattern
span.set_attribute("db.query.fingerprint", "SELECT_orders_by_user")

# Bad - raw query
span.set_attribute("db.statement", raw_sql)  # Only on errors
```

---

## Cache (Redis / Memcached)

### Pattern

```
cache.{operation}
```

### Examples

| Span Name        | Use Case             |
| ---------------- | -------------------- |
| `cache.get`      | Single key lookup    |
| `cache.mget`     | Multi-key lookup     |
| `cache.set`      | Single key write     |
| `cache.mset`     | Multi-key write      |
| `cache.delete`   | Key deletion         |
| `cache.eval`     | Lua script execution |
| `cache.pipeline` | Pipelined commands   |

### Key Attributes

- `db.system` (redis, memcached)
- `db.operation` (GET, SET, MGET, etc.)
- `cache.hit` (boolean)
- `cache.namespace` (bounded prefix)
- `peer.service` (cache cluster name)

---

## Queues / Messaging

### Pattern (Producer)

```
messaging.send {destination}
```

### Pattern (Consumer)

```
messaging.process {destination}
```

### Examples

| Span Name                               | Use Case                    |
| --------------------------------------- | --------------------------- |
| `messaging.send orders`                 | Publishing to orders topic  |
| `messaging.process orders`              | Consuming from orders topic |
| `messaging.send translation.extract`    | Task queue publish          |
| `messaging.process translation.extract` | Task queue consume          |

### Key Attributes

- `messaging.system` (rabbitmq, kafka, sqs)
- `messaging.destination.name` (topic/queue)
- `messaging.operation` (send, receive, process)
- `peer.service` (broker name)

---

## Background Jobs

### Pattern

```
job.run {job_name}
```

Or more specific:

```
job.{operation} {job_name}
```

### Examples

| Span Name                      | Use Case      |
| ------------------------------ | ------------- |
| `job.run daily_cleanup`        | Scheduled job |
| `job.run translation_worker`   | Worker job    |
| `job.retry translation_worker` | Retry attempt |
| `job.process batch_123`        | ❌ ID in name |

### Key Attributes

- `job.name` (stable job identifier)
- `job.type` (scheduled, triggered, worker)
- `job.attempt` (retry count)

---

## LLM / GenAI

### Pattern

```
genai.{operation}
```

### Examples

| Span Name           | Use Case                         |
| ------------------- | -------------------------------- |
| `genai.chat`        | Chat completion                  |
| `genai.embeddings`  | Embedding generation             |
| `genai.rerank`      | Reranking operation              |
| `genai.tool_call`   | Function/tool calling            |
| `genai.moderation`  | Content moderation               |
| `genai.chat gpt-4o` | ❌ Model in name (use attribute) |

### Key Attributes

- `genai.operation.name` (chat, embeddings, etc.)
- `genai.model` (model identifier)
- `genai.prompt.template_id` (stable template ID)
- `genai.usage.input_tokens`
- `genai.usage.output_tokens`

---

## Resilience Patterns

### Retries, Timeouts, Circuit Breakers

Prefer **span events** over separate spans for resilience:

```python
# Events (preferred)
span.add_event("retry.attempt", {"attempt": 2, "delay_ms": 100})
span.add_event("timeout", {"timeout_ms": 5000})
span.add_event("circuit.open", {"failures": 5})
```

If using spans:

| Span Name                  | Use Case              |
| -------------------------- | --------------------- |
| `resilience.retry`         | Retry wrapper         |
| `resilience.backoff_sleep` | Backoff delay         |
| `resilience.circuit_check` | Circuit breaker check |

### Key Attributes (on parent span)

- `retry.count` (number of attempts)
- `retry.max_attempts`
- `timeout.ms` (configured timeout)
- `circuit.state` (open, closed, half-open)

---

## Anti-Patterns to Avoid

| Bad Pattern                              | Problem         | Fix                                   |
| ---------------------------------------- | --------------- | ------------------------------------- |
| `HTTP GET /users/12345`                  | ID in span name | Use `HTTP GET /users/{id}`            |
| `DB SELECT * FROM orders WHERE id = 123` | Query in name   | Use `DB SELECT orders`                |
| `cache.get user:12345`                   | Key in name     | Use `cache.get` + namespace attribute |
| `genai.chat "Translate this..."`         | Prompt in name  | Use `genai.chat` + template_id        |
| `process_order_12345`                    | ID in name      | Use `orders.process`                  |
| `call_payment_api`                       | Vague name      | Use `HTTP POST` + peer.service        |

---

## Span Hierarchy Example

```
HTTP POST /v1/translations
├── translation.validate_request
├── auth.verify_token
├── DB SELECT translations
├── messaging.send translation.extract
│   └── (async) messaging.process translation.extract
│       ├── translation.extract_segments
│       ├── genai.chat (×N segments)
│       │   └── [retry.attempt events if retried]
│       ├── cache.mget
│       ├── cache.mset
│       └── DB INSERT tasks
└── HTTP 202 response
```

**Key insight:** Parent span duration includes child spans. Use this for latency breakdown analysis.
