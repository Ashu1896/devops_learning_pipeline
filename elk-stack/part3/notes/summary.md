# ELK Stack - Part 3 - Technical Study Guide & Notes

# ELK Stack Production SRE, Diagnostics, & Incident Runbooks (Part 3/3)

---

## 1. Part Introduction and Scope

This guide covers Day-2 operations, Site Reliability Engineering (SRE), deep diagnostics, incident management, and automated remediation for the Elastic Stack (Elasticsearch, Logstash, Kibana, Filebeat).

### In-Scope Topics
* **Meta-Observability**: Monitoring the health, performance, and resource usage of the ELK cluster.
* **Diagnostics & Deep Inspection**: Node state inspection, thread pool profiling, Lucene segment analysis, and memory circuit breaker diagnostics.
* **Production Alerting Engine**: Production-ready Prometheus alerting rules (`PrometheusRule` manifests) for real-time failure detection.
* **Incident Runbooks & RCAs**: Step-by-step incident response runbooks for common cluster issues (Write Rejections, Cluster RED State, OOM Kills, Disk Flood Stage Blockades).
* **Automated Remediation & Tuning**: Kernel-level tuning, JVM Garbage Collector (G1GC) tuning, and infrastructure-as-code automation using Ansible and Terraform.

---

## 2. Why SRE & Diagnostic Mastery is Critical for High-Availability Systems

In high-throughput enterprise environments, the ELK stack acts as the core telemetry backbone. A failure in the logging pipeline blinds SRE teams, impairs security detection systems (SIEM), and violates compliance mandates (HIPAA, PCI-DSS, SOC2).

```
                      +-----------------------------+
                      |   Telemetry Ingest Spikes   |
                      +--------------+--------------+
                                     |
                                     v
+------------------------------------+------------------------------------+
|                      Unprotected Infrastructure                         |
|                                                                         |
|  Log Spikes --> Thread Pool Exhaustion --> Unhandled Memory Pressures   |
|                                                                         |
|  --> Cascading Garbage Collection (GC) STW Delays                       |
|                                                                         |
|  --> Node Heartbeat Timeout --> Master Drops Node                       |
|                                                                         |
|  --> Massive Shard Re-allocation Storm --> Severe Disk & Network I/O    |
|                                                                         |
|  --> Complete Cluster Outage (RED State & Systemic Data Loss)           |
+-------------------------------------------------------------------------+
```

### Key Failure Modes
1. **Cascade Failures via Shard Storms**: When a saturated node drops out due to a Garbage Collection (GC) Stop-The-World (STW) pause, the active Master node marks its shards as unassigned and instantly initiates network-heavy shard replication across remaining nodes. This extra load triggers memory spikes on surviving nodes, causing them to crash in a cascading failure.
2. **Field Data & In-Flight Memory Exhaustion**: Unindexed text aggregations or massive query responses bypass standard memory checks, tripping the `Parent` circuit breaker or triggering `java.lang.OutOfMemoryError: Java heap space`.
3. **Data Loss & Backpressure Failures**: If Logstash or Elasticsearch experiences write rejections (`EsRejectedExecutionException`), upstream agents (Filebeat/Vector) fill their local disk buffers. If unaddressed, this leads to log dropping at the edge.

---

## 3. Real-World Enterprise Use Cases

### Scenario A: Massive Log Ingest Spike During Cyber Friday (Retail Enterprise)
* **Scale**: 450,000 log lines/sec ingest; 120-node Hot-Warm Elasticsearch cluster.
* **Incident**: An unannounced marketing push caused a 12x surge in application logs. Elasticsearch write thread pools (`write`) overflowed, triggering `EsRejectedExecutionException` across 40 Hot nodes. Filebeat disk buffers filled up on 5,000 Edge K8s pods within 15 minutes.
* **SRE Diagnostics Applied**:
  1. Identified queue exhaustion using `GET /_cat/thread_pool/write?v&s=queue:desc`.
  2. Measured Lucene indexing throttle via `GET /_nodes/stats/indexing,indices`.
  3. Deployed a dynamic dynamic mapping rule and adjusted `index.refresh_interval` from `1s` to `30s` across targeted active indices.
* **Outcome**: Ingest throughput doubled per node, clearing the thread pool queue within 8 minutes without scaling out hardware.

### Scenario B: Multi-Region Split-Brain Risk & EBS I/O Throttling (FinTech Platform)
* **Scale**: 3-AZ AWS Deployment (us-east-1a, 1b, 1c), 200 TB storage, Elastic 8.x with Dedicated Master Nodes.
* **Incident**: Network partition between `us-east-1a` and `us-east-1b` coincided with AWS EBS gp3 I/O throttling on two master-eligible nodes, causing consensus delays. The cluster status dropped to `RED` due to unassigned primary shards.
* **SRE Diagnostics Applied**:
  1. Ran `GET /_cluster/allocation/explain` to identify the exact cause of allocation blockage (`no_valid_incoming_node`, `disk_watermark_high`).
  2. Applied cluster-level routing overrides: `cluster.routing.allocation.enable: "primaries"` to restore cluster health before balancing replicas.
  3. Restored missing primary shards from frozen tier snapshot repositories via automated API calls.
* **Outcome**: Restored write availability within 4 minutes, zero data loss, MTTR lowered by 75%.

---

## 4. Architecture Diagram: SRE Diagnostics & Control Loop

The diagram below shows how diagnostic telemetry flows from the core ELK infrastructure through Prometheus exporters, Prometheus, and Alertmanager, driving both SRE operator workflows and automated Kubernetes controllers.

```mermaid
graph TD
    subgraph K8s_Cluster["Production Kubernetes Cluster"]
        subgraph ELK_Core["Elasticsearch Cluster Engine"]
            ES_Master["Master Node (Dedicated)"]
            ES_Hot1["Data Node: Hot-1"]
            ES_Hot2["Data Node: Hot-2"]
            ES_Warm1["Data Node: Warm-1"]
        end

        subgraph Ingest_Pipeline["Log Processing Pipeline"]
            LS_1["Logstash Instance 1"]
            LS_2["Logstash Instance 2"]
            FB["Filebeat DaemonSet"]
        end

        subgraph Exporters["Observability Exporters"]
            ES_Exp["Elasticsearch Exporter (Port 9114)"]
            LS_Exp["Logstash Exporter (Port 9198)"]
            Node_Exp["Node Exporter (Port 9100)"]
        end
    end

    subgraph Monitoring_Control["SRE Monitoring & Automation Platform"]
        Prometheus["Prometheus HA Pair (Scrapes Exporters)"]
        AlertManager["Alertmanager Engine"]
        Grafana["Grafana Dashboards"]
        AutoRemediation["K8s Auto-SRE Controller / KEDA"]
    end

    subgraph Operations["Incident Response"]
        PagerDuty["PagerDuty Tier-1 SRE On-Call"]
        Runbook["Automated Incident Runbook execution"]
    end

    %% Internal Data & Metrics Flow
    FB -->|Log Streams| LS_1
    FB -->|Log Streams| LS_2
    LS_1 -->|Bulk Indexing API| ES_Hot1
    LS_2 -->|Bulk Indexing API| ES_Hot2

    %% Metrics Collection
    ES_Hot1 -.->|JMX/REST Stats| ES_Exp
    ES_Hot2 -.->|JMX/REST Stats| ES_Exp
    ES_Master -.->|Cluster Health API| ES_Exp
    LS_1 -.->|Pipeline API| LS_Exp
    LS_2 -.->|Pipeline API| LS_Exp
    ES_Hot1 -.->|Host OS Metrics| Node_Exp
    ES_Hot2 -.->|Host OS Metrics| Node_Exp

    %% Observability Scrape
    Prometheus -->|Scrapes Metrics| ES_Exp
    Prometheus -->|Scrapes Metrics| LS_Exp
    Prometheus -->|Scrapes Metrics| Node_Exp

    %% Visuals and Alerting
    Prometheus -->|Telemetry| Grafana
    Prometheus -->|Evaluates Rules| AlertManager
    AlertManager -->|Trigger Alert| PagerDuty
    AlertManager -->|Webhook Event| AutoRemediation
    AutoRemediation -->|Dynamic Scaling / Remediation API| ES_Core
    PagerDuty -->|Invokes| Runbook
```

---

## 5. Components Relating to SRE Diagnostics

### 1. Elasticsearch Internal Memory Circuit Breakers
To prevent Out-Of-Memory (OOM) failures, Elasticsearch features execution-level circuit breakers configured via JVM heap percentages:

| Circuit Breaker | Dynamic Setting Key | Default Limit | Purpose & SRE Diagnostic Target |
| :--- | :--- | :--- | :--- |
| **Parent** | `indices.breaker.total.use_real_memory` | `true` (95% default) | Tracks total JVM memory usage. If memory usage reaches 95%, it blocks new execution tasks. |
| **Fielddata** | `indices.breaker.fielddata.limit` | `40%` | Prevents unindexed field aggregations from overloading JVM heap. |
| **Request** | `indices.breaker.request.limit` | `60%` | Caps memory usage for request structures (e.g., aggregations, sorting). |
| **Inflight Requests**| `indices.breaker.inflight_requests.limit`| `100%` | Prevents network memory saturation from active incoming requests. |
| **Accounting** | `indices.breaker.accounting.limit` | `100%` | Limits memory retained by Lucene segment metadata after request completion. |

### 2. Elasticsearch Thread Pools
Elasticsearch allocates specific thread pools for different node tasks. Queue saturation directly triggers rejection exceptions.

* **`write` Thread Pool**: Processes bulk indexing operations. 
  * *Size*: Allocated as `Number of allocated processors`.
  * *Queue Limit*: Default `10000`. High backpressure causes rejections.
* **`search` Thread Pool**: Processes count, search, and suggest queries.
  * *Size*: Calculated as `(Allocated Processors * 3 / 2) + 1`.
  * *Queue Limit*: Default `1000`. High queue depth increases search latency.
* **`get` Thread Pool**: Processes single-document fetch operations.
  * *Size*: Allocated as `Number of allocated processors`. Queue Limit: `1000`.

### 3. Lucene Segment Merges & Refresh Engine
* **Refresh Operations**: Convert memory buffer contents into explicit Lucene read-only segments. Default interval is `1s`. High write throughput causes excessive small segment creation.
* **Segment Merging**: Background process that merges small segments into larger ones and purges soft-deleted documents. If system I/O cannot keep up with merging demands, Elasticsearch throttles bulk indexing to allow disk reads and writes to catch up.

---

## 6. Step-by-Step Production Implementation Guide

This section outlines deploying the `elasticsearch-exporter` on Kubernetes via Helm, configuring scrape configs, and setting up Prometheus monitoring targets.

