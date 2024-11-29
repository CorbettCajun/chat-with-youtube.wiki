# Monitoring & Analytics Guide

## Overview

The Chat with YouTube application uses a comprehensive monitoring stack consisting of:

- **Prometheus**: Time-series metrics database
- **Grafana**: Metrics visualization and dashboarding
- **Loki**: Log aggregation
- **Node-exporter**: System metrics collection
- **cAdvisor**: Container metrics collection

## Quick Start

1. Start the monitoring stack:

```bash
docker-compose -f docker-compose.monitoring.yml up -d
```

2. Access the monitoring interfaces:

- Grafana: <http://localhost:3001> (default credentials: admin/admin)
- Prometheus: <http://localhost:9090>
- Application metrics: <http://localhost:3000/api/metrics>

## Metrics Overview

### Application Metrics

#### HTTP Metrics

- `http_request_duration_seconds`: Request duration histogram
  - Labels: method, route, status_code
  - Buckets: 0.1s, 0.5s, 1s, 2s, 5s

#### YouTube Processing Metrics

- `youtube_processing_duration_seconds`: Video processing duration
  - Labels: video_id, processing_type
  - Buckets: 1s, 5s, 10s, 30s, 60s

#### Session Metrics

- `active_chat_sessions`: Active chat sessions gauge

#### API Integration Metrics

- `openai_api_calls_total`: OpenAI API call counter
  - Labels: endpoint, status
- `pinecone_operations_total`: Pinecone operations counter
  - Labels: operation_type, status

### System Metrics

- CPU usage
- Memory usage
- Disk I/O
- Network traffic
- Container metrics

## Grafana Dashboards

### Main Application Dashboard

#### Request Metrics Panel

- Request rate by endpoint
- Average response time
- Error rate

#### Processing Metrics Panel

- YouTube video processing time
- Processing success rate
- Queue length

#### Integration Metrics Panel

- OpenAI API latency
- Pinecone query performance
- External API error rates

#### System Resources Panel

- CPU/Memory usage
- Disk I/O
- Network utilization

## Alerting

### Default Alert Rules

1. **High Latency**
   - Condition: Average response time > 2s
   - Duration: 5 minutes
   - Severity: warning

2. **Error Rate**
   - Condition: Error rate > 5%
   - Duration: 5 minutes
   - Severity: critical

3. **Resource Usage**
   - Condition: CPU/Memory > 80%
   - Duration: 10 minutes
   - Severity: warning

### Alert Channels

- Email notifications
- Slack integration
- PagerDuty (optional)

## Log Management

### Loki Integration

#### Log Sources

- Application logs
- Access logs
- Error logs
- System logs

#### Log Queries

```logql
# Error logs
{container="app"} |= "error"

# Slow requests
{container="app"} |= "duration" | duration > 2s

# Authentication failures
{container="app"} |= "authentication failed"
```

## Maintenance

### Backup & Retention

#### Prometheus

- Data retention: 15 days
- Backup schedule: Daily
- Backup location: `/prometheus_backups`

#### Grafana

- Dashboard backups: Version controlled
- Configuration backups: Daily
- User settings: Weekly

### Scaling

#### Storage Scaling

- Monitor disk usage
- Adjust retention periods
- Add storage volumes

#### Performance Tuning

- Scrape intervals
- Query optimization
- Resource allocation

## Troubleshooting

### Common Issues

1. **Missing Metrics**
   - Check service connectivity
   - Verify scrape configs
   - Check service logs

2. **High Cardinality**
   - Review label usage
   - Adjust retention
   - Optimize queries

3. **Dashboard Performance**
   - Optimize time ranges
   - Reduce panel refresh rate
   - Use efficient queries

### Debug Commands

```bash
# Check Prometheus targets
curl localhost:9090/api/v1/targets

# Verify metrics endpoint
curl localhost:3000/api/metrics

# Check Loki logs
curl -G -s "http://localhost:3100/loki/api/v1/query" --data-urlencode 'query={container="app"}'
```

## Best Practices

### Metric Naming

- Use consistent naming conventions
- Include relevant labels
- Avoid high cardinality labels

### Dashboard Organization

- Group related panels
- Use consistent time ranges
- Add documentation

### Alert Management

- Set appropriate thresholds
- Include runbooks
- Define escalation paths

## Security

### Access Control

- Use strong passwords
- Enable 2FA
- Implement role-based access

### Network Security

- Use TLS/SSL
- Restrict access by IP
- Regular security updates

## Integration Guide

### Adding New Metrics

1. Define metric in `metrics.ts`:

```typescript
export const newMetric = new client.Counter({
  name: 'metric_name_total',
  help: 'Metric description',
  labelNames: ['label1', 'label2'],
});
register.registerMetric(newMetric);
```

2. Use in code:

```typescript
newMetric.inc({ label1: 'value1', label2: 'value2' });
```

### Adding New Dashboards

1. Export dashboard JSON from Grafana
2. Add to version control:

```bash
cp dashboard.json monitoring/grafana/dashboards/
```

### Adding New Alerts

1. Create alert rule in Grafana
2. Export and save to version control
3. Update alert documentation

## Resources

### Documentation

- [Prometheus Docs](https://prometheus.io/docs/)
- [Grafana Docs](https://grafana.com/docs/)
- [Loki Docs](https://grafana.com/docs/loki/)

### Tools

- [PromQL Explorer](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Grafana Play](https://play.grafana.org/)
- [LogQL Guide](https://grafana.com/docs/loki/latest/logql/)
