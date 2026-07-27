# Alerting Rules Reference

Minimal, high-signal alerts tied to SLOs.
Every alert must be actionable with a clear runbook.

---

## Core Principles

1. **SLO-driven:** Alerts should reflect user impact, not symptoms
2. **Actionable:** Every alert must have a clear "what to check next"
3. **Low noise:** Prefer fewer, high-quality alerts over many symptom alerts
4. **Linked:** Every alert links to a dashboard and runbook

---

## Alert Severity Levels

| Severity    | Response                                      | Examples                                  |
| ----------- | --------------------------------------------- | ----------------------------------------- |
| **Page**    | Immediate response required (wake someone up) | SLO burn, total outage, data loss risk    |
| **Ticket**  | Next business day response                    | Cost anomaly, non-critical degradation    |
| **Warning** | Monitor, no immediate action                  | Approaching thresholds, capacity planning |

---

## Alert 1: SLO Multi-Window Burn Rate

**Purpose:** Detect SLO violations before error budget is exhausted.

### Rule

```yaml
# Fast burn: 2% budget in 1 hour (14.4x normal rate)
- alert: SLOFastBurn
  expr: |
    (
      1 - (
        sum(rate(http_server_requests_total{status!~"5.."}[1h]))
        / sum(rate(http_server_requests_total[1h]))
      )
    ) / (1 - 0.999) > 14.4
    AND
    (
      1 - (
        sum(rate(http_server_requests_total{status!~"5.."}[5m]))
        / sum(rate(http_server_requests_total[5m]))
      )
    ) / (1 - 0.999) > 14.4
  for: 2m
  labels:
    severity: page
  annotations:
    summary: 'SLO fast burn detected - {{ $labels.service_name }}'
    dashboard: '/d/service-overview?var-service={{ $labels.service_name }}'
    runbook: 'See SLO Fast Burn Runbook below'
```

```yaml
# Slow burn: 5% budget in 6 hours (6x normal rate)
- alert: SLOSlowBurn
  expr: |
    (
      1 - (
        sum(rate(http_server_requests_total{status!~"5.."}[6h]))
        / sum(rate(http_server_requests_total[6h]))
      )
    ) / (1 - 0.999) > 6
    AND
    (
      1 - (
        sum(rate(http_server_requests_total{status!~"5.."}[30m]))
        / sum(rate(http_server_requests_total[30m]))
      )
    ) / (1 - 0.999) > 6
  for: 15m
  labels:
    severity: page
  annotations:
    summary: 'SLO slow burn detected - {{ $labels.service_name }}'
    dashboard: '/d/service-overview'
    runbook: 'See SLO Slow Burn Runbook below'
```

### Runbook: SLO Burn

1. **Open Service Overview dashboard** — Check golden signals
2. **Identify error source:**
   - High 5xx? → Check Route Deep Dive for affected endpoints
   - High latency? → Check latency by route, then dependencies
3. **Check recent changes:**
   - Open Deploy Correlation dashboard
   - Any deploys in last 30m?
   - New error types appearing?
4. **Dependency issues?**
   - Open Dependency Health dashboard
   - Any dependencies with elevated errors/latency?
5. **If cause unclear:**
   - Pull sample traces for failing requests
   - Check logs with trace_id correlation

---

## Alert 2: High 5xx Error Rate

**Purpose:** Catch error spikes that may not trigger SLO burn (e.g., specific routes).

### Rule

```yaml
- alert: High5xxErrorRate
  expr: |
    (
      sum(rate(http_server_requests_total{status=~"5.."}[5m])) by (service_name, http_route)
      / sum(rate(http_server_requests_total[5m])) by (service_name, http_route)
    ) > 0.05
  for: 5m
  labels:
    severity: page
  annotations:
    summary: 'High 5xx rate on {{ $labels.http_route }} ({{ $value | humanizePercentage }})'
    dashboard: '/d/route-deep-dive?var-route={{ $labels.http_route }}'
    runbook: 'See High Error Rate Runbook below'
```

### Runbook: High Error Rate

1. **Open Route Deep Dive** filtered to affected route
2. **Check error distribution:**
   - Which status codes? (500 vs 502 vs 503)
   - Single error type or multiple?
3. **Pull trace exemplar** for a failing request
4. **Common causes by error type:**
   - **500:** Application bug, unhandled exception
   - **502:** Upstream dependency down
   - **503:** Service overloaded, circuit open
   - **504:** Timeout to dependency
5. **If dependency issue:** Check Dependency Health dashboard
6. **If DB issue:** Check Database Health dashboard
7. **Recent deploy?** Check Deploy Correlation

---

## Alert 3: Database Pool Exhaustion

**Purpose:** Catch connection pool issues before they cause user-visible errors.

### Rule

