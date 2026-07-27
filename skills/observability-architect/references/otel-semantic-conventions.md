# OpenTelemetry Semantic Conventions Reference

Canonical attributes by boundary, following OTel semantic conventions.
Use stable attribute naming. Never explode cardinality.

---

## Resource Attributes (Identify the Emitter)

| Attribute                 | Required         | Description                 |
| ------------------------- | ---------------- | --------------------------- |
| `service.name`            | **Mandatory**    | Logical name of the service |
| `service.version`         | Recommended      | Git SHA or build ID         |
| `service.instance.id`     | Recommended      | Unique instance identifier  |
| `deployment.environment`  | Recommended      | prod / stage / dev          |
| `cloud.region`            | If applicable    | AWS/GCP/Azure region        |
| `cloud.availability_zone` | If applicable    | AZ within region            |
| `k8s.namespace.name`      | If k8s           | Kubernetes namespace        |
| `k8s.pod.name`            | If k8s           | Pod name                    |
| `k8s.node.name`           | If k8s           | Node name                   |
| `container.id`            | If containerized | Container ID                |

---

## HTTP Server (FastAPI, Express, etc.)

| Attribute                   | Cardinality         | Notes                            |
| --------------------------- | ------------------- | -------------------------------- |
| `http.request.method`       | Low                 | GET, POST, PUT, DELETE, etc.     |
| `http.route`                | **Low (templated)** | `/users/{id}` NOT `/users/12345` |
| `http.response.status_code` | Low                 | 200, 404, 500, etc.              |
| `url.scheme`                | Low                 | http / https                     |
| `server.address`            | Low                 | Server hostname                  |
| `server.port`               | Low                 | Server port                      |
| `network.protocol.name`     | Low                 | http                             |
| `network.protocol.version`  | Low                 | 1.1, 2.0                         |

### Cardinality Warning

**NEVER use as attributes:**

- Full URL path with IDs
- Query parameters
- Request body content
- User identifiers on metrics

---

## HTTP/gRPC Client (Outbound Calls)

| Attribute                   | Cardinality     | Notes                                           |
| --------------------------- | --------------- | ----------------------------------------------- |
| `http.request.method`       | Low             | GET, POST, etc.                                 |
| `http.response.status_code` | Low             | Response status                                 |
| `server.address`            | Low             | Dependency host (be careful with dynamic hosts) |
| `peer.service`              | **Recommended** | Logical dependency name (e.g., `payment-api`)   |

### Best Practice

Always set `peer.service` to a stable, logical name:

```python
# Good
span.set_attribute("peer.service", "payment-gateway")

# Bad - unbounded cardinality
span.set_attribute("server.address", dynamic_host)
```

---

## Database

| Attribute            | Cardinality | Notes                            |
| -------------------- | ----------- | -------------------------------- |
| `db.system`          | Low         | postgresql, mysql, mongodb, etc. |
| `db.name`            | Low         | Database name                    |
| `db.operation`       | Low         | SELECT, INSERT, UPDATE, DELETE   |
| `db.collection.name` | Low         | Table/collection (if bounded)    |
| `peer.service`       | Recommended | Logical DB cluster name          |

### Dangerous Attributes

| Attribute       | Risk                  | Mitigation                      |
| --------------- | --------------------- | ------------------------------- |
| `db.statement`  | High cardinality, PII | Sanitize, truncate, errors-only |
| `db.query.text` | Same as above         | Same as above                   |

### Safe Pattern

```python
# Only on errors, sanitized
if error:
    sanitized = sanitize_sql(statement)[:500]
    span.set_attribute("db.statement", sanitized)
```

---

## Cache (Redis, Memcached)

| Attribute         | Cardinality | Notes                      |
| ----------------- | ----------- | -------------------------- |
| `db.system`       | Low         | `redis`, `memcached`       |
| `db.operation`    | Low         | GET, SET, MGET, EVAL, etc. |
| `peer.service`    | Recommended | Redis cluster name         |
| `cache.hit`       | Low         | Boolean: true/false        |
| `cache.namespace` | Low         | Bounded namespace/prefix   |

