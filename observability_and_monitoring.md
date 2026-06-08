# Observability and Monitoring

This document details the configuration for distributed tracing, application metrics, log formats, and dashboard specifications.

---

## 1. Distributed Tracing (OpenTelemetry)

All Java microservices include the **OpenTelemetry (OTel) Java Agent** to automatically capture incoming HTTP requests, outgoing WebClient calls, and database operations, linking them with a single `traceId`.

### OTel Configuration (`otel-collector-config.yaml`)
The collector runs as a sidecar, gathering traces and exporting them to Grafana Tempo or Jaeger.

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 256

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/tempo]
```

---

## 2. Application Metrics (Prometheus)

Services expose JVM metrics, database connection pool statistics, and custom workflow metrics at `/actuator/prometheus` via Spring Boot Actuator.

### A. Custom Workflow Metrics
*   `workflow_execution_duration_seconds`: Histogram measuring execution duration.
    *   *Labels*: `tenantId`, `workflowId`, `status` (`SUCCESS`, `FAILED`).
*   `workflow_step_execution_total`: Counter tracking step executions.
    *   *Labels*: `tenantId`, `workflowId`, `stepId`, `resourceName`, `status`.
*   `downstream_webclient_call_seconds`: Histogram measuring outbound WebClient duration.
    *   *Labels*: `tenantId`, `targetService`, `httpMethod`, `httpStatus`.

### B. Prometheus Scraping Configuration (`prometheus.yml`)
```yaml
scrape_configs:
  - job_name: 'educational-erp-services'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['admission-service:8081', 'fees-service:8082']
```

---

## 3. Logging Strategy & Log Format (ELK Stack)

To ensure logs are parsed cleanly by Logstash/Fluentd, all services output log statements in structured JSON format.

### Standardized JSON Log Layout
```json
{
  "timestamp": "2026-06-08T18:55:00.021Z",
  "level": "INFO",
  "thread": "virtual-38",
  "logger": "com.core.workflow.engine.StateMachineEngine",
  "message": "Step executed successfully.",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "tenantId": "school-a",
  "userId": "usr_99018",
  "workflowId": "student-enrollment-flow",
  "stepId": "generate-student-id"
}
```

---

## 4. Grafana Dashboards

The monitoring layer provides three dashboard templates:

1.  **ERP Operational Overview**:
    *   *System Load*: CPU, RAM, Thread counts (Virtual vs OS).
    *   *Traffic Rate*: Request rate per tenant, HTTP error rate (5xx/4xx ratios).
2.  **Workflow Engine Health**:
    *   *Active Runs*: Count of currently running state machines.
    *   *Failure Rates*: Workflows resulting in exceptions per tenant.
    *   *Step Bottlenecks*: Histograms of execution time for individual `StepExecutor` beans.
3.  **Database & Cache Dashboard**:
    *   *Mongo Stats*: Dynamic database connections, slow queries (over 100ms).
    *   *Redis Hit Rate*: Percentages of cache-hits on tenant module and token caches.