### Step 1: Deploy Prometheus Elasticsearch Exporter via Helm
Execute the following Helm command to deploy the exporter configured for custom metrics scraping, basic authentication, and Prometheus endpoint metrics:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install elasticsearch-exporter prometheus-community/prometheus-elasticsearch-exporter \
  --namespace monitoring \
  --create-namespace \
  --set es.uri="https://logging-es-http.logging.svc.cluster.local:9200" \
  --set es.all=true \
  --set es.indices=true \
  --set es.shards=true \
  --set es.cluster_settings=true \
  --set es.indices_settings=true \
  --set es.ssl.enabled=true \
  --set es.ssl.caSecretName="es-cert-secret" \
  --set es.ssl.caFileName="ca.crt" \
  --set secret.enabled=true \
  --set secret.username="prometheus_monitoring_user" \
  --set secret.password="ComplexProductionPassword123!" \
  --set serviceMonitor.enabled=true \
  --set serviceMonitor.interval=15s
```

### Step 2: Create Custom Native Diagnostic Role and User in Elasticsearch
To enforce strict least-privilege principles, provision a designated RBAC diagnostic user within Elasticsearch.

Run the following API call via `curl` against your Elasticsearch Cluster Endpoint:

```bash
curl -X POST "https://localhost:9200/_security/role/prometheus_exporter_role" \
  -u "admin:AdminStrongPassword123!" \
  -k -H "Content-Type: application/json" -d '{
  "cluster": ["monitor", "manage_ilm"],
  "indices": [
    {
      "names": ["*"],
      "privileges": ["monitor", "view_index_metadata"]
    }
  ]
}'

curl -X POST "https://localhost:9200/_security/user/prometheus_monitoring_user" \
  -u "admin:AdminStrongPassword123!" \
  -k -H "Content-Type: application/json" -d '{
  "password" : "ComplexProductionPassword123!",
  "roles" : [ "prometheus_exporter_role" ],
  "full_name" : "Prometheus Exporter Diagnostic Account",
  "email" : "sre-alerts@enterprise.com"
}'
```

---

## 7. Standard CLI Commands with Deep Technical Explanations

### Command 1: Inspect Cluster Health and Determine Unassigned Shards
```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_cluster/health?pretty&level=shards"
```
* **Technical Explanation**: Returns global health metrics including unassigned shards, active primary shards, dynamic active shards status percentage, and initializing status.
* **Flags**:
  * `pretty`: Formats the JSON output for human readability.
  * `level=shards`: Expands cluster status data to display health details down to individual indices and shard IDs.

### Command 2: Diagnose Shard Allocation Failure Mechanics
```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_cluster/allocation/explain?pretty" \
  -H "Content-Type: application/json" -d '{
    "index": "logs-app-prod-2026.03.30",
    "shard": 0,
    "primary": true
}'
```
* **Technical Explanation**: Queries the Master node allocation decision engine to determine why a shard cannot be assigned to a data node.
* **Flags & JSON Payload**:
  * `"primary": true`: Inspects the allocation engine specifically for primary shard assignment failures, bypassing replica evaluations.

### Command 3: Monitor Real-Time Thread Pool Rejections and Active Queues
```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_cat/thread_pool/write,search,get?v&h=host,name,active,queue,rejected,completed&s=rejected:desc"
```
* **Technical Explanation**: Queries the active thread pool stats per node, displaying active worker threads, queued operations, and cumulative rejected tasks.
* **Flags**:
  * `v`: Enables verbose output with headers.
  * `h=...`: Selects target display columns (`host`, `name`, `active`, `queue`, `rejected`, `completed`).
  * `s=rejected:desc`: Sorts output by highest total rejections first.

### Command 4: Analyze Deep Memory & Garbage Collector Stats
```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_nodes/stats/jvm,process,fs?bytes=b&pretty"
```
* **Technical Explanation**: Obtains process memory metadata, JVM GC collection counts, pause timings, heap memory usage, and storage allocation details across all cluster nodes.
* **Flags**:
  * `bytes=b`: Converts memory and disk sizes into exact bytes instead of auto-scaled human units (`MB`/`GB`) for precise calculation.

### Command 5: Detect High-Cost Long-Running Cluster Tasks
```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_tasks?detailed=true&actions=*search*&group_by=parents"
```
* **Technical Explanation**: Inspects active running tasks in the task management framework, filtering for query operations to identify expensive queries causing resource spikes.
* **Flags**:
  * `detailed=true`: Displays complete task descriptions, including original search queries, execution durations, and initiating client IP addresses.
  * `actions=*search*`: Wildcard filter targeting search tasks.

---

## 8. Production Configuration Examples

### 1. Prometheus Scrape Configuration (`prometheus.yml`)

```yaml
scrape_configs:
  - job_name: 'elasticsearch-cluster-production'
    scrape_interval: 15s
    scrape_timeout: 10s
    scheme: https
    tls_config:
      insecure_skip_verify: false
      ca_file: /etc/prometheus/certs/ca.crt
    basic_auth:
      username: 'prometheus_monitoring_user'
      password: 'ComplexProductionPassword123!'
    static_configs:
      - targets:
          - 'es-exporter.logging.svc.cluster.local:9114'
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        regex: '([^:]+)(?::\d+)?'
        replacement: '${1}'

  - job_name: 'logstash-pipeline-production'
    scrape_interval: 15s
    metrics_path: '/metrics'
    static_configs:
      - targets:
          - 'logstash-exporter.logging.svc.cluster.local:9198'
```

### 2. SRE Alerting Rules (`prometheus-alerts-elk.yaml`)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: elk-production-alerts
  namespace: monitoring
  labels:
    role: alert-rules
    tier: logging-infrastructure
spec:
  groups:
    - name: ElasticsearchClusterStateAlerts
      rules:
        - alert: ElasticsearchClusterStatusRed
          expr: elasticsearch_cluster_health_status{color="red"} == 1
          for: 0m
          labels:
            severity: critical
            tier: database
            team: sre-data
          annotations:
            summary: "Elasticsearch cluster state is RED"
            description: "Elasticsearch cluster {{ $labels.cluster }} status is RED. Primary shards are unassigned or unavailable. Immediate intervention required."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/cluster-red"

        - alert: ElasticsearchClusterStatusYellow
          expr: elasticsearch_cluster_health_status{color="yellow"} == 1
          for: 15m
          labels:
            severity: warning
            tier: database
            team: sre-data
          annotations:
            summary: "Elasticsearch cluster state is YELLOW"
            description: "Elasticsearch cluster {{ $labels.cluster }} has unassigned replica shards for over 15 minutes."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/cluster-yellow"

    - name: ElasticsearchResourceSaturationAlerts
      rules:
        - alert: ElasticsearchHighHeapMemoryUsage
          expr: (elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"}) * 100 > 85
          for: 5m
          labels:
            severity: critical
            tier: database
          annotations:
            summary: "Elasticsearch Heap Usage Exceeds 85%"
            description: "Node {{ $labels.node }} on cluster {{ $labels.cluster }} heap usage is at {{ $value | printf \"%.2f\" }}% for > 5m. Risk of OOM kill."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/high-heap"

        - alert: ElasticsearchGarbageCollectionPauseHigh
          expr: increase(elasticsearch_jvm_gc_collection_seconds_sum[5m]) > 10
          for: 2m
          labels:
            severity: critical
            tier: database
          annotations:
            summary: "Elasticsearch JVM GC Pause Time Critical"
            description: "Node {{ $labels.node }} accumulated {{ $value | printf \"%.2f\" }} seconds of GC pauses in the last 5 minutes."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/gc-pause"

        - alert: ElasticsearchWriteThreadPoolRejections
          expr: rate(elasticsearch_threadpool_rejected_count{name="write"}[5m]) > 5
          for: 2m
          labels:
            severity: critical
            tier: database
          annotations:
            summary: "Elasticsearch Write Rejections Detected"
            description: "Node {{ $labels.node }} is rejecting write requests at a rate of {{ $value | printf \"%.2f\" }} tasks/sec. Ingest drops imminent."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/write-rejections"

        - alert: ElasticsearchDiskWatermarkHighBreached
          expr: (elasticsearch_filesystem_data_used_bytes / elasticsearch_filesystem_data_size_bytes) * 100 > 85
          for: 5m
          labels:
            severity: warning
            tier: database
          annotations:
            summary: "Disk Utilization Above High Watermark (85%)"
            description: "Node {{ $labels.node }} disk usage is at {{ $value | printf \"%.2f\" }}%. Shard relocation will trigger soon."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/disk-full"

        - alert: ElasticsearchCircuitBreakerTripped
          expr: increase(elasticsearch_circuit_breakers_tripped_total[5m]) > 0
          for: 0m
          labels:
            severity: critical
            tier: database
          annotations:
            summary: "Memory Circuit Breaker Tripped"
            description: "Node {{ $labels.node }} circuit breaker [{{ $labels.breaker }}] tripped. Queries or indexing requests are being actively rejected to prevent OOM."
            runbook_url: "https://wiki.enterprise.internal/runbooks/elk/circuit-breaker"
```

---

## 9. Security Considerations & Hardening Best Practices

### 1. Hardening Monitoring Exporter Security
* **Network Policies**: Isolate Prometheus exporters. Allow incoming metrics scrape traffic strictly on exporter ports (e.g., TCP `9114`, `9198`) from verified Prometheus pod IPs.
* **mTLS Communications**: Force TLS 1.3 encryption across Exporters, Elasticsearch HTTP nodes, and internal Transport layers.

```yaml
# Sample Kubernetes NetworkPolicy enforcing restricted scraper access
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scraper-only
  namespace: logging
spec:
  podSelector:
    matchLabels:
      app: elasticsearch-exporter
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring
      podSelector:
        matchLabels:
          app.kubernetes.io/name: prometheus
    ports:
    - protocol: TCP
      port: 9114
```

### 2. REST API Diagnostic Access Audit & RBAC Controls
* Grant minimum required privileges for monitoring software (`monitor`, `view_index_metadata`).
* Never use the default `elastic` superuser account for operational scripts or Prometheus scraping.
* Enable Audit Logging within `elasticsearch.yml` to track operational interventions, setting structural exclusions to reduce log volume:

```yaml
xpack.security.audit.enabled: true
xpack.security.audit.logfile.events.include: "access_denied, system_access_granted, authentication_failed"
xpack.security.audit.logfile.events.ignore_users: ["prometheus_monitoring_user"]
```

---

## 10. Observability & Monitoring Metrics Matrix

