# Golden Dashboards Reference

Minimal dashboard set for SLO-driven observability.
Design principle: Answer "Are users impacted?" → "Where is time going?" → "Which dependency?" → "What changed?"

---

## Dashboard 1: Service Overview (Golden Signals + SLO)

**Purpose:** Single pane of glass for service health. First dashboard to check during incidents.

### Panels

| Panel                    | Query Pattern                                                                                | Notes                        |
| ------------------------ | -------------------------------------------------------------------------------------------- | ---------------------------- |
| **Traffic (RPS)**        | `rate(http_server_requests_total[5m])` by `http.route`                                       | Shows load distribution      |
| **Error Rate (%)**       | `rate(http_server_requests_total{status=~"5.."}[5m]) / rate(http_server_requests_total[5m])` | Split 4xx vs 5xx             |
| **Latency p50/p95/p99**  | `histogram_quantile(0.99, rate(http_server_duration_bucket[5m]))`                            | Use heatmap for distribution |
| **SLO Burn Rate (Fast)** | Error budget consumption over 1h window                                                      | Alert threshold line         |
| **SLO Burn Rate (Slow)** | Error budget consumption over 6h window                                                      | Trend indicator              |
| **Saturation**           | CPU, memory, worker pool utilization                                                         | Context for capacity         |

### Key Filters

- `service.name`
- `deployment.environment`
- `http.route` (for drill-down)

### Alert Links

- SLO burn rate alert → This dashboard
- High error rate alert → Route Deep Dive

---

## Dashboard 2: Route Deep Dive

**Purpose:** Per-endpoint analysis. Use when Service Overview shows issues but you need to isolate which routes.

### Panels

| Panel                        | Query Pattern                                      | Notes                       |
| ---------------------------- | -------------------------------------------------- | --------------------------- |
| **Latency p95/p99 by Route** | Group by `http.route`                              | Identify slow endpoints     |
| **Error Rate by Route**      | Group by `http.route`, `http.response.status_code` | Which endpoints are failing |
| **Request Count by Route**   | Top N routes by volume                             | Prioritize by impact        |
| **Trace Exemplars**          | Link from metrics to traces                        | "Show me a slow trace"      |
| **Retry/Timeout Counts**     | Events or metrics by route                         | Resilience activity         |
| **Status Code Distribution** | Stacked by status code class                       | 2xx/4xx/5xx breakdown       |

### Drill-Down Pattern

1. Start with Service Overview
2. Click route with issues → opens Route Deep Dive filtered
3. Click exemplar → opens trace view

---

## Dashboard 3: Dependency Health (Outbound)

**Purpose:** Monitor external dependencies. First place to check when your service is slow but internal metrics look fine.

### Panels

| Panel                             | Query Pattern                       | Notes                       |
| --------------------------------- | ----------------------------------- | --------------------------- |
| **Latency p95/p99 by Dependency** | Group by `peer.service`             | Which dependency is slow    |
| **Error Rate by Dependency**      | Group by `peer.service`             | Which dependency is failing |
| **Request Rate by Dependency**    | Volume per dependency               | Load distribution           |
| **Timeout Rate**                  | Timeout errors by `peer.service`    | Network/dependency issues   |
| **Retry Rate**                    | Retry events by `peer.service`      | Retry storm detection       |
| **Circuit Breaker State**         | Open/closed/half-open by dependency | If using circuit breakers   |

### Key Attributes

- `peer.service` (mandatory for this dashboard)
- `http.response.status_code`
- `server.address` (for multi-region)

---

## Dashboard 4: Database Health & Pooling

**Purpose:** Database performance and connection pool health. Critical for diagnosing "app slow, but why?" questions.

### Panels

| Panel                           | Query Pattern                              | Notes                           |
| ------------------------------- | ------------------------------------------ | ------------------------------- |
| **DB Duration Share**           | Trace-based: % of request time in DB spans | Answers "how much time is DB?"  |
| **Query Latency p95/p99**       | By `db.operation` (SELECT/INSERT/etc.)     | Operation hotspots              |
| **Query Latency by Table**      | By `db.collection.name` (if safe)          | Table hotspots                  |
| **Pool: Connections In Use**    | Current active connections                 | Saturation indicator            |
| **Pool: Idle Connections**      | Available connections                      | Headroom                        |
| **Pool: Acquisition Wait Time** | Time waiting for connection                | Pool exhaustion signal          |
| **Pool: Timeout Count**         | Connection acquisition failures            | Critical: user impact           |
| **DB Errors**                   | By error type                              | Connection errors, query errors |
| **Deadlock/Lock Wait Events**   | From DB metrics if available               | Contention issues               |

### External Data Sources

Some panels may require:

- PostgreSQL `pg_stat_statements` for query fingerprints
- Database-native metrics for lock/deadlock info
- Connection pool library metrics

---

## Dashboard 5: Cache Effectiveness (Redis)

**Purpose:** Cache health and hit rate monitoring. Cache problems often manifest as DB overload.

### Panels

| Panel                           | Query Pattern                             | Notes                          |
| ------------------------------- | ----------------------------------------- | ------------------------------ |
| **Cache Hit Rate**              | `cache.hit=true / total` over time        | Primary health indicator       |
| **Cache Hit Rate by Namespace** | Group by `cache.namespace`                | Which cache is underperforming |
| **Cache Latency p95/p99**       | By operation (GET/SET/MGET)               | Redis performance              |
| **Cache Errors**                | Connection errors, timeouts               | Redis availability             |
| **Cache Reconnects**            | Reconnection events                       | Stability indicator            |
| **Stampede Indicator**          | Correlation: hit-rate drop + DB QPS spike | Cache miss cascade             |
| **Memory Usage**                | From Redis INFO                           | Eviction risk                  |
| **Key Evictions**               | From Redis INFO                           | Capacity issues                |

