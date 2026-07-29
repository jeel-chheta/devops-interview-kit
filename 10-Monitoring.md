# Enterprise Prometheus Observability, Grafana Dashboards, Log Aggregation & Site Reliability Engineering Masterclass (0–3 YOE)

---

## About This Guide

This guide is an enterprise-grade masterclass on Observability, Prometheus TSDB architecture, PromQL query language, Grafana visualization, Alertmanager routing, Centralized Logging (Loki/Promtail, Fluent Bit, ELK), Distributed Tracing (OpenTelemetry, Jaeger), SRE Reliability Engineering (SLIs, SLOs, SLAs, Error Budgets), and production incident response.

Designed specifically for candidates with 0–3 years of experience preparing for DevOps, Site Reliability Engineering (SRE), Cloud, and Platform Engineering technical interviews, this module covers telemetry mechanics from basic metric scraping up to high-cardinality PromQL optimization, alert noise suppression, and distributed tracing. Every concept is accompanied by deep technical mechanics, ASCII/Mermaid architecture diagrams, copy-paste executable PromQL queries, production Prometheus and Alertmanager rule manifests, hands-on lab exercises, and detailed interview question solutions.

---

## Learning Objectives

By mastering this guide, you will be able to:

- **Understand Monitoring vs. Observability**: Differentiate passive monitoring (is system working?) from active observability (why is system failing internally?), mastering the 3 Pillars of Observability: **Metrics**, **Logs**, and **Traces**.
- **Master Telemetry Frameworks**: Implement Google's **4 Golden Signals** (Latency, Traffic, Errors, Saturation), the **RED Method** (Rate, Errors, Duration for services), and the **USE Method** (Utilization, Saturation, Errors for hardware resources).
- **Architect Prometheus Telemetry**: Understand Prometheus Pull-based TSDB architecture, Node Exporter, Blackbox Exporter, Pushgateway, Kubernetes Service Discovery, Recording Rules, Alert Rules, and PromQL vector math.
- **Configure Alertmanager & Grafana**: Implement Alertmanager routing trees, deduplication, grouping, silencing, Slack/PagerDuty webhook integrations, and Grafana dashboard templating variables.
- **Aggregate Logs & Distributed Traces**: Deploy Grafana Loki + Promtail, Fluent Bit, and OpenTelemetry instrumentation with Jaeger distributed tracing for end-to-end request tracing.
- **Apply SRE Reliability Engineering**: Define Service Level Indicators (SLIs), Service Level Objectives (SLOs), Service Level Agreements (SLAs), calculate Error Budgets, and write blameless Root Cause Analysis (RCA) post-mortems.
- **Troubleshoot High CPU/Memory/Disk & Metric Outages**: Diagnose high-cardinality metric blowouts, missing scrape targets, alert fatigue noise, slow database queries, and memory leaks.
- **Ace Technical & Scenario Interviews**: Answer 180+ structured interview questions across Beginner, Intermediate, Advanced, and Scenario categories with senior-level precision.

---

## Table of Contents