| Metric Name | Metric Type | Critical Threshold | SRE Diagnostic Interpretation |
| :--- | :--- | :--- | :--- |
| `elasticsearch_cluster_health_status` | Gauge | `1` (where color=`red`) | Critical: One or more primary shards are missing/unassigned. Ingest/Reads compromised. |
| `elasticsearch_threadpool_rejected_count` | Counter | `rate > 5/sec` | Critical: Node queue capacity exhausted. Upstream backpressure occurring. |
| `elasticsearch_jvm_memory_used_bytes` | Gauge | `> 85% of Max` | Warning/Critical: Node approaching heap allocation limits. OOM risks high. |
| `elasticsearch_jvm_gc_collection_seconds_sum` | Counter | `delta > 10s / 5m` | Critical: Severe JVM Garbage Collector STW pauses. Risk of node ejection by Master. |
| `elasticsearch_circuit_breakers_tripped_total` | Counter | `increase > 0` | Critical: Memory allocation safety cap reached; engine actively dropping payloads. |
| `elasticsearch_filesystem_data_used_bytes` | Gauge | `> 85% capacity` | Warning/Critical: Data node approaching high/flood-stage watermark thresholds. |
| `logstash_node_pipeline_events_out_total` | Counter | Flatlines/Drops | Warning: Logstash pipeline throughput drop. Ingest pipeline blockage or downstream drop. |

### Diagnostic Patterns Log Scrape Rules
Configure your log aggregators to alert instantly on the following key node logs:

```regex
# Severe OOM Outages
java.lang.OutOfMemoryError: Java heap space

# Circuit Breaker Rejections
org.elasticsearch.common.breaker.CircuitBreakingException: [parent] Data too large

# Queue Exhaustion Failures
org.elasticsearch.common.util.concurrent.EsRejectedExecutionException

# Dynamic Master Disconnection
[o.e.c.s.ClusterApplierService] master node changed, removed {[node-name]}
```

---

## 11. Common Troubleshooting Scenarios with Incident Runbooks & RCAs

---

### Runbook 1: Emergency Mitigation of `EsRejectedExecutionException` (Write Queue Exhaustion)

#### 1. Symptom & Alert Detection
* **Alert**: `ElasticsearchWriteThreadPoolRejections` triggered.
* **Symptoms**: Application logs report HTTP `429 Too Many Requests` or `EsRejectedExecutionException`. Logstash pipelines show dropping event rates and rising queue sizes.

#### 2. Visual Diagnostic Steps
Execute thread pool diagnostics via CLI:

```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_cat/thread_pool/write?v&h=host,node_name,active,queue,rejected"
```

*Sample Diagnostic Output:*
```text
host       node_name   active queue rejected
10.0.1.12  data-hot-1  16     10000 42109
10.0.1.13  data-hot-2  16     10000 39811
10.0.1.14  data-hot-3  16     210   0
```

#### 3. Deep Root Cause Mechanics
Writes are rejected because incoming bulk payloads exceed processing capacity, filling thread queues (`10000` depth). Common causes include:
* Unoptimized small bulk payload sizes (e.g., 50 KB instead of 5-10 MB).
* Index refresh interval set to the default `1s`, forcing frequent segment creations.
* Heavy background Lucene segment merging consuming available disk I/O.

#### 4. Step-by-Step Emergency Mitigation (MTTR Minimization)

##### Step 4.1: Dynamically Extend Refresh Intervals
Extend the index refresh interval on hot write indices to reduce segment creation overhead:

```bash
curl -X PUT "https://localhost:9200/*-2026.03.30/_settings" \
  -u "admin:SecretPass" -k \
  -H "Content-Type: application/json" -d '{
    "index": {
      "refresh_interval": "30s"
    }
}'
```

##### Step 4.2: Temporarily Disable Replicas for High-Volume Ingest
Temporarily set replicas to `0` to remove replica write load on data nodes:

```bash
curl -X PUT "https://localhost:9200/logs-app-prod-2026.03.30/_settings" \
  -u "admin:SecretPass" -k \
  -H "Content-Type: application/json" -d '{
    "index": {
      "number_of_replicas": 0
    }
}'
```

##### Step 4.3: Scale Out Write Thread Pool Queues
If nodes have unallocated system memory, dynamically increase the write thread queue size:

```bash
curl -X PUT "https://localhost:9200/_cluster/settings" \
  -u "admin:SecretPass" -k \
  -H "Content-Type: application/json" -d '{
    "persistent": {
      "thread_pool.write.queue_size": 20000
    }
}'
```

#### 5. Permanent Remediation
* **Logstash Batch Tuning**: Adjust Logstash workers (`pipeline.workers: <CPU count>`) and batch size (`pipeline.batch.size: 2000-5000`).
* **Storage Performance**: Upgrade backing cloud storage from low-IOPS volumes to high-performance volumes (e.g., AWS EBS `gp2` to `gp3` with provisioned 12,000 IOPS and 500 MB/s throughput).

---

### Runbook 2: Recovery Plan for Cluster Status `RED` (Unassigned Primary Shards)

#### 1. Symptom & Alert Detection
* **Alert**: `ElasticsearchClusterStatusRed` triggered.
* **Symptoms**: Read/write errors for target indices. Kibana displays `No index patterns found` or execution timeout errors.

#### 2. Visual Diagnostic Steps
Query the Allocation Explain API to identify why the primary shard is unassigned:

```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_cluster/allocation/explain?pretty"
```

*Sample Diagnostic Output:*
```json
{
  "index": "audit-trail-2026.03",
  "shard": 0,
  "primary": true,
  "current_state": "unassigned",
  "unassigned_info": {
    "reason": "ALLOCATION_FAILED",
    "at": "2026-03-30T10:14:02.123Z",
    "failed_allocation_attempts": 5,
    "details": "cannot allocate shard to lower version node..."
  },
  "can_allocate": "no",
  "allocate_explanation": "Elasticsearch cannot allocate this shard because maximum allocation retries (5) have been exceeded."
}
```

#### 3. Deep Root Cause Mechanics
Primary shards become unassigned due to:
1. Hard storage failure (e.g., corrupted EBS volume/PVC host failure).
2. Disk space reaching the `flood_stage` watermark limit (95%), which enforces read-only blocks on indices.
3. Node drop during segment merging, corrupting the primary shard header file.

#### 4. Step-by-Step Emergency Mitigation

##### Step 4.1: Clear Allocation Retry Limits
If shard allocation failed due to max retry limits (e.g., temporary network glitches), force Elasticsearch to retry allocation:

```bash
curl -X POST "https://localhost:9200/_cluster/reroute?retry_failed=true" \
  -u "admin:SecretPass" -k
```

##### Step 4.2: Resolve Disk Watermark Locks
If shards are unassigned due to low disk space, release the read-only block and override disk limits:

```bash
# Clear index read-only block
curl -X PUT "https://localhost:9200/_all/_settings" \
  -u "admin:SecretPass" -k \
  -H "Content-Type: application/json" -d '{
    "index.blocks.read_only_allow_delete": null
}'

# Temporarily raise disk threshold limits
curl -X PUT "https://localhost:9200/_cluster/settings" \
  -u "admin:SecretPass" -k \
  -H "Content-Type: application/json" -d '{
    "transient": {
      "cluster.routing.allocation.disk.watermark.low": "90%",
      "cluster.routing.allocation.disk.watermark.high": "93%",
      "cluster.routing.allocation.disk.watermark.flood_stage": "96%"
    }
}'
```

##### Step 4.3: Force Primary Shard Allocation (Data Loss Acceptable Path)
If a primary shard's underlying data node is permanently lost and data loss is acceptable, force-allocate an empty primary shard to restore cluster health:

> **WARNING**: Running `allocate_empty_primary` results in complete data loss for that specific shard. Use only as a last resort.

```bash
curl -X POST "https://localhost:9200/_cluster/reroute?pretty" \
  -u "admin:SecretPass" -k \
  -H "Content-Type: application/json" -d '{
    "commands": [
      {
        "allocate_empty_primary": {
          "index": "audit-trail-2026.03",
          "shard": 0,
          "node": "data-hot-node-02",
          "accept_data_loss": true
        }
      }
    ]
}'
```

#### 5. Permanent Remediation
* Implement automated Snapshot Lifecycle Management (SLM) to back up indices every 4 hours.
* Provision auto-scaling volume storage via Kubernetes Persistent Volume Claim Expansion (`allowVolumeExpansion: true`).

---

### Runbook 3: Diagnosing & Mitigating JVM Garbage Collection STW Delays

#### 1. Symptom & Alert Detection
* **Alert**: `ElasticsearchGarbageCollectionPauseHigh` / `ElasticsearchHighHeapMemoryUsage`.
* **Symptoms**: Nodes frequently join and drop from the cluster. Log files report `[o.e.m.j.JvmGcMonitorService] [data-node-4] gc [old] ... took [4.8s]`.

#### 2. Visual Diagnostic Steps
Analyze real-time JVM Garbage Collection statistics:

```bash
curl -s -k -u "admin:SecretPass" \
  "https://localhost:9200/_nodes/stats/jvm?pretty" | jq '.nodes[] | {name: .name, heap_used_percent: .jvm.mem.heap_used_percent, gc_old_collection_count: .jvm.gc.collectors.old.collection_count, gc_old_collection_time_ms: .jvm.gc.collectors.old.collection_time_in_millis}'
```

#### 3. Deep Root Cause Mechanics
Long Garbage Collection pauses are typically caused by:
* Memory leak in unindexed field data aggregations (`fielddata` eating heap memory).
* Heap allocated beyond **32 GB**, which disables JVM Compressed Object Pointers (Compressed OOPs) and increases memory overhead.
* Misconfigured G1GC region sizing, causing frequent long Stop-The-World (STW) pauses during old generation collections.

#### 4. Step-by-Step Emergency Mitigation

##### Step 4.1: Flush Field Data Cache
Clear the fielddata cache to immediately free JVM heap memory:

```bash
curl -X POST "https://localhost:9200/_cache/clear?fielddata=true" \
  -u "admin:SecretPass" -k
```

##### Step 4.2: Cancel Expensive Running Search Queries
Identify and terminate long-running search queries using excessive memory:

```bash
# Locate active long-running tasks
curl -s -k -u "admin:SecretPass" "https://localhost:9200/_tasks?actions=*search*&detailed=true"

# Cancel specific long-running task by ID
curl -X POST "https://localhost:9200/_tasks/task_id_here:_cancel" \
  -u "admin:SecretPass" -k
```

##### Step 4.3: Optimize G1GC Engine Parameters
Update `jvm.options` across data nodes to optimize G1GC collection behavior:

```text
# Ensure JVM Heap Size NEVER exceeds 31GB limit (Keeps Compressed OOPs enabled)
-Xms31g
-Xmx31g

# Production Recommended G1GC Performance Flags
-XX:+UseG1GC
-XX:G1ReservePercent=15
-XX:InitiatingHeapOccupancyPercent=45
-XX:G1HeapRegionSize=32m
-XX:MaxGCPauseMillis=500
```

#### 5. Permanent Remediation
* Disable fielddata loading on `text` fields. Enforce mapping schema designs using explicit `keyword` fields for aggregations and sorting.
* Adopt Index Lifecycle Management (ILM) to migrate indices from `Hot` nodes to `Warm`/`Cold` nodes once write volume drops.

---