### Cardinality Warning

**NEVER emit raw cache keys as attributes.**

```python
# Bad - unbounded
span.set_attribute("cache.key", f"user:{user_id}")

# Good - bounded namespace
span.set_attribute("cache.namespace", "user_sessions")
span.set_attribute("cache.hit", True)
```

---

## Messaging / Queues

| Attribute                    | Cardinality | Notes                      |
| ---------------------------- | ----------- | -------------------------- |
| `messaging.system`           | Low         | rabbitmq, kafka, sqs, etc. |
| `messaging.destination.name` | Low         | Topic/queue name (bounded) |
| `messaging.operation`        | Low         | send, receive, process     |
| `peer.service`               | Recommended | Broker logical name        |

### Context Propagation

Always inject/extract trace context in message headers:

```python
# Producer
carrier = {}
inject(carrier)
message.headers = carrier

# Consumer
ctx = extract(message.headers)
with tracer.start_as_current_span("process", context=ctx):
    ...
```

---

## Errors

| Attribute          | Cardinality | Notes                         |
| ------------------ | ----------- | ----------------------------- |
| `error.type`       | Low         | Exception class or error code |
| `error.message`    | Medium      | Truncate, no PII              |
| `error.stacktrace` | High        | Sample, expensive             |
| `otel.status_code` | Low         | OK, ERROR                     |

### Safe Error Recording

```python
try:
    ...
except Exception as e:
    span.set_status(Status(StatusCode.ERROR))
    span.set_attribute("error.type", type(e).__name__)
    span.set_attribute("error.message", str(e)[:500])
    # Only sample stacktraces
    if should_sample_stacktrace():
        span.record_exception(e)
```

---

## LLM / GenAI (Vendor-Neutral)

| Attribute                         | Cardinality | Notes                               |
| --------------------------------- | ----------- | ----------------------------------- |
| `genai.operation.name`            | Low         | chat, embeddings, rerank, tool_call |
| `genai.model`                     | Low         | Model identifier                    |
| `genai.request.max_output_tokens` | Low         | Token limit                         |
| `genai.request.temperature`       | Low         | Temperature setting                 |
| `genai.response.finish_reason`    | Low         | stop, length, content_filter        |
| `genai.usage.input_tokens`        | Metric      | Input token count                   |
| `genai.usage.output_tokens`       | Metric      | Output token count                  |
| `genai.cost.usd`                  | Metric      | Computed cost (optional)            |
| `genai.prompt.template_id`        | Low         | Stable template identifier          |
| `genai.prompt.version`            | Low         | Template version                    |
| `genai.safety.blocked`            | Low         | Boolean: content filtered           |
| `genai.cache.hit`                 | Low         | Boolean: prompt cache hit           |

### Critical Safety Rules

1. **NEVER log raw prompts/responses by default**
2. Use `template_id` + `version` instead of prompt text
3. Use fingerprints for prompt similarity analysis
4. Redact before logging if forensics needed

```python
# Good - stable, low-cardinality
span.set_attribute("genai.operation.name", "chat")
span.set_attribute("genai.model", "gpt-4o")
span.set_attribute("genai.prompt.template_id", "translate_v2")
span.set_attribute("genai.prompt.version", "2024-01")
span.set_attribute("genai.usage.input_tokens", 150)
span.set_attribute("genai.usage.output_tokens", 200)

# Bad - high cardinality, PII risk
span.set_attribute("genai.prompt", user_prompt)  # NEVER
span.set_attribute("genai.response", llm_response)  # NEVER
```

---

## Cardinality Quick Check

Before adding any attribute, ask:

| Question                                   | If Yes                |
| ------------------------------------------ | --------------------- |
| Can this have millions of unique values?   | Block or hash         |
| Does this contain user input?              | Sanitize or template  |
| Is this a raw ID (user, request, session)? | Don't add to metrics  |
| Is this raw SQL/prompt text?               | Truncate, errors-only |

**Rule:** If in doubt, leave it out. You can always add attributes; removing them from dashboards/alerts is painful.