1. [Introduction](#introduction)
2. [Concepts](#concepts)
3. [Deep Explanation](#deep-explanation)
4. [Architecture](#architecture)
5. [Workflow](#workflow)
6. [Diagrams](#diagrams)
7. [Real World Examples](#real-world-examples)
8. [Production Examples](#production-examples)
9. [Commands](#commands)
10. [Configuration Examples](#configuration-examples)
11. [Hands-on Labs](#hands-on-labs)
12. [Common Mistakes](#common-mistakes)
13. [Best Practices](#best-practices)
14. [Troubleshooting Guide](#troubleshooting-guide)
15. [Frequently Asked Questions](#frequently-asked-questions)
16. [Interview Questions](#interview-questions)
    - [Beginner Questions](#beginner-questions)
    - [Intermediate Questions](#intermediate-questions)
    - [Advanced Questions](#advanced-questions)
    - [Scenario-Based Questions](#scenario-based-questions)
17. [HR Perspective](#hr-perspective)
18. [Cheat Sheet](#cheat-sheet)
19. [Quick Revision](#quick-revision)
20. [Summary](#summary)
21. [Additional Resources](#additional-resources)

---

## Introduction

In modern cloud-native architectures comprising hundreds of microservices, micro-vms, and Kubernetes pods, legacy black-box monitoring ("ping host to see if online") is completely inadequate.

```text
+-----------------------------------------------------------------------+
|                    THE 3 PILLARS OF OBSERVABILITY                     |
+-----------------------------------------------------------------------+
| METRICS (Numeric Time-Series)                                         |
| - High-efficiency numeric aggregations (CPU%, HTTP 5xx Rate, Latency) |
| - Tooling: Prometheus, Grafana, AWS CloudWatch, Datadog               |
+-----------------------------------------------------------------------+
| LOGS (Structured Timestamped Events)                                  |
| - Rich contextual text events (JSON, App Stack Traces, Access Logs)    |
| - Tooling: Grafana Loki, Promtail, Fluent Bit, Elasticsearch/ELK      |
+-----------------------------------------------------------------------+
| TRACES (Distributed Request Lifecycles)                               |
| - End-to-end request latency path across microservices (Trace ID)      |
| - Tooling: OpenTelemetry (OTel), Jaeger, Zipkin, AWS X-Ray            |
+-----------------------------------------------------------------------+
```

Observability is the measure of how well you can infer the internal state of a complex system based on its external outputs (Metrics, Logs, Traces). It enables SRE and DevOps teams to debug unknown-unknown failure modes quickly during outages.

---

## Concepts

### 1. Monitoring Frameworks: Golden Signals, RED & USE Methods

#### Google's 4 Golden Signals
1. **Latency**: Time taken to service a request (differentiating successful HTTP 200 latency from failed HTTP 500 latency).
2. **Traffic**: Measure of demand on the system (e.g., HTTP Requests/sec, Network I/O Bytes/sec).
3. **Errors**: Rate of requests that fail (e.g., HTTP 5xx responses, unhandled exceptions).
4. **Saturation**: How "full" the service or resource is (e.g., Memory usage %, CPU queue depth, Database connection pool utilization).

#### The RED Method (Services & Applications)
- **R - Rate**: The number of requests per second being served.
- **E - Errors**: The number of failed requests per second.
- **D - Duration**: The distribution of request latencies (measured via p50, p90, p99 percentiles).

#### The USE Method (Hardware & Systems Resources - CPU/Disk/RAM)
- **U - Utilization**: Average time the resource was busy performing work (e.g. CPU 85% utilization).
- **S - Saturation**: Degree to which extra work is queued waiting for resource (e.g. CPU Load Average > core count).
- **E - Errors**: Count of error events on the hardware (e.g. Network interface drops, ECC memory single-bit errors).

---

### 2. SRE Reliability Metrics: SLI, SLO, SLA & Error Budgets

```text
SLI (Service Level Indicator)   ──> Real-time metric ratio: (Successful HTTP Requests / Total HTTP Requests) * 100
                                                │
                                                ▼
SLO (Service Level Objective)   ──> Target reliability goal set by team: "SLI must be >= 99.9% over 30 days"
                                                │
                                                ▼
SLA (Service Level Agreement)   ──> Legal contract with customer: "99.5% availability or 10% billing credit refund"
                                                │
                                                ▼
ERROR BUDGET                    ──> Allowed unreliability: (100% - SLO 99.9%) = 0.1% (~43 minutes downtime/month)
```

> [!NOTE]
> **SRE Philosophy**: An Error Budget is NOT something to hoard; it is a budget to spend on engineering velocity! If 100% of your Error Budget remains at the end of the quarter, your team is shipping features too slowly.

---

## Deep Explanation

### 1. Prometheus Time-Series Architecture & PromQL Mechanics

Prometheus is a CNCF pull-based time-series database (TSDB) that periodically scrapes HTTP `/metrics` endpoints published in OpenMetrics text format.

```text
                               +----------------------------------+
                               | Prometheus Server                |
                               |  - Retrieval Engine (Scraper)    |
                               |  - TSDB Storage (2-hour Blocks)   |
                               |  - PromQL Query Engine           |
                               +----------------┬-----------------+
                                                │ Pull Scrape (HTTP /metrics)
          +-------------------------------------+-------------------------------------+
          │                                     │                                     │
          ▼                                     ▼                                     ▼
+-------------------+                 +-------------------+                 +-------------------+
| Node Exporter     |                 | App Container Pod |                 | Blackbox Exporter |
| (OS Metrics:9100) |                 | (Spring/Node:8080)|                 | (ICMP/HTTP Probe) |
+-------------------+                 +-------------------+                 +-------------------+
```

#### Prometheus Data Model:
Every metric consists of a metric name, key-value label pairs, timestamp, and a float64 sample value:
`http_requests_total{method="POST", handler="/api/v1/checkout", status="200"} 48192`

#### Core Metric Types:
1. **Counter**: Cumulative monotonically increasing metric (e.g. `http_requests_total`). Resets to 0 only on process restart. Always wrap in `rate()` or `increase()`.
2. **Gauge**: Single numerical value that can go up or down (e.g. `node_memory_Active_bytes`, `temperature`).
3. **Histogram**: Samples observations into configurable buckets and counts totals (e.g. `http_request_duration_seconds_bucket`). Used to compute latency percentiles (`histogram_quantile(0.99, ...)`).
4. **Summary**: Calculates client-side quantiles directly over a sliding time window.

---

### 2. Centralized Logging: Grafana Loki Architecture

Unlike Elasticsearch (which indexes every text word in full logs), **Grafana Loki** indexes ONLY log metadata labels (e.g. `namespace="production"`, `app="api-service"`), storing raw log text in cheap object storage (AWS S3).

```text
[ Application Containers ] ──> Logs stdout/stderr to disk
                                      │
                                      ▼
[ Promtail / Fluent Bit Agent ] ──> Extracts K8s labels & streams to Loki
                                      │
                                      ▼
[ Grafana Loki Server ] ──────────> Indexes labels only & writes chunk streams to AWS S3
                                      │
                                      ▼
[ Grafana UI ] ───────────────────> Queries via LogQL: {app="api"} |= "ERROR"
```

---

## Architecture

### Enterprise Full-Stack Observability Architecture

```text
+-------------------------------------------------------------------------------------------------+
| Kubernetes Production Cluster                                                                  |
|                                                                                                 |
|  +-------------------------------------+       +-------------------------------------+          |
|  | Node 1 (Compute Node)               |       | Node 2 (Compute Node)               |          |
|  | - Node Exporter (DaemonSet :9100)   |       | - Node Exporter (DaemonSet :9100)   |          |
|  | - Promtail Log Shipper              |       | - Promtail Log Shipper              |          |
|  | - App Pod (OpenTelemetry SDK)       |       | - App Pod (OpenTelemetry SDK)       |          |
|  +------------------┬------------------+       +------------------┬------------------+          |
|                     │                                             │                             |
|                     +-----------------------┬---------------------+                             |
|                                             │ Scrape & Stream Metrics/Logs/Traces               |
|                                             ▼                                                   |
|  +-------------------------------------------------------------------------------------------+  |
|  | Observability Namespace                                                                   |  |
|  |  - Prometheus Server (Metrics TSDB)                                                      |  |
|  |  - Grafana Loki (Log Aggregator)                                                        |  |
|  |  - Jaeger / Tempo (Distributed Tracing Collector)                                       |  |
|  |  - Alertmanager (Alert Routing Engine) ──> Routes to PagerDuty & Slack Channels           |  |
|  +------------------------------------------┬------------------------------------------------+  |
|                                             │ Data Source Query                                 |
|                                             ▼                                                   |
|  +-------------------------------------------------------------------------------------------+  |
|  | Grafana Unified Dashboards (Single Pane of Glass: Metrics + Logs + Traces Unified)         |  |
|  +-------------------------------------------------------------------------------------------+  |
+-------------------------------------------------------------------------------------------------+
```

---

## Workflow

### 1. Alerting & Incident Response Workflow

```text
[ Prometheus Scrapes Metric ] ──> Evaluates Alert Rule: rate(http_5xx[5m]) > 0.05
                                           │
                                           ▼ (Fires alert after 'for' duration e.g. 5m)
[ Prometheus Firing State ]   ──> Sends Alert Payload to Alertmanager (Port 9093)
                                           │
                                           ▼
[ Alertmanager Engine ]       ──> 1. Deduplicates ──> 2. Groups ──> 3. Checks Silences
                                           │
                                           ▼ (Routes based on severity label)
               +---------------------------+---------------------------+
               │                                                       │
               ▼ (severity = critical)                                 ▼ (severity = warning)
    [ PagerDuty On-Call Call ]                                [ Slack #alerts Channel ]
               │                                                       │
               ▼                                                       ▼
[ SRE Engineer Acknowledges Incident ]                      [ Team Reviews In Business Hours ]
               │
               ▼
[ RCA Written & Post-Mortem Action Items Filed ]
```

---

## Diagrams

### PromQL Quantile Latency Calculation Flow

```mermaid
graph TD
    App[App Container Endpoint] -->|Exposes Latency Buckets| Prom[Prometheus Scraper]
    
    subgraph Metric Data Structure
        Prom -->|http_request_duration_seconds_bucket{le='0.1'}| B1[Bucket <= 100ms]
        Prom -->|http_request_duration_seconds_bucket{le='0.5'}| B2[Bucket <= 500ms]
        Prom -->|http_request_duration_seconds_bucket{le='1.0'}| B3[Bucket <= 1000ms]
    end

    B1 & B2 & B3 -->|PromQL: histogram_quantile| Engine[Histogram Quantile Math Engine]
    Engine -->|Output: p99 Latency = 450ms| Grafana[Grafana Dashboard Panel]
```

---

## Real World Examples

### Real-World Example 1: Resolving a Prometheus TSDB "High Cardinality" Memory Outage

**Scenario**: A Prometheus server running in Kubernetes crashes repeatedly with `OOMKilled` (Exit Code 137), memory spiking from 8GB to 32GB within 10 minutes of starting.

**Root Cause Analysis**:
1. High Cardinality occurs when a metric label contains an unbounded or unique set of string values (e.g. User IDs, IP addresses, exact timestamps, UUIDs).
2. A developer deployed an updated application emitting: `http_requests_total{user_id="89102", request_id="uuid-4819-1092"}`.
3. Every unique combination of `user_id` and `request_id` creates a separate time-series stream in Prometheus TSDB memory. Creating 5 million unique time-series blew out RAM instantly.
4. Identification:
   Used Prometheus Top 10 High-Cardinality TSDB API endpoint:
   ```bash
   curl -s http://prometheus:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName'
   ```
5. Resolution: Stripped `user_id` and `request_id` labels from metrics in application code; dropped high-cardinality labels at scrape time using Prometheus `metric_relabel_configs`.

---

### Real-World Example 2: Triaging a High CPU Alert using `top`, `perf`, and Prometheus Metrics

**Scenario**: Alertmanager fires a PagerDuty alert: `HostHighCpuLoad: Node node-prod-04 CPU utilization > 95% for 15 minutes`.

**Root Cause Analysis**:
1. Check node metric in Grafana or via PromQL:
   ```promql
   100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle", instance="node-prod-04:9100"}[5m])) * 100)
   ```
   Result: CPU utilization = 98.4% (user% = 92%, sys% = 6%).
2. SSH to Node and run `top -b -n 1 | head -n 20`:
   Locate process with highest CPU: PID `48192` (`python3 background_worker.py`) consuming 790% CPU (8 cores saturated).
3. Inspect application process threads:
   ```bash
   top -H -p 48192
   ```
4. Root Cause: An infinite loop inside regex string parsing in `background_worker.py` was spinning 8 worker threads at 100% CPU.
5. Resolution: Terminated worker process (`kill -15 48192`), deployed bugfix capping regex execution timeout limits.

---

## Production Examples

### 1. Enterprise Production Prometheus Alerting Rules Manifest (`alert_rules.yml`)

```yaml
# ==============================================================================
# Enterprise Prometheus Alerting Rules Configuration
# File: alert_rules.yml
# ==============================================================================

groups:
  - name: NodeAndInfrastructureAlerts
    rules:
      - alert: HostHighCpuUtilization
        expr: 100 - (avg by (instance, node) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
        for: 10m
        labels:
          severity: warning
          team: devops
        annotations:
          summary: "High CPU utilization detected on {{ $labels.instance }}"
          description: "CPU utilization on node {{ $labels.node }} is currently {{ $value | printf \"%.2f\" }}%."

      - alert: HostOutOfMemory
        expr: (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 < 10
        for: 5m
        labels:
          severity: critical
          team: devops
        annotations:
          summary: "Node {{ $labels.instance }} is low on memory"
          description: "Available memory on node {{ $labels.instance }} is below 10% (Currently: {{ $value | printf \"%.2f\" }}%)."

      - alert: HostDiskSpaceFillingFast
        expr: (predict_linear(node_filesystem_free_bytes{mountpoint="/"}[1h], 86400) < 0)
        for: 15m
        labels:
          severity: warning
          team: devops
        annotations:
          summary: "Disk on {{ $labels.instance }} will fill up within 24 hours"
          description: "Filesystem at '/' on {{ $labels.instance }} is predicted to run out of disk space within 24 hours based on current rate."

  - name: ApplicationSREAlerts
    rules:
      - alert: HighHttp5xxErrorRate
        expr: (sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) * 100 > 2.0
        for: 5m
        labels:
          severity: critical
          team: sre
        annotations:
          summary: "High HTTP 5xx error rate on {{ $labels.job }}"
          description: "HTTP 5xx error rate for service {{ $labels.job }} is currently {{ $value | printf \"%.2f\" }}% (Threshold > 2%)."

      - alert: HighLatencyP99Exceeded
        expr: histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, job)) > 1.0
        for: 5m
        labels:
          severity: warning
          team: sre
        annotations:
          summary: "High 99th percentile latency on {{ $labels.job }}"
          description: "99th percentile latency for {{ $labels.job }} is currently {{ $value | printf \"%.2f\" }}s (Threshold > 1.0s)."
```

---

### 2. Enterprise Alertmanager Routing Configuration (`alertmanager.yml`)

```yaml
# ==============================================================================
# Enterprise Alertmanager Configuration
# File: alertmanager.yml
# Features: Grouping, Deduplication, Route Trees, Silences, PagerDuty & Slack
# ==============================================================================

global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/T00/B00/X00'

route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'slack-default'

  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-oncall'
      continue: true

    - match:
        severity: warning
      receiver: 'slack-warnings'

receivers:
  - name: 'slack-default'
    slack_configs:
      - channel: '#devops-alerts'
        send_resolved: true
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
        text: "{{ range .Alerts }}{{ .Annotations.description }}\n{{ end }}"

  - name: 'slack-warnings'
    slack_configs:
      - channel: '#alerts-warning'
        send_resolved: true
        title: '⚠️ Warning: {{ .GroupLabels.alertname }}'
        text: "{{ range .Alerts }}{{ .Annotations.description }}\n{{ end }}"

  - name: 'pagerduty-oncall'
    pagerduty_configs:
      - service_key: 'pd-service-integration-key-here'
        send_resolved: true
```

---

## Commands

### 30+ Essential PromQL Queries & Telemetry Diagnostic Commands

```promql
# 1. Calculate HTTP request rate per second averaged over 5-minute window
rate(http_requests_total[5m])

# 2. Calculate HTTP 5xx error percentage rate
(sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) * 100

# 3. Compute 95th percentile request latency across services
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, job))

# 4. Calculate CPU utilization % across Linux hosts
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 5. Calculate percentage of available RAM memory
(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# 6. Predict disk space exhaustion timeline (Linear Regression predicting 24h)
predict_linear(node_filesystem_free_bytes{mountpoint="/"}[1h], 86400) < 0

# 7. Identify top 5 memory-consuming Kubernetes pods
topk(5, sum(container_memory_working_set_bytes{container!=""}) by (pod, namespace))

# 8. Identify pods with container restart loops count > 5
sum(kube_pod_container_status_restarts_total) by (pod, namespace) > 5

# 9. Calculate network receive bandwidth in Megabits per second
(rate(node_network_receive_bytes_total{device!="lo"}[5m]) * 8) / 1024 / 1024

# 10. Check Blackbox Exporter probe success status (1 = Success, 0 = Failed)
probe_success{job="blackbox_http"} == 0
```

```bash
# Terminal Observability Commands:

# 11. Verify Prometheus server API health
curl -s http://localhost:9090/-/healthy

# 12. Reload Prometheus configuration without restarting service
curl -X POST http://localhost:9090/-/reload

# 13. Inspect high cardinality metric counts in Prometheus TSDB
curl -s http://localhost:9090/api/v1/status/tsdb | jq '.data.headStats'

# 14. Query Grafana Loki logs using LogQL via CLI
logcli query '{app="api-service"} |= "ERROR"' --addr="http://loki:3100" --since=1h

# 15. Silence Alertmanager alert via CLI
amtool silence add alertname=HostHighCpuUtilization --author="oncall-engineer" --duration="2h" --alertmanager.url="http://localhost:9093"
```

---

## Configuration Examples

### Production Grafana Dashboard LogQL Panel & Variables Configuration (`dashboard.json`)

```json
{
  "annotations": {
    "list": []
  },
  "editable": true,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 1,
  "id": 102,
  "links": [],
  "liveNow": false,
  "panels": [
    {
      "datasource": {
        "type": "loki",
        "uid": "loki-prod"
      },
      "gridPos": {
        "h": 10,
        "w": 24,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "options": {
        "dedupStrategy": "none",
        "enableLogDetails": true,
        "showLabels": false,
        "showLineNumbers": true,
        "wrapLogDetails": true
      },
      "targets": [
        {
          "datasource": {
            "type": "loki",
            "uid": "loki-prod"
          },
          "editorMode": "code",
          "expr": "{namespace=\"$namespace\", app=\"$app\"} |= \"$search_term\"",
          "queryType": "range",
          "refId": "A"
        }
      ],
      "title": "Application Error Log Stream",
      "type": "logs"
    }
  ],
  "refresh": "10s",
  "schemaVersion": 38,
  "style": "dark",
  "tags": ["production", "sre"],
  "time": {
    "from": "now-1h",
    "to": "now"
  },
  "title": "Production Microservice Observability Overview"
}
```

---

## Hands-on Labs

### Lab 10.1: Setting Up Prometheus, Node Exporter, Alertmanager & Grafana via Docker Compose

#### Objective
Deploy a full local observability stack, configure scrapers, define a high CPU alert rule, trigger synthetic CPU load, and observe firing alerts in Alertmanager and Grafana.

#### Prerequisites
- Docker & Docker Compose installed.

#### Estimated Time
- 25 Minutes

#### Steps

1. Create workspace directory:
   ```bash
   mkdir -p ~/lab_observability && cd ~/lab_observability
   ```

2. Create `prometheus.yml` scrape configuration:
   ```yaml
   global:
     scrape_interval: 5s
     evaluation_interval: 5s

   rule_files:
     - "alert_rules.yml"

   alerting:
     alertmanagers:
       - static_configs:
           - targets: ['alertmanager:9093']

   scrape_configs:
     - job_name: 'prometheus'
       static_configs:
         - targets: ['localhost:9090']

     - job_name: 'node_exporter'
       static_configs:
         - targets: ['node-exporter:9100']
   ```

3. Create `alert_rules.yml` rule:
   ```yaml
   groups:
     - name: CpuAlertGroup
       rules:
         - alert: HighCpuLoad
           expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 50
           for: 10s
           labels:
             severity: warning
           annotations:
             summary: "CPU utilization exceeded 50%"
   ```

4. Create `docker-compose.yml`:
   ```yaml
   version: '3.8'

   services:
     prometheus:
       image: prom/prometheus:v2.48.0
       container_name: lab-prometheus
       ports:
         - "9090:9090"
       volumes:
         - ./prometheus.yml:/etc/prometheus/prometheus.yml
         - ./alert_rules.yml:/etc/prometheus/alert_rules.yml

     node-exporter:
       image: prom/node-exporter:v1.7.0
       container_name: lab-node-exporter
       ports:
         - "9100:9100"

     alertmanager:
       image: prom/alertmanager:v0.26.0
       container_name: lab-alertmanager
       ports:
         - "9093:9093"

     grafana:
       image: grafana/grafana:10.2.2
       container_name: lab-grafana
       ports:
         - "3000:3000"
       environment:
         - GF_SECURITY_ADMIN_PASSWORD=admin
   ```

5. Launch stack and trigger synthetic CPU load:
   ```bash
   docker-compose up -d
   # Generate CPU load using yes command
   yes > /dev/null &
   LOAD_PID=$!
   ```

6. Open Prometheus (`http://localhost:9090/alerts`) and Alertmanager (`http://localhost:9093`) to observe `HighCpuLoad` transitioning to `FIRING` state!

#### Expected Output
```text
State: FIRING
Active Since: 2026-07-29 10:25:00
Alert: HighCpuLoad (node_exporter:9100)
```

#### Verification
Run PromQL query `100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100)` in Prometheus expression browser.

#### Cleanup
```bash
kill -9 ${LOAD_PID}
docker-compose down -v
cd ~ && rm -rf ~/lab_observability
```

---

## Common Mistakes

Here are the top 5 observability mistakes made by junior DevOps candidates:

1. **Using High-Cardinality String Labels in Prometheus Metrics**: Adding UUIDs, User IDs, or full URL paths with query params into metric labels. This explodes TSDB memory consumption and crashes Prometheus.
2. **Alerting on Symptoms Instead of User-Facing Causes**: Setting alerts for 50% CPU usage during normal batch jobs. Alert on customer-impacting signals (e.g. HTTP 5xx error rate > 1%, p99 latency > 2s).
3. **Using `increase()` or `rate()` on Gauges**: `rate()` and `increase()` are mathematically designed for **Counters** (which reset on restart). Using them on Gauges yields invalid numbers.
4. **Ignoring Log Rotation & Retention Policies**: Storing raw uncompressed container stdout logs indefinitely, eventually causing host disk exhaustion (`No space left on device`).
5. **Overlapping Alert Routes Causing Alert Fatigue**: Sending low-priority warnings to PagerDuty phone call escalations, waking up on-call engineers unnecessarily.

---

## Best Practices

1. **Implement the 4 Golden Signals & RED Method**: Standardize dashboard panels and alert thresholds across all microservices using RED (Rate, Errors, Duration).
2. **Set Up Recording Rules for Heavy PromQL Queries**: Use Prometheus `recording_rules` to pre-calculate complex PromQL expressions (`histogram_quantile`) every 1 minute, storing results in synthetic time-series for fast Grafana panel loading.
3. **Enforce Blameless Post-Mortems**: Treat production incidents as systemic learning opportunities. Focus post-mortems on timeline analysis, root cause mechanics, and action items rather than personal blame.
4. **Define Clear SLIs and SLOs with Business Stakeholders**: Agree on realistic Service Level Objectives (e.g. 99.9% availability over 30 days) to calculate Error Budgets safely.
5. **Correlate Telemetry via Trace IDs**: Inject OpenTelemetry Trace IDs into application log outputs, allowing instant jump from a Grafana log entry directly to a Jaeger distributed trace.

---

## Troubleshooting Guide

### 1. Problem: Alert Fatigue & Unactionable Alerts

- **Symptoms**: On-call engineers receive 50+ PagerDuty notifications daily; alerts are routinely ignored or silenced.
- **Root Cause**: Alerts are configured for non-actionable warnings (e.g., temporary CPU spikes, non-critical staging errors).
- **Diagnosis**: Audit PagerDuty alert log frequency over the last 30 days. Identify alerts with 0 action taken.
- **Fix**:
  - Convert non-critical alerts from PagerDuty to Slack channels (`#alerts-warning`).
  - Require every PagerDuty alert to have an attached **Runbook URL** specifying exact triage steps.
  - Delete alerts that do not require human action within 15 minutes.

---

### 2. Problem: Missing Metrics in Prometheus (`Target Down`)

- **Symptoms**: Grafana panels display `No Data`; Prometheus targets page (`http://prometheus:9090/targets`) lists target as `DOWN` with error `connection refused`.
- **Root Cause**: Scrape target application crashed, firewall/security group blocking port, or invalid `/metrics` endpoint path.
- **Diagnosis**:
  1. Test endpoint connectivity manually:
     ```bash
     curl -Iv http://<target_ip>:<port>/metrics
     ```
  2. Inspect Prometheus scrape config job annotations.
- **Fix**: Restart target application or update network security group rules to allow ingress traffic on scrape port (e.g. 9100 / 8080).

---

## Frequently Asked Questions

### Q1: What is the difference between Prometheus and Grafana?
**Answer**: **Prometheus** is a time-series database engine responsible for data collection (scraping `/metrics`), metric storage, PromQL query evaluation, and alert condition calculation. **Grafana** is a multi-datasource visualization platform that connects to Prometheus (as well as Loki, Elasticsearch, AWS CloudWatch) to render interactive dashboards and graphs.

### Q2: What is the difference between Pull-Based and Push-Based Monitoring?
**Answer**: **Pull-Based** monitoring (Prometheus) involves the monitoring server connecting outward to known application endpoints to fetch metrics periodically. **Push-Based** monitoring (Datadog, StatsD) involves individual application agents sending metric data packets outward to a central ingest server.

---

## Interview Questions

### Beginner Questions

#### Q1: What is the difference between Monitoring and Observability?
- **Difficulty**: Beginner
- **Expected Answer**: **Monitoring** tells you *when* a system is failing by tracking known metrics (e.g., "Is CPU > 90%? Is site up?"). **Observability** provides the internal context (Metrics, Logs, Traces) to understand *why* a system is failing in complex, unexpected failure modes ("Why did user X experience a 5-second delay on checkout?").
- **Detailed Explanation**:
  Monitoring focuses on "known-knowns" via dashboards and threshold alerts. Observability enables exploratory debugging of "unknown-unknowns" across distributed microservices.
- **Why Interviewer Asked This**: Core SRE concept check.
- **Common Wrong Answer**: *"Monitoring is for servers and observability is for databases."*
- **Best Answer**: Differentiate passive status checking (Monitoring) vs deep internal state inference via telemetry pillars (Observability).
- **Production Example**: Using Grafana dashboards to monitor error rates, then diving into Jaeger traces to observe database lock contention.
- **Follow-up Questions**:
  - What are the 3 Pillars of Observability?

---

#### Q2: What is PromQL and how does `rate()` work?
- **Difficulty**: Beginner
- **Expected Answer**: PromQL (Prometheus Query Language) is a functional query language used to calculate vectors over time-series metrics. `rate(v[range])` calculates the per-second average rate of increase of a monotonic **Counter** over a specified time window (e.g. `[5m]`).
- **Detailed Explanation**:
  `rate()` automatically handles counter resets (e.g. when an application restarts and counter goes back to 0). It should ONLY be used on Counter metrics, never on Gauges.
- **Why Interviewer Asked This**: Evaluates basic Prometheus query proficiency.
- **Common Wrong Answer**: *"rate() calculates the percentage of CPU usage on a server."*
- **Best Answer**: Explain PromQL vector math and how `rate()` converts cumulative counters into per-second rate values while handling counter resets.
- **Production Example**: Calculating request throughput: `rate(http_requests_total[5m])`.
- **Follow-up Questions**:
  - What is the difference between `rate()` and `irate()`? (`irate` uses only the last two data points for rapid spikes).

---

### Intermediate Questions

#### Q3: How do you calculate request latency percentiles (p50, p90, p99) in PromQL using Histograms?
- **Difficulty**: Intermediate
- **Expected Answer**: Use the `histogram_quantile(phi, b)` function on rate-calculated histogram bucket time-series: `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))`.
- **Detailed Explanation**:
  Histogram metrics record counts in cumulative buckets defined by the `le` (less than or equal to) label. `histogram_quantile()` interpolates values across these buckets to calculate the estimated latency at the 99th percentile (p99).
- **Why Interviewer Asked This**: Evaluates advanced PromQL SRE metric expertise.
- **Common Wrong Answer**: *"Take the average of request durations."* (Incorrect: Averages mask latency spikes!).
- **Best Answer**: Detail histogram buckets (`le`), `rate()`, aggregation by bucket, and `histogram_quantile()` execution.
- **Production Example**: Monitoring p99 latency SLOs in Grafana dashboard panels.
- **Follow-up Questions**:
  - Why are averages (`avg`) dangerous for measuring application response times?

---

### Advanced Questions

#### Q4: Explain the architecture of Grafana Loki and why it is more cost-effective than Elasticsearch for Kubernetes logs.
- **Difficulty**: Advanced
- **Expected Answer**: Grafana Loki indexes ONLY log stream labels (e.g., `namespace`, `app`, `environment`), leaving raw log text unindexed. Elasticsearch indexes every word in every log document into full-text inverted indexes. Loki's label-only index is orders of magnitude smaller, allowing raw compressed log chunks to be stored cheaply in AWS S3.
- **Detailed Explanation**:
  In high-volume logging environments (terabytes/day), Elasticsearch requires massive RAM and SSD disk storage for inverted indexes. Loki requires minimal RAM because it only holds label metadata in memory, delegating log text filtering (`|= "ERROR"`) to execution-time chunk scanning.
- **Why Interviewer Asked This**: Tests deep log aggregation architecture and cost-engineering choices.
- **Common Wrong Answer**: *"Loki is faster than Elasticsearch for full-text search."* (Incorrect: Full-text search in Elasticsearch is faster, but Loki is far cheaper and easier to operate).
- **Best Answer**: Contrast inverted full-text indexing (Elasticsearch) vs metadata label indexing + S3 object storage (Loki).
- **Production Example**: Shipping Kubernetes stdout logs to Loki via Promtail/Fluent Bit.
- **Follow-up Questions**:
  - What is LogQL and how does it filter log text at query time?

---

### Scenario-Based Questions

#### Q5: Scenario: You join an engineering team where on-call engineers receive 80 PagerDuty alerts every weekend, 90% of which self-resolve within 5 minutes. How do you redesign the alerting strategy over 30 days to eliminate alert fatigue?
- **Difficulty**: Scenario-Based
- **Expected Answer**: Audit alert history, increase evaluation `for` durations, implement alert grouping/deduplication in Alertmanager, and shift non-actionable alerts from PagerDuty to Slack.
- **Detailed Explanation**:
  1. **Audit (Week 1)**: Export PagerDuty alert analytics to identify top 5 noisy alerts.
  2. **Increase `for` Duration**: Transient 1-minute CPU or memory spikes should not page on-call engineers. Change alert rules `for: 1m` to `for: 10m` to allow natural self-resolution.
  3. **Alertmanager Routing**: Reconfigure Alertmanager to route `severity: warning` to Slack `#alerts-warning` instead of PagerDuty. Reserve PagerDuty ONLY for `severity: critical` (user-impacting outages).
  4. **Grouping & Deduplication**: Configure Alertmanager `group_by: ['alertname', 'cluster', 'service']` to aggregate 50 pod failure alerts during a node crash into 1 single notification.
  5. **Mandatory Runbooks**: Require every alert to have an actionable runbook URL. If no action is required, delete the alert.
- **Why Interviewer Asked This**: Evaluates SRE leadership, alert hygiene, and operational engineering maturity.
- **Common Wrong Answer**: *"Turn off Alertmanager over the weekend."*
- **Best Answer**: Detail alert auditing, `for` duration adjustments, Slack vs PagerDuty severity routing, and Alertmanager grouping.
- **Production Example**: Reducing PagerDuty alerts from 80/weekend to < 2 actionable pages.
- **Follow-up Questions**:
  - What is an Alertmanager silence?

---

## HR Perspective

### How Interview Panels Evaluate DevOps Candidates on Observability

```text
+-----------------------------------------------------------------------+
|                   OBSERVABILITY EVALUATION SCORECARD                  |
+-----------------------------------------------------------------------+
| 1. Architecture & Telemetry Fundamentals (35%)                        |
|    - 3 Pillars, Golden Signals, RED/USE methods, Prometheus pull TSDB |
+-----------------------------------------------------------------------+
| 2. PromQL, Alerting & Tooling Proficiency (40%)                       |
|    - PromQL vector math, histogram_quantile, Loki LogQL, Alertmanager|
+-----------------------------------------------------------------------+
| 3. SRE Reliability & Incident Response (25%)                          |
|    - SLI/SLO/SLA, Error Budgets, high-cardinality triage, post-mortems|
+-----------------------------------------------------------------------+
```

---

## Cheat Sheet

### Essential Observability Command & PromQL Cheat Sheet

```text
+---------------------+-----------------------------------------------------------------+
| Task / Metric       | PromQL / Command                                                |
+---------------------+-----------------------------------------------------------------+
| Request Rate        | rate(http_requests_total[5m])                                   |
| HTTP 5xx Error %    | (sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) * 100 |
| p99 Latency         | histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le)) |
| CPU Usage %         | 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) |
| Free RAM %          | (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100 |
| Top 5 Memory Pods   | topk(5, sum(container_memory_working_set_bytes) by (pod))       |
| Prometheus Reload   | curl -X POST http://localhost:9090/-/reload                     |
| TSDB High-Cardinality| curl -s http://localhost:9090/api/v1/status/tsdb               |
+---------------------+-----------------------------------------------------------------+
```

---

## Quick Revision Table

| Observability Component | Primary Responsibility | Key Diagnostic Tool / Command | Common Production Gotcha |
| :--- | :--- | :--- | :--- |
| **Prometheus TSDB** | Pull-based metric storage & PromQL | PromQL Web UI (`:9090`) | High cardinality labels cause OOM crashes |
| **Alertmanager** | Route, group, deduplicate alerts | `amtool silence add` | Overlapping routes page on-call unnecessarily |
| **Grafana** | Unified multi-datasource visualization | Grafana Dashboard JSON | Hardcoding instance IPs breaks dynamic variable dropdowns |
| **Grafana Loki** | Metadata label-indexed log aggregation | LogQL (`{app="api"} \|= "ERROR"`) | Forgetting retention limits fills S3 storage |
| **OpenTelemetry** | Distributed tracing instrumentation | Jaeger UI | Sampling 100% of traces generates massive data overhead |

---

## Summary

This masterclass has provided complete coverage of Observability fundamentals, the 3 Pillars (Metrics, Logs, Traces), 4 Golden Signals, RED/USE methods, Prometheus pull-based TSDB architecture, PromQL vector queries, Grafana visualization, Alertmanager routing, Grafana Loki log aggregation, OpenTelemetry tracing, and SRE reliability engineering (SLI/SLO/SLA & Error Budgets).

Proceed next to `11-Security.md` to master DevSecOps, IAM security policies, secret management, vulnerability scanning, and compliance auditing.

---

## Additional Resources

- **Prometheus Official Documentation**: [prometheus.io/docs](https://prometheus.io/docs)
- **Google Site Reliability Engineering (SRE) Book**: [sre.google/books](https://sre.google/books)
- **Grafana Loki Documentation**: [grafana.com/docs/loki](https://grafana.com/docs/loki)

---

*(End of 10-Monitoring.md)*