## 12. Common Production Mistakes and How to Avoid Them

### Mistake 1: Setting JVM Heap Size > 32 GB
* **Mechanism**: When JVM heap exceeds approximately 31.5-32 GB, the 64-bit JVM can no longer use Compressed Object Pointers (Compressed OOPs). Pointers take double the space (64-bit instead of 32-bit), reducing available heap memory and increasing memory overhead.
* **Avoidance Strategy**: Always cap `-Xms` and `-Xmx` at `31g` or less. Scale out horizontally by adding more data nodes rather than scaling up heap size past 31 GB.

### Mistake 2: Leaving Shard Sizes Unmanaged (Shard Sprawl / Massive Shards)
* **Mechanism**: Creating thousands of small shards (e.g., < 1 GB) exhausts Master node memory, as each shard requires dedicated metadata tracking in the cluster state. Conversely, creating massive shards (> 50 GB) makes shard relocation and recovery slow and unstable.
* **Avoidance Strategy**: Keep shard sizes targeted between **10 GB and 50 GB** for logging workloads. Aim for a ratio of roughly 20 shards per GB of heap allocated to data nodes.

### Mistake 3: Relying on Default Storage Watermarks
* **Mechanism**: The default `flood_stage` watermark is 95%. On a 10 TB volume, 5% corresponds to 500 GB of unused space locked under read-only blocks. On smaller 100 GB drives, 5% is only 5 GB, which can fill up rapidly during spikes before operators can respond.
* **Avoidance Strategy**: Configure explicit absolute byte limits instead of percentages in system settings:
  ```json
  {
    "persistent": {
      "cluster.routing.allocation.disk.watermark.low": "150gb",
      "cluster.routing.allocation.disk.watermark.high": "50gb",
      "cluster.routing.allocation.disk.watermark.flood_stage": "20gb"
    }
  }
  ```

---

## 13. Enterprise Performance Tuning & Optimization Guidelines

### Kernel & Operating System Tuning Parameters
Apply these low-level system settings across all cluster hosts (via `/etc/sysctl.conf` and `/etc/security/limits.conf`):

```ini
# /etc/sysctl.conf configuration
# Prevents memory allocation errors by increasing allowed memory map areas
vm.max_map_count=262144

# Minimizes system memory swapping to preserve low IO latency
vm.swappiness=1

# Adjusts network stack queue length for high ingest throughput
net.core.somaxconn=10240
net.ipv4.tcp_max_syn_backlog=8192

# /etc/security/limits.conf configuration
# Allows processes to open necessary file descriptors for Lucene segments
elasticsearch soft nofile 65535
elasticsearch hard nofile 65535
elasticsearch soft nproc 4096
elasticsearch hard nproc 4096
elasticsearch soft memlock unlimited
elasticsearch hard memlock unlimited
```

### Advanced Lucene & Index Performance Tuning Parameters

```json
PUT /_template/production_optimized_template
{
  "index_patterns": ["logs-*"],
  "settings": {
    "index.refresh_interval": "30s",
    "index.number_of_shards": 4,
    "index.number_of_replicas": 1,
    "index.translog.durability": "async",
    "index.translog.sync_interval": "10s",
    "index.translog.flush_threshold_size": "1gb",
    "index.merge.scheduler.max_thread_count": 1
  }
}
```
* **`translog.durability: "async"`**: Flushes transaction log asynchronously every `10s` instead of on every request, reducing disk write operations and increasing write throughput.

---

## 14. Advanced Operational Concepts

### Adaptive Replica Selection (ARS)
Elasticsearch uses Adaptive Replica Selection (ARS) to intelligently route search requests. ARS tracks query response latencies and node service execution metrics, automatically routing incoming requests to the fastest, least busy node containing target shard copies.

```
                      +-----------------------------+
                      |    Incoming Search Request  |
                      +--------------+--------------+
                                     |
                                     v
                      +-----------------------------+
                      |   ARS Selection Algorithm   |
                      +--------------+--------------+
                                     |
             +-----------------------+-----------------------+
             |                                               |
             v                                               v
+------------------------+                      +------------------------+
|      Node A Stats      |                      |      Node B Stats      |
| Response Latency: 12ms |                      | Response Latency: 180ms|
| Queue Depth: 2 tasks   |                      | Queue Depth: 45 tasks  |
+-----------+------------+                      +-----------+------------+
            |                                               |
            v                                               v
  SELECTED FOR QUERY                                  BYPASSED (SLOW)
```

ARS calculates a dynamic score for each node using the following logic:

$$\text{Node Score} = \text{Queue Depth} \times \text{Average Service Latency} + \text{Response Time Penalty}$$

### Master Consensus Mechanics & Cluster State Publishing
Modern Elasticsearch versions (7.x+) use a Raft-inspired cluster consensus protocol.
1. **Cluster State Updates**: The Master node processes cluster state changes (e.g., shard allocation modifications, index mapping additions) locally.
2. **Two-Phase Commit State Publishing**:
   * **Phase 1 (Publish)**: The Master publishes the state update to all cluster nodes and waits for a quorum of acknowledgments (`(N/2) + 1`).
   * **Phase 2 (Commit)**: Once quorum acknowledgment is received, the Master sends a commit message, enforcing the new state globally.

---

## 15. DevOps Tools Integration (Automation Workflow)

### 1. Provisioning Monitoring Infrastructure via Terraform

```hcl
# Terraform configuration provisioning Elasticsearch Exporter Helm Release on Kubernetes
resource "helm_release" "elasticsearch_exporter" {
  name             = "elasticsearch-exporter"
  repository       = "https://prometheus-community.github.io/helm-charts"
  chart            = "prometheus-elasticsearch-exporter"
  version          = "5.7.0"
  namespace        = "monitoring"
  create_namespace = false

  set {
    name  = "es.uri"
    value = "https://logging-es-http.logging.svc.cluster.local:9200"
  }

  set {
    name  = "es.all"
    value = "true"
  }

  set {
    name  = "es.indices"
    value = "true"
  }

  set_sensitive {
    name  = "secret.password"
    value = var.es_monitoring_password
  }

  set {
    name  = "serviceMonitor.enabled"
    value = "true"
  }
}
```

### 2. OS Kernel System Tuning via Ansible

```yaml
---
- name: Hardening & Tuning Elasticsearch Cluster Hosts
  hosts: elasticsearch_nodes
  become: true
  tasks:
    - name: Set max_map_count kernel parameter
      ansible.posix.sysctl:
        name: vm.max_map_count
        value: '262144'
        state: present
        reload: true

    - name: Set swappiness kernel parameter
      ansible.posix.sysctl:
        name: vm.swappiness
        value: '1'
        state: present
        reload: true

    - name: Configure security limits for file descriptors
      community.general.pam_limits:
        domain: elasticsearch
        limit_type: '-'
        limit_item: nofile
        value: '65535'
```

---

## 16. Technical Comparison: Enterprise Log Engines

| Feature / Dimension | ELK Stack (Elasticsearch) | Grafana Loki | ClickHouse + Vector |
| :--- | :--- | :--- | :--- |
| **Indexing Strategy** | Full-text inverted index on all fields | Indexes log metadata/labels only | Vectorized columnar indices |
| **Ingest Latency** | Low to Medium (1s - 30s refresh interval) | Very Low (Stream-based Append) | Ultra Low (Micro-batch columnar ingest) |
| **Query Flexibility** | Advanced full-text search & aggregations | Label-constrained stream search | Full SQL support, fast analytical queries |
| **Storage Cost Factor** | High (Index storage matches raw data size) | Extremely Low (Compressed object storage) | Very Low (High columnar compression rates) |
| **Operational Complexity**| High (Requires active shard/JVM tuning) | Low to Medium | Medium to High |
| **Target Best Use Case** | Log Analytics, SIEM Security, Search Applications | Low-cost Kubernetes log tailing | High-volume analytical log platforms |

---

## 17. SRE Diagnostics Visual Cheat Sheet

### Critical HTTP API Endpoints Cheat Sheet

```
+----------------------------------------------------+--------------------------------------------------+
| Diagnostic Target REST Endpoint                    | Primary SRE Operational Purpose                  |
+----------------------------------------------------+--------------------------------------------------+
| GET /_cluster/health?level=shards                  | Check shard assignment status & cluster state    |
| GET /_cluster/allocation/explain                   | Identify reason for unassigned primary shards    |
| GET /_cat/thread_pool/write?v&s=rejected:desc      | Spot active thread rejections on write queues    |
| GET /_nodes/stats/jvm,fs,process                   | Inspect GC pause times, heap usage, and storage  |
| GET /_tasks?detailed=true&actions=*search*         | Find long-running queries causing resource spikes|
| POST /_cache/clear?fielddata=true                  | Evict fielddata cache to free JVM heap space     |
| POST /_cluster/reroute?retry_failed=true           | Trigger manual allocation retry for failed shards|
+----------------------------------------------------+--------------------------------------------------+
```

### Incident Diagnostic Decision Tree

```
                      +-----------------------------+
                      |   Alert: Cluster Failure    |
                      +--------------+--------------+
                                     |
                                     v
                       /---------------------------\
                      /  Is Status RED or YELLOW?   \
                      \-----------------------------/
                                     |
                   +-----------------+-----------------+
                   |                                   |
              [Status: RED]                      [Status: YELLOW]
                   |                                   |
                   v                                   v
    +------------------------------+   +------------------------------+
    | Primary Shards Unassigned    |   | Replica Shards Unassigned    |
    | Run allocation/explain API   |   | Check disk usage & node count|
    +--------------+---------------+   +--------------+---------------+
                   |                                   |
        +----------+----------+                        v
        |                     |                Check Disk Watermarks
        v                     v                Clear Read-Only Blocks
   [Disk Full?]       [Corrupted Segment?]
        |                     |
        v                     v
   Clear Disk Block    Restore from Snapshot
   Increase Storage    (or Allocate Empty Primary)
```

---

## 18. Comprehensive Final Learning Summary

Mastering ELK Stack administration in enterprise production requires moving beyond basic deployment topologies to robust, operational SRE workflows:

1. **Meta-Observability**: Monitor host metrics, JVM telemetry, thread queues, and circuit breaker trip rates using Prometheus exporters and structured alerting rules to detect degradation early.
2. **Heap Memory Management**: Maintain strict limits on JVM heap sizes (capping at **31 GB** to preserve Compressed OOPs) and monitor GC collector pause metrics to prevent node dropping.
3. **Queue & Ingest Performance**: Mitigate write queue rejections by optimizing index refresh intervals, tuning translog settings, and configuring Logstash pipeline batch sizes to match hardware capacity.
4. **Automated Operational Recovery**: Use structured runbooks to quickly diagnose allocation failures via `_cluster/allocation/explain`, manage disk watermark limits, and restore missing shards cleanly.
5. **Infrastructure as Code**: Drive cluster configuration, system kernel tuning, and exporter deployments using Terraform and Ansible to ensure consistent deployment standards across all host environments.