```yaml
- alert: DBPoolExhaustion
  expr: |
    (
      db_pool_connections_in_use
      / db_pool_connections_max
    ) > 0.9
  for: 5m
  labels:
    severity: page
  annotations:
    summary: 'DB pool >90% utilized - {{ $labels.service_name }}'
    dashboard: '/d/database-health'
    runbook: 'See DB Pool Runbook below'

- alert: DBPoolAcquisitionTimeout
  expr: |
    rate(db_pool_acquisition_timeouts_total[5m]) > 0
  for: 2m
  labels:
    severity: page
  annotations:
    summary: 'DB connection acquisition timeouts - {{ $labels.service_name }}'
    dashboard: '/d/database-health'
    runbook: 'See DB Pool Runbook below'
```

### Runbook: DB Pool Exhaustion

1. **Check Database Health dashboard:**
   - Connections in use vs max
   - Acquisition wait time trend
2. **Identify cause:**
   - **Slow queries:** Check query latency panel
   - **Query volume spike:** Check traffic on Service Overview
   - **Connection leak:** Check if connections grow without release
3. **Immediate mitigation:**
   - Can you increase pool size? (temporary)
   - Can you reduce concurrent requests? (throttle)
4. **Long-term fixes:**
   - Optimize slow queries (pg_stat_statements)
   - Add query timeout
   - Review connection pooling strategy

---

## Alert 4: Critical Dependency Outage

**Purpose:** Detect when external dependencies are failing.

### Rule

```yaml
- alert: DependencyHighErrorRate
  expr: |
    (
      sum(rate(http_client_requests_total{status=~"5.."}[5m])) by (peer_service)
      / sum(rate(http_client_requests_total[5m])) by (peer_service)
    ) > 0.1
  for: 3m
  labels:
    severity: page
  annotations:
    summary: 'Dependency {{ $labels.peer_service }} error rate >10%'
    dashboard: '/d/dependency-health?var-dependency={{ $labels.peer_service }}'
    runbook: 'See Dependency Outage Runbook below'

- alert: DependencyHighLatency
  expr: |
    histogram_quantile(0.99,
      sum(rate(http_client_duration_bucket[5m])) by (le, peer_service)
    ) > 5
  for: 5m
  labels:
    severity: ticket
  annotations:
    summary: 'Dependency {{ $labels.peer_service }} p99 latency >5s'
    dashboard: '/d/dependency-health'
    runbook: 'See Dependency Outage Runbook below'
```

### Runbook: Dependency Outage

1. **Check Dependency Health dashboard:**
   - Error rate by peer.service
   - Latency by peer.service
   - Timeout/retry rates
2. **Is it them or us?**
   - Check dependency's status page
   - Check if other consumers are affected
   - Check network (can we reach them?)
3. **Mitigation options:**
   - **Circuit breaker:** Is it open? Should it be?
   - **Fallback:** Do we have one? Enable it.
   - **Retry budget:** Are we retry-storming?
4. **Communication:**
   - Notify users if user-facing feature affected
   - Open ticket with dependency team

---

## Alert 5: Database Lock/Deadlock Spike

**Purpose:** Detect contention issues before they cascade.

### Rule

```yaml
- alert: DBDeadlockSpike
  expr: |
    rate(pg_stat_database_deadlocks[5m]) > 0.1
  for: 5m
  labels:
    severity: ticket
  annotations:
    summary: 'Deadlock rate elevated on {{ $labels.datname }}'
    dashboard: '/d/database-health'
    runbook: 'See DB Contention Runbook below'

- alert: DBLockWaitHigh
  expr: |
    pg_stat_activity_waiting_count > 10
  for: 5m
  labels:
    severity: ticket
  annotations:
    summary: 'High lock wait count on {{ $labels.datname }}'
    dashboard: '/d/database-health'
    runbook: 'See DB Contention Runbook below'
```

### Runbook: DB Contention

1. **Check Database Health dashboard:**
   - Lock wait count
   - Deadlock events
   - Query latency (are queries backing up?)
2. **Identify blocking queries:**
   ```sql
   SELECT * FROM pg_stat_activity WHERE wait_event_type = 'Lock';
   ```
3. **Common causes:**
   - Long-running transactions
   - Conflicting update patterns
   - Missing indexes causing full table scans
4. **Immediate mitigation:**
   - Kill long-running blocking query (if safe)
   - Reduce concurrency to affected table
5. **Long-term fixes:**
   - Add appropriate indexes
   - Review transaction isolation levels
   - Implement row-level locking strategy

---

## Alert 6: LLM Cost/Timeout Anomaly

**Purpose:** Catch LLM cost overruns and availability issues.

### Rule

