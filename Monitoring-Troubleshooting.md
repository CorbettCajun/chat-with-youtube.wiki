# Monitoring Troubleshooting Guide

## Prometheus Troubleshooting

### No Data in Grafana

**Symptoms:**

- Grafana panels show "No data"
- Prometheus targets page shows scrape failures

**Solutions:**

1. Check Prometheus connectivity:

```bash
curl http://localhost:9090/-/healthy
```

1. Verify target configuration:

```bash
# Check prometheus.yml
cat monitoring/prometheus/config.yml

# Verify targets in Prometheus UI
open http://localhost:9090/targets
```

1. Check application metrics endpoint:

```bash
curl http://localhost:3000/api/metrics
```

### High Memory Usage in Prometheus

**Symptoms:**

- Prometheus container using excessive memory
- Slow query performance

**Solutions:**

1. Check storage settings:

```yaml
# prometheus.yml
storage:
  tsdb:
    retention.time: 15d
    retention.size: 10GB
```

1. Monitor TSDB stats:

```bash
curl http://localhost:9090/api/v1/status/tsdb
```

## Grafana Troubleshooting

### Slow Dashboard Loading

**Symptoms:**

- Dashboards take >5s to load
- Panels refresh slowly

**Solutions:**

1. Optimize time range:

```
# Use appropriate time ranges in queries
rate(http_request_duration_seconds_count[5m])  # Better
rate(http_request_duration_seconds_count[1h])  # Worse for real-time
```

1. Reduce panel refresh rate:

```json
{
  "refresh": "30s",  // Increase from 5s
  "panels": [...]
}
```

### Grafana Authentication Issues

**Symptoms:**

- Unable to log in
- Session expires frequently

**Solutions:**

1. Reset admin password:

```bash
docker exec -it grafana grafana-cli admin reset-admin-password newpass
```

1. Check auth configuration:

```ini
# grafana.ini
[auth]
login_maximum_inactive_lifetime_days = 7
login_maximum_lifetime_days = 30
```

## Loki Troubleshooting

### Missing Log Data

**Symptoms:**

- No logs appearing in Grafana
- Incomplete log streams

**Solutions:**

1. Verify Loki ingestion:

```bash
curl -G -s "http://localhost:3100/loki/api/v1/query" \
  --data-urlencode 'query={container="app"}'
```

1. Check Promtail configuration:

```yaml
# promtail.yaml
scrape_configs:
  - job_name: app
    static_configs:
      - targets:
          - localhost
        labels:
          job: app
          __path__: /var/log/app/*.log
```

### Log Volume Management

**Symptoms:**

- High disk usage
- Slow log queries

**Solutions:**

1. Implement log rotation:

```json
{
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

1. Adjust retention period:

```yaml
# loki.yaml
limits_config:
  retention_period: 168h  # 7 days
```

## Metric Collection Troubleshooting

### Missing Application Metrics

**Symptoms:**

- Application-specific metrics not appearing
- Incomplete metric labels

**Solutions:**

1. Verify metric registration:

```typescript
// metrics.ts
const metric = new client.Counter({
  name: 'metric_name',
  help: 'Description',
  labelNames: ['label1']
});
register.registerMetric(metric);  // Important!
```

1. Check metric implementation:

```typescript
// Usage
metric.inc({ label1: 'value' });  // Correct
metric.inc();  // Missing required labels
```

### Cardinality Management

**Symptoms:**

- Prometheus memory spikes
- Slow query performance

**Solutions:**

1. Identify high cardinality metrics:

```promql
topk(10, count by (__name__)({__name__=~".+"}))
```

1. Reduce label combinations:

```typescript
// Bad: Too many unique combinations
{
  user_id: request.user.id,
  session_id: request.session.id,
  timestamp: Date.now()
}

// Better: More manageable cardinality
{
  user_type: request.user.type,
  status: request.status
}
```

## Performance Optimization

### Query Performance

#### PromQL Query Optimization

**Before:**

```promql
# Inefficient
sum(rate(http_request_duration_seconds_count[5m])) by (status_code)
  * on(status_code) group_left
  sum(rate(http_request_duration_seconds_sum[5m])) by (status_code)
```

**After:**

```promql
# More efficient
sum by (status_code) (
  rate(http_request_duration_seconds_sum[5m])
  / rate(http_request_duration_seconds_count[5m])
)
```

### Resource Management

#### Container Memory Settings

1. Configure container limits:

```yaml
# docker-compose.monitoring.yml
services:
  prometheus:
    deploy:
      resources:
        limits:
          memory: 2G
        reservations:
          memory: 1G
```

1. Adjust scrape intervals:

```yaml
# prometheus.yml
global:
  scrape_interval: 15s  # Default
  scrape_timeout: 10s
```

## System Recovery

### Backup Restoration

1. Restore Prometheus data:

```bash
docker run -v prometheus_data:/prometheus -v /backup:/backup \
  prom/prometheus cp -r /backup/prometheus /prometheus
```

1. Restore Grafana:

```bash
docker cp backup/grafana.db grafana:/var/lib/grafana/
```

### Service Recovery

1. Restart entire stack:

```bash
docker-compose -f docker-compose.monitoring.yml down
docker-compose -f docker-compose.monitoring.yml up -d
```

1. Restart single service:

```bash
docker-compose -f docker-compose.monitoring.yml restart prometheus
```

## Debug Commands

### System Health Checks

```bash
# Check all containers
docker ps -a --filter "name=monitoring"

# View container logs
docker logs -f prometheus
docker logs -f grafana
docker logs -f loki

# Check resource usage
docker stats prometheus grafana loki
```

### Metric Debugging

```bash
# List all metric names
curl -s localhost:9090/api/v1/label/__name__/values

# Query specific metric
curl -G --data-urlencode 'query=http_request_duration_seconds_count' \
  localhost:9090/api/v1/query

# Check metric metadata
curl localhost:9090/api/v1/targets/metadata
```

### Log Debugging

```bash
# Query recent errors
curl -G -s "http://localhost:3100/loki/api/v1/query" \
  --data-urlencode 'query={container="app"} |= "error" | limit 10'

# Check log volume
curl -G -s "http://localhost:3100/loki/api/v1/query" \
  --data-urlencode 'query=sum(count_over_time({container="app"}[1h]))'