### Q41. How do you diagnose and resolve `CIRCUIT_BREAKING_EXCEPTION` errors, and what is the exact operational procedure for recovering unassigned shards stuck in an `ALLOCATION_FAILED` state?

**Detailed Answer**:
Elasticsearch utilizes Circuit Breakers to prevent node memory exhaustion (Out Of Memory errors) by estimating the memory required to execute an operation before executing it. When an operation exceeds a configured limit, Elasticsearch throws a `CIRCUIT_BREAKING_EXCEPTION`. 

The principal circuit breakers in the system are:
1. **Parent Circuit Breaker**: Overarching limit for total memory usage across the node. Controlled by `indices.breaker.total.use_real_memory` (defaults to `true`, breaking at 95% of JVM heap).
2. **Fielddata Circuit Breaker**: Limits heap used by Fielddata (used for aggregations on `text` fields). Controlled by `indices.breaker.fielddata.limit` (defaults to 40% of heap).
3. **Request Circuit Breaker**: Limits heap allocated for request structures (e.g., aggregations, sorting). Controlled by `indices.breaker.request.limit` (defaults to 60% of heap).
4. **Inflight Requests Circuit Breaker**: Limits network traffic memory usage (defaults to 100% of heap).

To diagnose a circuit breaker exception, query the node stats API to pinpoint which breaker is tripping and identify memory usage across JVM pools:

```bash
GET /_nodes/stats/breaker,jvm
```

When shards become stuck in an `ALLOCATION_FAILED` or `UNASSIGNED` state due to repeated allocation failures (e.g., node disk watermarks reached, circuit breaker trips during recovery, or shard maximum retry limits hit), Elasticsearch marks them with `allocation_status: no` and stops attempting auto-allocation after 5 failed attempts.

To recover these shards:
1. **Identify Unassigned Shards and Causes**:
   Execute the Allocation Explain API to determine why a primary or replica shard is unassigned:
   ```bash
   GET /_cluster/allocation/explain
   {
     "index": "logs-prod-2026.03.30",
     "shard": 0,
     "primary": true
   }
   ```
2. **Address Underlying Root Cause**:
   * If disk watermarks are breached (`low_watermark: 85%`, `high_watermark: 90%`, `flood_stage: 95%`), clear disk space or adjust watermarks temporarily.
   * If memory limits were exceeded, scale node JVM heap, optimize expensive queries, or clear fielddata caches using `POST /_cache/clear?fielddata=true`.
3. **Trigger Retry Mechanism**:
   Clear the retry counter to re-evaluate shard allocation across the active nodes:
   ```bash
   POST /_cluster/reroute?retry_failed=true
   ```

**Production Scenario / Practical Example**:
During a massive indexing surge, a 15-node cluster running Elasticsearch 8.x suffered a temporary network split. Shard 2 of index `telemetry-app-v1` failed allocation 5 times continuously while data nodes were reconnecting, leaving the cluster status at `RED`. Running `GET /_cluster/allocation/explain` yielded:

```json
{
  "index": "telemetry-app-v1",
  "shard": 2,
  "primary": true,
  "current_state": "unassigned",
  "unassigned_info": {
    "reason": "ALLOCATION_FAILED",
    "at": "2026-03-30T10:14:22.102Z",
    "details": "shard failure, cause [CircuitBreakingException[[parent] Data too large, data for [<transport_request>] would be [31849102431/29.6gb], which is larger than the limit of [30601641984/28.4gb]]]",
    "allocation_status": "no_valid_shard_copy"
  }
}
```

**Remediation Steps Executed by SRE**:
1. Immediate suppression of non-essential Kibana dashboard queries causing global ordinal calculations.
2. Fielddata cache flush:
   ```bash
   POST /telemetry-app-v1/_cache/clear?fielddata=true
   ```
3. Executed manual cluster reroute retry to trigger instant allocation of the unassigned primary shard:
   ```bash
   POST /_cluster/reroute?retry_failed=true
   ```
4. Monitored recovery status via:
   ```bash
   GET /_cat/recovery?v&active_only=true
   ```
The primary shard successfully initialized, moving the cluster from `RED` back to `GREEN` state in 42 seconds without data loss.

---

### Q42. How do you identify write threadpool exhaustion (`EsRejectedExecutionException`), tune bulk requests, and balance index refresh intervals under extreme ingest stress?

**Detailed Answer**:
Under high indexing rates, client operations submit bulk requests directly to data nodes. Elasticsearch routes these requests to the `write` thread pool. If all available threads in the pool are active and the write queue fills completely, Elasticsearch drops incoming requests and returns an `HTTP 429 Too Many Requests` status containing an `EsRejectedExecutionException`.

#### Diagnostics
Check rejected executions across all cluster nodes using:
```bash
GET /_cat/thread_pool/write?v&h=id,name,active,queue,rejected,completed
```
Alternatively, pull detailed node metrics:
```bash
GET /_nodes/stats/thread_pool
```

#### Performance Tuning Levers
1. **Thread Pool and Queue Configuration**:
   The `write` thread pool defaults to `number_of_allocator_threads` (typically CPU cores). The queue size defaults to `10000`. Increasing queue size can smooth out bursts, but excessively large queues consume valuable JVM heap. Ensure your client application implements exponential backoff retry algorithms when encountering `429` status codes rather than expanding queue size infinitely.

2. **Index Refresh Interval Tuning**:
   By default, `index.refresh_interval` is set to `1s`, which causes Lucene to create a new segment file every second. Segment creation consumes heavy CPU and CPU-to-disk I/O. For high ingest environments, scale this to `30s` or disable auto-refresh entirely during batch loads:
   ```json
   PUT /logs-ingest-v1/_settings
   {
     "index.refresh_interval": "30s"
   }
   ```

3. **Translog Configuration**:
   Translog durability defaults to `request`, forcing a `fsync` to disk after every bulk operation. Changing this to `async` reduces disk I/O bottlenecks significantly, with a trade-off of potentially losing up to `index.translog.sync_interval` (default `5s`) worth of operations during a total OS crash:
   ```json
   PUT /logs-ingest-v1/_settings
   {
     "index.translog.durability": "async",
     "index.translog.sync_interval": "15s"
   }
   ```

4. **Optimal Bulk Request Sizing**:
   Bulk payload sizes must be tuned by byte size rather than document count. The ideal target size per bulk request is between **5 MB and 15 MB**.

**Production Scenario / Practical Example**:
An enterprise log streaming pipeline running Vector and Logstash was pushing 120,000 logs/sec into Elasticsearch, causing massive log drop rates due to continuous `EsRejectedExecutionException` failures.

**Step-by-step Resolution**:

1. Analyzed write thread pools:
   ```bash
   GET /_cat/thread_pool/write?v
   # Result showed active: 32, queue: 10000, rejected: 849204 across 6 data nodes.
   ```

2. Executed a dynamic index template update for all incoming high-throughput indices (`logs-*`):
   ```json
   PUT /_index_template/logs_high_throughput
   {
     "index_patterns": ["logs-*"],
     "template": {
       "settings": {
         "index.refresh_interval": "30s",
         "index.translog.durability": "async",
         "index.translog.sync_interval": "10s",
         "index.number_of_replicas": 1
       }
     }
   }
   ```

3. Re-configured client-side ingestion agents:
   * **Logstash Output Configuration**:
     ```ruby
     output {
       elasticsearch {
         hosts => ["https://es-node1:9200", "https://es-node2:9200"]
         bulk_max_size => 2000
         workers => 8
         custom_headers => { "Content-Type" => "application/json" }
       }
     }
     ```
   * Enabled exponential backoff retries with a randomized jitter in the client SDK.

4. Result: Thread pool rejections dropped to zero, ingest latency reduced from 850ms to 14ms, and aggregate indexing throughput stabilized at 145,000 logs/sec.

---

### Q43. What are the JVM memory allocation best practices for Elasticsearch, and how do you diagnose Stop-The-World GC pauses that trigger cluster split-brain/master drops?

**Detailed Answer**:

#### JVM Heap Sizing Architecture
1. **The 32GB Compressed OOPs Boundary**:
   Never set the JVM heap (`-Xms` and `-Xmx`) to or above 32 GB. Java utilizes Compressed Ordinary Object Pointers (Compressed OOPs) to represent object pointers as 32-bit values instead of 64-bit values, saving significant heap overhead. Crossing ~31-32 GB forces the JVM to switch to 64-bit uncompressed pointers, losing up to 40% of effective usable memory space. Set maximum heap to around **28GB - 30GB** (e.g., `-Xms30g -Xmx30g`).

2. **The 50% RAM Rule**:
   Allocate no more than 50% of total host physical RAM to the JVM Heap. The remaining 50% MUST be reserved for the Operating System Page Cache. Lucene relies heavily on the OS Page Cache to store segment data, perform fast term dictionary lookups, and execute doc-values operations.

#### Diagnostic Procedure for Stop-The-World (STW) GC Pauses
When the Garbage Collector runs a full collection cycle, it can pause all executing application threads (Stop-The-World). If an STW pause exceeds the cluster fault detection timeout (`cluster.fault_detection.follower_check.timeout`, default 10 seconds), the elected Master node marks the paused node as dead and removes it from the cluster state, triggering cluster instability.

**Diagnostic Commands**:
Check node JVM Garbage Collection stats:
```bash
GET /_nodes/stats/jvm
```
Examine the response for `gc.collectors.old.collection_time_in_millis` and total execution counts. Check host log files (`/var/log/elasticsearch/<cluster-name>.log`) for GC slow logs:
`[WARN ][o.e.m.j.JvmGcMonitorService] [node-data-01] [gc][old][1423][42] duration [12.4s] GC daemon log...`

#### GC Engine Selection & Parameters
* **G1GC (Garbage-First GC)**: Recommended for JDK 11 and early JDK 17 builds running Elasticsearch 7.x/8.x. Key parameters inside `jvm.options`:
  ```ini
  -XX:+UseG1GC
  -XX:MaxGCPauseMillis=200
  -XX:InitiatingHeapOccupancyPercent=45
  -XX:G1ReservePercent=15
  ```
* **ZGC (Z Garbage Collector)**: Standard for JDK 17+ on Elasticsearch 8.14+, offering sub-millisecond max pause times suitable for large heap sizes, eliminating STW master-drop issues entirely.

**Production Scenario / Practical Example**:
A master-eligible data node in an enterprise cluster was intermittently dropping out of the cluster during high-load reporting windows, turning cluster status to `YELLOW` and initiating massive, unneeded shard rebalancing routines.

**RCA & Execution Plan**:
1. Inspecting GC Logs showed a Garbage Collection pause duration of 14.2 seconds on node `es-data-04`:
   ```text
   [2026-03-30T04:12:01,882][WARN ][o.e.m.j.JvmGcMonitorService] [es-data-04] [gc][1102] duration [14210ms] GC daemon total collection time exceeded threshold.
   ```
