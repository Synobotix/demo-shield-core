# Monitoring Tooling

## Runtime Metrics

| Metric | Source | Description |
|--------|--------|-------------|
| Loop frequency | Orchestrator | Actual control loop frequency |
| Event latency | Event Bus | Time to process events |
| Queue depth | All queues | Current queue utilization |
| Failure detection time | Failure Detector | Time from anomaly to confirmed detection |
| Recovery duration | Recovery Manager | Time to complete recovery strategy |

## Alerts

| Severity | Condition | Action |
|----------|-----------|--------|
| CRITICAL | Loop frequency below threshold | Emergency landing |
| ERROR | Recovery duration exceeded | Escalate operator |
| WARN | Queue depth > 80% | Log + notify |
| INFO | State transition | Trace + metrics |

## Dashboard (Planned)

A real-time dashboard will display:
- Current mission state
- Active alerts
- System health indicators
- Queue depths and latencies

## Status

Monitoring design is documented. Implementation depends on source code scaffolding and Metrics Collector deployment.