```yaml
- alert: LLMCostAnomaly
  expr: |
    sum(increase(genai_cost_usd_total[1h])) by (service_name) 
    > 1.5 * avg_over_time(sum(increase(genai_cost_usd_total[1h])) by (service_name)[24h:1h])
  for: 30m
  labels:
    severity: ticket
  annotations:
    summary: 'LLM cost 50% above 24h average'
    dashboard: '/d/llm-operations'
    runbook: 'See LLM Cost Runbook below'

- alert: LLMHighTimeoutRate
  expr: |
    (
      sum(rate(genai_requests_total{error="timeout"}[5m])) by (service_name, genai_model)
      / sum(rate(genai_requests_total[5m])) by (service_name, genai_model)
    ) > 0.05
  for: 5m
  labels:
    severity: ticket
  annotations:
    summary: 'LLM timeout rate >5% for {{ $labels.genai_model }}'
    dashboard: '/d/llm-operations'
    runbook: 'See LLM Timeout Runbook below'

- alert: LLMHighErrorRate
  expr: |
    (
      sum(rate(genai_requests_total{status="error"}[5m])) by (service_name, genai_model)
      / sum(rate(genai_requests_total[5m])) by (service_name, genai_model)
    ) > 0.1
  for: 5m
  labels:
    severity: page
  annotations:
    summary: 'LLM error rate >10% for {{ $labels.genai_model }}'
    dashboard: '/d/llm-operations'
    runbook: 'See LLM Error Runbook below'
```

### Runbook: LLM Cost Anomaly

1. **Check LLM Operations dashboard:**
   - Cost trend over time
   - Token usage (input vs output)
   - Call rate by template/operation
2. **Identify cost driver:**
   - New prompt template with longer outputs?
   - Traffic spike?
   - Retry storm?
3. **Mitigation options:**
   - Review prompt length (truncate context?)
   - Review max_tokens setting
   - Check for infinite loops/retry storms
4. **If expected:** Update cost budget and close

### Runbook: LLM Timeout

1. **Check LLM Operations dashboard:**
   - Latency by model
   - Timeout rate trend
2. **Check provider status:**
   - OpenAI/Anthropic/etc. status page
   - Any ongoing incidents?
3. **Check our side:**
   - Are we sending unusually long prompts?
   - Is our timeout configured correctly?
4. **Mitigation:**
   - Switch to fallback model if available
   - Reduce max_tokens
   - Implement request hedging if critical

---

## Alert 7: Cache Hit Rate Drop

**Purpose:** Catch cache degradation before it overloads the database.

### Rule

```yaml
- alert: CacheHitRateDrop
  expr: |
    (
      sum(rate(cache_requests_total{cache_hit="true"}[15m])) by (service_name, cache_namespace)
      / sum(rate(cache_requests_total[15m])) by (service_name, cache_namespace)
    ) < 0.7
  for: 10m
  labels:
    severity: ticket
  annotations:
    summary: 'Cache hit rate <70% for {{ $labels.cache_namespace }}'
    dashboard: '/d/cache-effectiveness'
    runbook: 'See Cache Hit Rate Runbook below'
```

### Runbook: Cache Hit Rate Drop

1. **Check Cache Effectiveness dashboard:**
   - Hit rate trend
   - By namespace breakdown
   - Correlation with DB QPS
2. **Common causes:**
   - **TTL too short:** Keys expiring faster than refresh
   - **Memory pressure:** Evictions due to capacity
   - **Access pattern change:** New code path bypassing cache
   - **Cache restart:** Cold cache after deploy/restart
3. **Check Redis metrics:**
   - Memory usage
   - Eviction rate
   - Connection issues
4. **Mitigation:**
   - If evictions: Increase Redis memory or reduce key size
   - If TTL: Review and adjust TTL settings
   - If cold cache: Wait for warm-up or pre-warm

---

## Alert Configuration Best Practices

### 1. Use Multi-Window for SLOs

```yaml
# Short window catches spikes
# Long window catches sustained issues
# Both must fire to alert (reduce false positives)
```

### 2. Include Context in Annotations

```yaml
annotations:
  summary: 'Brief description with {{ $labels.key }} values'
  dashboard: 'Direct link with filters applied'
  runbook: 'Link or inline steps'
  impact: 'What user impact to expect'
```

### 3. Severity Guidelines

| Condition                   | Severity |
| --------------------------- | -------- |
| Users currently impacted    | Page     |
| Users will be impacted soon | Page     |
| Degradation but not outage  | Ticket   |
| Anomaly, unclear impact     | Ticket   |
| Approaching threshold       | Warning  |

### 4. Alert Fatigue Prevention

- **Tune thresholds** based on actual incident data
- **Group related alerts** (don't page for each route)
- **Add for: duration** to filter transient spikes
- **Review alerts quarterly** — delete unused ones

---

## Anti-Patterns

| Bad Practice                       | Problem                                     | Fix                                  |
| ---------------------------------- | ------------------------------------------- | ------------------------------------ |
| Alert on every 5xx                 | Noise, alert fatigue                        | Alert on rate, not individual errors |
| No runbook                         | Responder doesn't know what to do           | Always include runbook               |
| Static thresholds for all services | Different services have different baselines | Use service-specific thresholds      |
| Alert on symptoms, not impact      | False positives, missing real issues        | Tie alerts to SLOs                   |
| Too many pages                     | Alert fatigue, ignored alerts               | Reserve page for user impact         |
| No dashboard link                  | Manual navigation                           | Always link to relevant dashboard    |