2. The host was misconfigured with a 48GB Heap on a 64GB host (`-Xms48g -Xmx48g`), disabling Compressed OOPs and leaving insufficient RAM for OS page cache, forcing the OS to swap memory to disk.

**Remediation**:
1. Disabled swap completely on all Linux nodes:
   ```bash
   sudo swapoff -a
   # Commented out swap entries in /etc/fstab
   ```
2. Applied `bootstrap.memory_lock: true` in `/etc/elasticsearch/elasticsearch.yml` to prevent host RAM swapping.
3. Configured JVM Heap inside `/etc/elasticsearch/jvm.options.d/heap.options`:
   ```ini
   -Xms28g
   -Xmx28g
   ```
4. Added GC logging parameters to identify future anomalies:
   ```ini
   -Xlog:gc*,gc+age=trace,safepoint:file=/var/log/elasticsearch/gc.log:time,uptime,pid:filecount=10,filesize=64M
   ```
5. Adjusted cluster fault detection settings dynamically to tolerate minor network/GC fluctuations:
   ```json
   PUT /_cluster/settings
   {
     "persistent": {
       "cluster.fault_detection.follower_check.timeout": "30s",
       "cluster.fault_detection.leader_check.timeout": "30s"
     }
   }
   ```
Result: Node drops completely ceased; GC pause times decreased from 14.2s to <120ms.

---

### Q44. How do you analyze slow Kibana dashboards using the Elasticsearch Profile API, and what architectural strategies eliminate expensive aggregation pipelines?

**Detailed Answer**:

#### Profiling Slow Queries
When a Kibana dashboard is slow, identify the exact slow query via Kibana Dev Tools or Elasticsearch Slow Logs (`index.search.slowlog.threshold.query.warn: 2s`).

Execute the targeted search body using the Elasticsearch **Profile API** by appending `"profile": true`:

```json
POST /logs-prod-*/_search
{
  "profile": true,
  "size": 0,
  "query": {
    "range": {
      "@timestamp": { "gte": "now-7d", "lte": "now" }
    }
  },
  "aggs": {
    "unique_users": {
      "cardinality": {
        "field": "user.id.keyword"
      }
    }
  }
}
```

#### Diagnostic Evaluation of Profile Output
Analyze the returned `profile.shards` array:
1. `query`: Look for `build_scorer` or `next_doc` execution time. High `next_doc` indicates leading wildcard searches (`*term`) or unindexed script filters scanning entire documents.
2. `rewrite_time`: High rewrite times occur when wildcard or prefix queries match millions of unique terms in the dictionary.
3. `aggregations`: Analyze `time_in_nanoseconds`. High aggregation execution times often trace back to high-cardinality `terms` aggregations or expensive `cardinality` (HyperLogLog++) metric calls across vast document sets.

#### Architectural Strategies to Eliminate Expensive Aggregation Pipelines
1. **Use Data Streams and Downsampling**:
   Enable downsampling on older ILM time-series indices to reduce index size by pre-aggregating metrics (e.g., `min`, `max`, `sum`, `value_count`) over uniform temporal buckets (e.g., 1 hour).

2. **Replace Runtime Fields with Index-Time Ingest Pipelines**:
   Calculating complex logic via Painless scripts in runtime fields during query execution is slow. Shift computationally heavy parsing upstream using Ingest Node Pipelines with processors (`grok`, `dissect`, `script`) to index fields statically.

3. **Global Ordinals Pre-loading**:
   When aggregating over high-cardinality `keyword` fields, Elasticsearch builds an in-memory data structure called Global Ordinals. Delaying this to query execution time causes first-query latency spikes. Configure Global Ordinals to load at index refresh time:
   ```json
   PUT /logs-prod-v1/_mapping
   {
     "properties": {
       "user.id": {
         "type": "keyword",
         "eager_global_ordinals": true
       }
     }
   }
   ```

4. **Composite Aggregations for Large Pagination**:
   Avoid heavy multi-bucket deep pagination using traditional `terms` aggregations. Implement `composite` aggregations with pagination keys to aggregate multi-gigabyte indices predictably.

**Production Scenario / Practical Example**:
A platform team reported that a core Kibana operational dashboard timed out after 30 seconds when visualizing historical HTTP metrics across 2 billion documents. 

**Root Cause**:
The dashboard executed a dynamic `cardinality` aggregation on an unindexed `client_ip` field parsed via a runtime script field on every dash refresh.

**Remediation Steps**:
1. Removed the runtime script field entirely. Added an ingest pipeline processor to parse `client_ip` at ingest time:
   ```json
   PUT /_ingest/pipeline/parse_ip_pipeline
   {
     "processors": [
       {
         "grok": {
           "field": "message",
           "patterns": ["%{IP:client_ip}"]
         }
       }
     ]
   }
   ```
2. Applied eager global ordinals on the mapping:
   ```json
   PUT /logs-app-*/_mapping
   {
     "properties": {
       "client_ip": {
         "type": "ip",
         "eager_global_ordinals": true
       }
     }
   }
   ```
3. Enabled Shard Request Caching on static indices:
   ```json
   PUT /logs-app-*/_settings
   {
     "index.requests.cache.enable": true
   }
   ```
Result: Dashboard loading times dropped from 30+ seconds (timeout) to 680ms.

---

### Q45. Write enterprise-grade Prometheus Alerting Rules using `prometheus-elasticsearch-exporter` metrics to detect cluster health degrading, threadpool rejections, JVM memory saturation, and disk watermarks.

**Detailed Answer**:
In enterprise production deployments, monitoring Elasticsearch via the `prometheus-elasticsearch-exporter` provides real-time cluster telemetry. Below is a complete, production-validated `PrometheusRule` Custom Resource definition written for the Prometheus Operator.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: elasticsearch-alert-rules
  namespace: monitoring
  labels:
    role: alert-rules
    tier: logging