### Correlation Panel

Show side-by-side:

- Cache hit rate (inverted)
- Database query rate

If they correlate, cache is protecting DB effectively (or failing to).

---

## Dashboard 6: LLM Operations

**Purpose:** GenAI call monitoring for latency, cost, and safety. Essential for LLM-heavy applications.

### Panels

| Panel                            | Query Pattern                                | Notes                        |
| -------------------------------- | -------------------------------------------- | ---------------------------- |
| **Call Rate by Operation**       | Group by `genai.operation.name`              | chat/embeddings/rerank       |
| **Call Rate by Model**           | Group by `genai.model`                       | Model usage distribution     |
| **Latency p95/p99 by Model**     | Group by `genai.model`                       | Model performance comparison |
| **Latency p95/p99 by Operation** | Group by `genai.operation.name`              | Operation hotspots           |
| **Token Usage (Input)**          | Sum/histogram of `genai.usage.input_tokens`  | Prompt size trends           |
| **Token Usage (Output)**         | Sum/histogram of `genai.usage.output_tokens` | Response size trends         |
| **Cost per Request**             | `genai.cost.usd` histogram/avg               | Cost monitoring              |
| **Cost Trend (Daily/Weekly)**    | Aggregated cost over time                    | Budget tracking              |
| **Finish Reason Distribution**   | By `genai.response.finish_reason`            | Truncation, content filter   |
| **Safety Blocked Rate**          | `genai.safety.blocked=true` rate             | Content policy violations    |
| **Template Performance**         | Latency/cost by `genai.prompt.template_id`   | Which prompts are expensive  |
| **Error Rate**                   | Timeouts, rate limits, model errors          | Availability issues          |

### Cost Calculation

```
cost = (input_tokens * input_price_per_1k / 1000) +
       (output_tokens * output_price_per_1k / 1000)
```

Track prices per model in configuration.

---

## Dashboard 7: Deploy/Change Correlation

**Purpose:** Correlate deployments with metric changes. First question in incidents: "Did we deploy something?"

### Panels

| Panel                              | Query Pattern                               | Notes                 |
| ---------------------------------- | ------------------------------------------- | --------------------- |
| **Deploy Markers**                 | Vertical lines at `service.version` changes | Visual correlation    |
| **Latency Before/After Deploy**    | Time-shifted comparison                     | Regression detection  |
| **Error Rate Before/After Deploy** | Time-shifted comparison                     | Regression detection  |
| **New Error Types**                | `error.type` values not seen before deploy  | New failure modes     |
| **Changed Routes**                 | Routes with metric delta > threshold        | Impact isolation      |
| **Changed Dependencies**           | Dependencies with metric delta              | External factor check |
| **Rollback Indicator**             | Version sequence (forward/back)             | Rollback visibility   |

### Deploy Annotation

Add annotations/markers for:

- Deployments (service.version change)
- Config changes
- Feature flag changes
- External events (partner deploys, etc.)

---

## Dashboard Design Principles

### 1. Hierarchy

```
Service Overview (Golden Signals)
    ├── Route Deep Dive (which endpoint?)
    ├── Dependency Health (which external call?)
    ├── Database Health (DB issues?)
    ├── Cache Effectiveness (cache issues?)
    ├── LLM Operations (GenAI issues?)
    └── Deploy Correlation (what changed?)
```

### 2. Consistent Time Ranges

All dashboards should support:

- Last 15m, 1h, 6h, 24h, 7d
- Custom range with zoom
- Sync time across dashboards

### 3. Drill-Down Links

Every aggregate panel should link to:

- Filtered view of the same dashboard
- Related dashboard with context
- Trace exemplars where available

### 4. Alert Integration

Each dashboard should show:

- Active alerts (banner or panel)
- Alert thresholds on relevant graphs
- Link from alert to dashboard with time context

---

## Panel Patterns

### Rate Panel

```promql
# Request rate
rate(http_server_requests_total[5m])

# Error rate as percentage
100 * rate(http_server_requests_total{status=~"5.."}[5m])
    / rate(http_server_requests_total[5m])
```

### Latency Histogram Panel

```promql
# p99 latency
histogram_quantile(0.99,
  sum(rate(http_server_duration_bucket[5m])) by (le, http_route)
)

# Multiple percentiles
histogram_quantile(0.5, ...) as p50
histogram_quantile(0.95, ...) as p95
histogram_quantile(0.99, ...) as p99
```

### SLO Burn Rate Panel

```promql
# Fast burn (1h window, 14.4x budget)
(
  1 - (
    sum(rate(http_server_requests_total{status!~"5.."}[1h]))
    / sum(rate(http_server_requests_total[1h]))
  )
) / (1 - 0.999) > 14.4

# Slow burn (6h window, 6x budget)
... > 6
```

### Trace Exemplar Link

Configure metrics to include trace_id as exemplar:

```python
# In instrumentation
histogram.record(duration, {"trace_id": span.get_span_context().trace_id})
```

Dashboard links exemplar to trace view:
`/traces/{trace_id}`

---

## Anti-Patterns

| Bad Practice                    | Problem                   | Fix                           |
| ------------------------------- | ------------------------- | ----------------------------- |
| 50+ panels on one dashboard     | Information overload      | Split into focused dashboards |
| No drill-down links             | Manual navigation         | Add clickable links           |
| Raw counts without rates        | Can't compare across time | Use rate()                    |
| Only averages, no percentiles   | Hides tail latency        | Add p95/p99                   |
| No deploy markers               | Can't correlate changes   | Add version annotations       |
| Alerts not linked to dashboards | Context switching         | Link alert → dashboard        |