spec:
  groups:
  - name: elasticsearch.rules
    rules:

    # 1. Cluster Status RED Alert
    - alert: ElasticsearchClusterRed
      expr: elasticsearch_cluster_health_status{color="red"} == 1
      for: 1m
      labels:
        severity: critical
        tier: infra
      annotations:
        summary: "Elasticsearch Cluster Status RED"
        description: "Cluster {{ $labels.cluster }} status is RED. Primary shards are unassigned. Immediate intervention required."
        runbook_url: "https://wiki.enterprise.io/sre/runbooks/elasticsearch-red"

    # 2. Cluster Status YELLOW Alert
    - alert: ElasticsearchClusterYellow
      expr: elasticsearch_cluster_health_status{color="yellow"} == 1
      for: 15m
      labels:
        severity: warning
        tier: infra
      annotations:
        summary: "Elasticsearch Cluster Status YELLOW"
        description: "Cluster {{ $labels.cluster }} has been YELLOW for >15m. Replica shards are unassigned."

    # 3. Write Threadpool Rejections Spiking
    - alert: ElasticsearchWriteThreadPoolRejections
      expr: rate(elasticsearch_threadpool_rejected_count{type="write"}[5m]) > 5
      for: 2m
      labels:
        severity: critical
        tier: application
      annotations:
        summary: "Elasticsearch Write Threadpool Dropping Operations"
        description: "Node {{ $labels.node }} on cluster {{ $labels.cluster }} is rejecting write executions (rate > 5/sec). Ingestion pipeline is facing backpressure."

    # 4. JVM Memory Heap Saturation (>85%)
    - alert: ElasticsearchJVMHeapMemoryHigh
      expr: (elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"}) * 100 > 85
      for: 5m
      labels:
        severity: warning
        tier: infra
      annotations:
        summary: "Elasticsearch Node JVM Heap > 85%"
        description: "Node {{ $labels.node }} JVM Heap memory usage is at {{ $value | printf \"%.2f\" }}% for over 5 minutes. High risk of STW GC pauses."

    # 5. Disk Watermark Threshold Breach (<15% Free Space)
    - alert: ElasticsearchDiskWatermarkHigh
      expr: (elasticsearch_filesystem_data_free_bytes / elasticsearch_filesystem_data_size_bytes) * 100 < 15
      for: 5m
      labels:
        severity: critical
        tier: storage
      annotations:
        summary: "Elasticsearch Node Disk Free Space < 15%"
        description: "Node {{ $labels.node }} disk free space dropped to {{ $value | printf \"%.2f\" }}%. Approaches flood-stage watermark (95%). Clear indices or expand storage."

    # 6. Master Node Quorum Risk / Missing Master
    - alert: ElasticsearchNoMasterElected
      expr: elasticsearch_number_of_nodes{role="master"} < 1
      for: 30s
      labels:
        severity: page
        tier: infra
      annotations:
        summary: "Elasticsearch Cluster Has No Elected Master Node"
        description: "Cluster {{ $labels.cluster }} has 0 active master nodes. The cluster is unable to process cluster state changes."
```

**Production Scenario / Practical Example**:
During a black-friday traffic spike, the `ElasticsearchWriteThreadPoolRejections` and `ElasticsearchJVMHeapMemoryHigh` alerts fired simultaneously in PageDuty. 

**Incident Workflow Triggered by Alerts**:
1. Alert Payload provided labels: `cluster="prod-analytics"`, `node="data-node-03"`.
2. SRE clicked `runbook_url`, which pointed to the internal automated triage runbook.
3. Automatically triggered a horizontal scale-up event on the StatefulSet via Kubernetes HPA, adding 4 additional data nodes to redistribute partition write loads while vector buffering queues absorbed the brief ingest spike.

---

### Q46. Draft a detailed Incident Root Cause Analysis (RCA) document for a production outage caused by an un-optimized wildcard search triggering a cascading node crash across a multi-tenant cluster.

**Detailed Answer**:

# Incident Root Cause Analysis (RCA)

**Incident Title**: Production Logging Cluster Outage via Cascading JVM Heap Exhaustion  
**Date of Incident**: March 14, 2026  
**Severity**: Sev-1 (Critical)  
**Impact**: 100% loss of logging ingestion and search capabilities for 2 hours, 14 minutes.  
**Author**: Lead Site Reliability Engineer  

---

### 1. Executive Summary
On March 14, 2026, at 13:05 UTC, the primary logging cluster (`es-log-prod`) consisting of 24 data nodes and 3 master nodes suffered a cascading cluster outage. An automated analytics script submitted an un-optimized, leading wildcard aggregation query (`*error_code*`) across 90 days of unindexed raw payload data. This operation triggered massive global ordinal calculations and heavy object allocations in the JVM Heap, driving multiple data nodes into 30+ second Stop-The-World (STW) GC pauses. Master nodes marked these responsive nodes as failed, initiating massive parallel shard reallocations that overloaded remaining healthy nodes, crashing the entire data tier. Full service was restored at 15:19 UTC after query mitigation and controlled cluster initialization.

---

### 2. Event Timeline

| Time (UTC) | Event / Action Taken |
| :--- | :--- |
| **13:05:00** | Automated report runner fires long-term analytics job querying `logs-prod-*` index patterns. |
| **13:06:22** | CPU utilization across Data Nodes 01-06 spikes to 100%. JVM Heap usage on these nodes reaches 98%. |
| **13:07:45** | Prometheus fires `ElasticsearchJVMHeapMemoryHigh` and `ElasticsearchWriteThreadPoolRejections` alerts. |
| **13:09:10** | Data Nodes 01-04 enter 35-second STW GC cycles. Master node drops them from cluster state. |
| **13:09:40** | Master node initiates automatic recovery, trying to re-allocate 1,200 primary/replica shards onto Nodes 07-24. |
| **13:12:00** | **Cascading Failure**: Massive I/O and memory strain during shard transfers cause Data Nodes 07-20 to trigger STW GC and fail heartbeat checks. Cluster Status turns `RED`. |
| **13:15:30** | Incident response team assembled. Incident Commander establishes command channel. |
| **13:22:00** | Ingestion pipeline (Logstash/Kafka) buffers backpressure on Kafka topic storage. |
| **13:40:00** | SRE isolates network traffic from the analytics reporting service IP address via security group. |
| **14:05:00** | SRE forces cluster circuit breakers to reset and sets auto-allocation to `none` to stop allocation loops: `PUT /_cluster/settings {"persistent":{"cluster.routing.allocation.enable":"none"}}`. |
| **14:30:00** | Orderly rolling restart of all 24 data nodes executed to flush corrupted JVM heaps. |
| **15:00:00** | Cluster re-established state. Toggled cluster routing allocation back to `all`. Shard recovery initiated smoothly. |
| **15:19:00** | Cluster status reaches `GREEN`. Kafka consumer lag fully drained. Escalation closed. |

---

### 3. Root Cause Analysis
1. **Unconstrained Search Query**: An external team deployed a reporting service that executed an un-analyzed wildcard regex search:
   ```json
   {
     "query": { "wildcard": { "payload": "*ERR_CONN_TIMEOUT*" } }
   }
   ```
   Because `payload` was indexed as a raw text field without n-gram tokenization, Lucene was forced to load the entire term dictionary into memory across 360 primary shards, scanning gigabytes of data sequentially.
2. **Lack of Query Protection Guardrails**: The cluster lacked settings to restrict heavy search execution contexts (`search.max_open_scroll_context`, query timeouts, max response sizes).
3. **Aggressive Failover Configuration**: The master node's fault detection settings dropped nodes prematurely during temporary 30-second GC pauses, initiating immediate, intensive shard reallocation that triggered the cascading failure across remaining healthy capacity.

---

### 4. Preventive & Corrective Actions (Action Items)

| ID | Action Item | Type | Owner | Target Date |
| :--- | :--- | :--- | :--- | :--- |
| **ACTION-01** | Apply explicit search query timeout defaults (`search.default_search_timeout: "30s"`) cluster-wide. | Preventative | SRE Team | Completed |
| **ACTION-02** | Configure index mapping templates to enforce `index.query.default_field` and disable leading wildcards via circuit breaker settings: `indices.query.bool.max_clause_count: 1024`. | Preventative | Data Architect | 2026-03-25 |
| **ACTION-03** | Implement dynamic rate-limiting and query blocking rules at the API Gateway level for Kibana / ES HTTP ports. | Remediation | Security | 2026-04-01 |
| **ACTION-04** | Tune cluster fault detection metrics (`cluster.fault_detection.follower_check.timeout: "30s"`) to avoid premature node eviction during temporary GC pressure. | Architecture | SRE Team | Completed |

---

### Q47. How do you recover an Elasticsearch cluster from a lost master node quorum (Raft split-brain / voting configuration loss)?

**Detailed Answer**:
Elasticsearch 7.x+ uses a Raft-like cluster coordination subsystem. Master election and cluster state updates rely on a dynamic **Voting Configuration**. The cluster maintains a set of master-eligible nodes that can vote in elections.

If a network partition isolates a majority of master-eligible nodes, or if physical hardware failures destroy a majority of master nodes simultaneously (e.g., losing 2 out of 3 master nodes), the cluster loses **Quorum**. In this state:
* No new master can be elected.
* Cluster state updates halt completely.
* Read/write requests to the cluster are blocked (`MasterNotDiscoveredException`).

#### Emergency Quorum Recovery Procedures

##### Scenario A: Master-eligible nodes are offline but recoverable
Do NOT re-configure cluster settings manually. Bring the failed master hardware back online. Once the offline master nodes boot up and re-join the network, they sync with the cluster state and restore quorum automatically.

##### Scenario B: Master nodes are permanently destroyed / lost
If master nodes are unrecoverable and you cannot bring a majority online, execute an **Unsafe Manual Bootstrapping** operation.

> **CRITICAL WARNING**: Unsafe bootstrapping MUST only be executed as a last resort when the lost master nodes are permanently dead. Running this on nodes while old master nodes are still running can cause catastrophic split-brain state and permanent data corruption.

**Step-by-Step Emergency Quorum Re-Configuration Runbook**:

1. **Stop All Remaining Nodes in the Cluster**:
   Gracefully stop the Elasticsearch service on ALL remaining master-eligible and data nodes to prevent state divergence.
   ```bash
   sudo systemctl stop elasticsearch
   ```

2. **Select One Master-Eligible Node as the Source of Truth**:
   Log into the master-eligible node containing the most up-to-date cluster metadata (check `data/nodes/0/_state/` timestamps).

3. **Execute Unsafe Node Bootstrapping Tool**:
   Run the `elasticsearch-node` command-line utility on the selected single master-eligible node as the `elasticsearch` user:
   ```bash
   /usr/share/elasticsearch/bin/elasticsearch-node unsafe-bootstrap
   ```
   *The tool will prompt for confirmation and output:*
   `Master node was successfully bootstrapped with cluster configuration...`

4. **Detach Old Lost Master Nodes from Voting Configuration**:
   On the bootstrapped master node, detach the dead master nodes from the voting state:
   ```bash
   /usr/share/elasticsearch/bin/elasticsearch-node detach-cluster-state
   ```

5. **Start the Single Bootstrapped Master Node**:
   Start Elasticsearch on that single node only:
   ```bash
   sudo systemctl start elasticsearch
   ```
   Check logs to confirm the node has elected itself as master.

6. **Re-Configure Voting Exclusions dynamically**:
   Add the IP/Name of the permanently destroyed master nodes to voting exclusions via the Cluster State API:
   ```bash
   POST /_cluster/voting_config_exclusions?node_names=master-node-dead-1,master-node-dead-2
   ```

7. **Join Remaining Nodes and Provision Replacement Masters**:
   Start Elasticsearch on the remaining data nodes. Provision new clean master nodes, configure their `discovery.seed_hosts` to point to the active master, and start them. They will join the new single-master consensus ring and automatically expand the voting configuration back to 3 nodes.

8. **Clear Exclusions**:
   Clear the temporary exclusions list once 3 stable masters are operating:
   ```bash
   DELETE /_cluster/voting_config_exclusions
   ```

**Production Scenario / Practical Example**:
An AWS availability zone outage permanently destroyed 2 out of 3 dedicated master nodes (`es-master-01` and `es-master-02`). The single surviving master (`es-master-03`) continuously threw errors: `[WARN][o.e.c.c.ClusterCoordinator] master not discovered or elected yet`.

**Recovery Workflow Execution**:
1. Confirmed via AWS console that instances `es-master-01` and `es-master-02` were completely unrecoverable due to underlying hypervisor hardware failure.
2. Stopped `elasticsearch` service across all data nodes and `es-master-03`.
3. Logged into `es-master-03` and executed terminal command:
   ```bash
   sudo -u elasticsearch /usr/share/elasticsearch/bin/elasticsearch-node unsafe-bootstrap
   ```
4. Started `es-master-03`. The node successfully logged: `[INFO][o.e.c.s.MasterService] elected-as-master`.
5. Provisioned two new EC2 instances (`es-master-04`, `es-master-05`), set `discovery.seed_hosts: ["es-master-03"]`, and started them.
6. Verified cluster recovery via API:
   ```bash
   GET /_cat/nodes?v&h=name,role,master
   # Showed es-master-03, 04, 05 with es-master-03 marked as primary elected master '*'.
   ```

---

### Q48. How do you design an enterprise Hot-Warm-Cold-Frozen storage tiering architecture using Index Lifecycle Management (ILM) and Searchable Snapshots?

**Detailed Answer**:
Enterprise tiering balances cost vs search performance by moving aging index data across distinct hardware profiles based on data retention requirements.

```
+-----------------------------------------------------------------------------------+
|                               HOT TIER                                            |
| Hardware: High CPU, NVMe SSDs, Fast Network | Workload: Active Indexing & Search  |
+-----------------------------------------------------------------------------------+
                                         |
                                         v (ILM Rollover: Size > 50GB OR Age > 1d)
+-----------------------------------------------------------------------------------+
|                               WARM TIER                                           |
| Hardware: Medium CPU, Standard SATA SSDs    | Workload: Read-Only, Force-Merged   |
+-----------------------------------------------------------------------------------+
                                         |
                                         v (ILM Transition: Age > 7d)
+-----------------------------------------------------------------------------------+
|                               COLD TIER                                           |
| Hardware: Low CPU, HDD / Local Cache        | Workload: Searchable Snapshots (S3) |
+-----------------------------------------------------------------------------------+
                                         |
                                         v (ILM Transition: Age > 30d)
+-----------------------------------------------------------------------------------+
|                              FROZEN TIER                                          |
| Hardware: Minimal CPU/RAM                   | Workload: Direct Object Store (S3)  |
+-----------------------------------------------------------------------------------+
                                         |
                                         v (ILM Transition: Age > 365d)
                                    [ DELETE ]
```

#### Node Roles Configuration
Assign specific node roles in `/etc/elasticsearch/elasticsearch.yml`:
* **Hot Nodes**: `node.roles: ["data_hot", "ingest", "master"]` (or dedicated master)
* **Warm Nodes**: `node.roles: ["data_warm"]`
* **Cold Nodes**: `node.roles: ["data_cold"]`
* **Frozen Nodes**: `node.roles: ["data_frozen"]`

#### Phase Lifecycle and Actions
1. **Hot Phase**: Ingests new data. Targets NVMe drives. Handles high write volume.
2. **Warm Phase**: Index is read-only. Run `forcemerge` to collapse Lucene segments to `1` per shard (frees up memory overhead and purges deleted documents). Shrink shard count if needed.
3. **Cold Phase**: Converts index to **Searchable Snapshots** (`fully_mounted` or `partially_mounted`). Shards are backed up to S3/GCS object storage. Cold nodes cache only frequently accessed segment indices locally.
4. **Frozen Phase**: Data resides exclusively in object storage (e.g., S3). Local nodes store zero data segments, fetching data on-demand during rare, deep historical queries.
5. **Delete Phase**: Removes snapshot metadata and permanently purges data from S3 after the explicit retention threshold (e.g., 365 days).

**Production Scenario / Practical Example**:
Configuring a complete enterprise ILM policy for security audit logs (`sec-audit-*`) via Elasticsearch REST API.

**Step 1: Register Object Storage Repository**:
```json
PUT /_snapshot/s3_cold_repository
{
  "type": "s3",
  "settings": {
    "bucket": "enterprise-es-backups-prod",
    "base_path": "cold-tier-snapshots",
    "compress": true
  }
}
```

**Step 2: Create ILM Policy**:
```json
PUT /_ilm/policy/sec_audit_ilm_policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "1d"
          },
          "set_priority": { "priority": 100 }
        }
      },
      "warm": {
        "min_age": "0ms",
        "actions": {
          "forcemerge": { "max_num_segments": 1 },
          "allocate": { "number_of_replicas": 1 },
          "set_priority": { "priority": 50 }
        }
      },
      "cold": {
        "min_age": "7d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "s3_cold_repository",
            "force_merge_index": false
          },
          "set_priority": { "priority": 0 }
        }
      },
      "frozen": {
        "min_age": "30d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "s3_cold_repository"
          }
        }
      },
      "delete": {
        "min_age": "365d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

**Step 3: Map Policy via Index Template**:
```json
PUT /_index_template/sec_audit_template
{
  "index_patterns": ["sec-audit-*"],
  "data_stream": {},
  "template": {
    "settings": {
      "index.lifecycle.name": "sec_audit_ilm_policy",
      "index.routing.allocation.include._tier_preference": "data_hot"
    }
  }
}
```
Result: Reduced overall EBS storage infrastructure spend by **68%** while preserving full query capabilities for 1 year of compliance data.

---

### Q49. How do you troubleshoot backpressure in Logstash pipelines, tune worker threads, and configure Persistent Queues (PQ) for zero data loss?

**Detailed Answer**:

#### Logstash Pipeline Architecture
Logstash processing pipelines consist of three main stages:
`Input -> Queue (In-Memory or Persistent) -> Worker Threads (Filters) -> Output Batching`

When output destinations (like Elasticsearch) slow down or fail, backpressure propagates upstream through the worker threads back to the inputs. If inputs cannot buffer incoming traffic (e.g., Syslog over UDP), logs are permanently lost.

#### Diagnostic Workflow for Logstash Bottlenecks
Use the Logstash Monitoring API to inspect pipeline thread execution performance:

```bash
curl -XGET 'http://localhost:9600/_node/stats/pipelines?pretty'
```

Key Diagnostic Indicators:
* **Filter Stage Bottleneck**: High `events.duration_in_millis` relative to `events.out` in filter sections. Indicates slow execution in complex Grok regexes, Ruby scripts, or DNS lookups.
* **Output Stage Bottleneck**: High `queue_push_duration_in_millis` and high duration in the output section indicates Elasticsearch ingestion threadpool rejection or network latency.

#### Persistent Queues (PQ) Architecture
By default, Logstash uses an in-memory queue that holds events in RAM. If Logstash crashes or loses power, buffered events are lost. 

Enabling **Persistent Queues (PQ)** writes incoming events directly to disk before they are processed by filters and outputs. PQ provides:
1. **At-Least-Once Delivery**: Guarantees zero data loss during process crashes.
2. **Absorbs Spikes**: Acts as an internal buffer when Elasticsearch undergoes maintenance or experiences write threadpool rejections.

#### Logstash Configuration Tuning Parameters (`logstash.yml`)
* `pipeline.workers`: Number of parallel threads executing filters and outputs. Set this equal to the host's physical CPU core count.
* `pipeline.batch.size`: Maximum number of events a worker thread collects from the queue before executing filters and output. Increase (e.g., `125` to `500` or `1000`) for high-throughput environments to maximize Elasticsearch bulk API efficiency.
* `pipeline.batch.delay`: Time (ms) to wait for a batch to fill before dispatching. Default is `50ms`.

**Production Scenario / Practical Example**:
A Logstash server processing firewalls logs was crashing due to Heap OutOfMemory during traffic spikes, dropping up to 20% of Syslog events.

**Step 1: Identified Grok Bottleneck via Monitoring API**:
```bash
curl -s http://localhost:9600/_node/stats/pipelines/main | jq '.pipelines.main.plugins.filters'
# Results showed grok filter taking 94% of total pipeline processing time due to severe regex backtracking.
```

**Step 2: Optimized Inefficient Grok Patterns**:
Replaced generic `DATA` and `GREEDYDATA` patterns with explicit patterns (`NOTSPACE`, `INT`, `IP`) and anchored patterns with `^` to stop uncontrolled backtracking:
* *Un-optimized Grok*: `%{DATA:src_ip} %{DATA:dst_ip} %{GREEDYDATA:msg}`
* *Optimized Grok*: `^%{IP:src_ip} %{IP:dst_ip} %{NOTSPACE:msg}`

**Step 3: Configured Persistent Queues in `/etc/logstash/logstash.yml`**:
```yaml
pipeline.workers: 16                           # Matches host CPU core count
pipeline.batch.size: 500                       # Enlarged batch size for ES bulk API performance
pipeline.batch.delay: 50

# Persistent Queue Settings
queue.type: persistent                         # Switch from memory to disk
queue.page_capacity: 64mb                      # Size of individual queue page files
path.queue: /var/lib/logstash/queue            # Mount point on dedicated high-speed SSD
queue.max_bytes: 50gb                          # Cap queue growth at 50GB
queue.drain: false                             # Keep queue intact during shutdown
```

**Step 4: Restarted Logstash**:
```bash
sudo systemctl restart logstash
```
Result: Logstash successfully survived total Elasticsearch cluster write freezes by safely buffering up to 50GB of log bursts to disk without losing a single document or running out of JVM heap.

---

### Q50. How do you design and troubleshoot Cross-Cluster Replication (CCR) and Cross-Cluster Search (CCS) architectures across multi-region cloud environments?

**Detailed Answer**:

#### Cross-Cluster Search (CCS) vs. Cross-Cluster Replication (CCR)
* **CCS (Cross-Cluster Search)**: Allows a single local cluster to execute queries across multiple remote Elasticsearch clusters without replicating underlying data. Only query request structures and final result payloads cross the network.
* **CCR (Cross-Cluster Replication)**: Active-passive streaming replication of specific indices from a **Leader Cluster** to a **Follower Cluster** across regions for disaster recovery (DR) or localized read operations.

```
                  CROSS-CLUSTER SEARCH (CCS)
        +--------------------------------------------+
        | Local Kibana / ES Node (Region: us-east-1) |
        +--------------------------------------------+
                      /                \
          Search Req /                  \ Search Req
                    v                    v
      +-------------------+        +-------------------+
      | Remote Cluster 1  |        | Remote Cluster 2  |
      | (Region: eu-west-1|        | (Region: ap-south-|
      +-------------------+        +-------------------+

                  CROSS-CLUSTER REPLICATION (CCR)
      +-------------------+        +-------------------+
      |  Leader Cluster   |        |  Follower Cluster |
      | (Region: us-east-1| ======>| (Region: us-west-2|
      |   (Active Writes) |  Trans | (Read-Only Copy)  |
      +-------------------+  log   +-------------------+
```

#### Diagnostic Strategy for Network & Authentication Failures

##### 1. Transport Connection & Network Latency
CCS/CCR use the **Transport Protocol** (port `9300` by default), NOT the HTTP REST API (port `9200`). Verify firewall rules, VPC peering, and Security Groups allow bidirectional TCP communication on port `9300` between all nodes in both clusters.

Check remote cluster connectivity status using:
```bash
GET /_remote/info
```

##### 2. Authentication & TLS Security Requirements
Both clusters MUST share a trusted PKI infrastructure. Mutual TLS (mTLS) with aligned CA certificates must be configured. Furthermore, user credentials executing queries must exist on both clusters with matching RBAC privileges.

#### Troubleshooting Broken CCR Follower Pipelines
If a follower index falls behind or encounters unrecoverable mapping mismatches, inspect the CCR status API:

```bash
GET /<follower_index>/_ccr/stats
```

Look for `last_exception` errors. Common recovery failures include:
* **Retention Leases Expired**: If the follower index stays offline longer than `index.soft_deletes.retention_lease.period` (default 12 hours) on the leader, Lucene soft deletes are garbage collected on the leader. The follower cannot catch up via translog and requires full re-indexing.

**Production Scenario / Practical Example**:
An enterprise running an Active-Passive Disaster Recovery setup between AWS `us-east-1` (Leader) and `us-west-2` (Follower) reported that historical security event replication broke following a WAN network disruption, leaving `sec-events-follower` stalled.

**Step-by-step Troubleshooting and Resolution**:

1. Logged into the Follower Cluster (`us-west-2`) and checked CCR stats:
   ```bash
   GET /sec-events-follower/_ccr/stats
   ```
   *Response output:*
   ```json
   {
     "indices": [
       {
         "index": "sec-events-follower",
         "fatal_exception": {
           "type": "illegal_argument_exception",
           "reason": "operations with sequence numbers [...] have been processed, but retention lease was lost"
         }
       }
     ]
   }
   ```

2. **Pause the Replication Stream**:
   ```bash
   POST /sec-events-follower/_ccr/pause_follow
   ```

3. **Close the Follower Index to prepare for reset**:
   ```bash
   POST /sec-events-follower/_close
   ```

4. **Unfollow the Leader Index** (converts index from follower read-only mode to standard index):
   ```bash
   POST /sec-events-follower/_ccr/unfollow
   ```

5. **Re-initialize Replication via Bootstrap Auto-Follow Engine**:
   To recover from the missing retention leases without manual index deletion, execute a clean follow command pointing to the leader cluster connection (`us-east-1-cluster`):
   ```bash
   DELETE /sec-events-follower
   
   PUT /sec-events-follower/_ccr/follow?wait_for_active_shards=auto
   {
     "remote_cluster": "us-east-1-cluster",
     "leader_index": "sec-events-leader",
     "settings": {
       "index.number_of_replicas": 1
     }
   }
   ```

6. **Increased Retention Lease Periods on Leader Index Template** to prevent recurrence during long WAN disruptions:
   ```json
   PUT /_template/sec_events_leader_template
   {
     "index_patterns": ["sec-events-*"],
     "settings": {
       "index.soft_deletes.retention.lease.period": "7d"
     }
   }
   ```
Result: Follower cluster successfully initiated a fresh snapshot-based bootstrap from the leader, caught up to real-time replication in 18 minutes, and was protected against future WAN outages lasting up to 7 days.