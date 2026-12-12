# Prometheus - Part 1 - Technical Study Guide & Notes

# Prometheus Master Class (Part 1/3): Core Foundations, Topologies, & Engineering Operations

---

## 1. Part Introduction & Scope

This study guide covers the foundational architecture, core internal mechanics, configurations, and baseline deployment topologies of **Prometheus**. Designed for senior infrastructure engineers, SREs, and cloud architects, this guide skips high-level conceptual overviews and focuses on the production realities of operating Prometheus at scale.

### Scope of Part 1
* **Internal Mechanics & TSDB Architecture:** In-memory Head block mechanics, Write-Ahead Log (WAL), Gorilla TSDB compression algorithms (XOR bitwise floating-point encoding, timestamp delta-of-delta), block compaction cycles, memory-mapped files (`mmap`), and out-of-order ingestion window management.
* **Metric Models & Mathematical Fundamentals:** Counter, Gauge, Histogram, and Summary metrics. Internal data structures, client-side quantile computation vs. server-side `histogram_quantile()` linear interpolation, and exact PromQL query execution pathways.
* **Basic & Standalone Topologies:** Single-node Prometheus deployments, static file-based service discovery (`file_sd_configs`), systemd lifecycle management, and scraping agent architectures (`node_exporter`).
* **Configuration & Operational Standard:** Deep flag-level breakdown of the `prometheus` daemon and `promtool` utility. Production-hardened `prometheus.yml`, web configuration (TLS 1.3, basic auth), systemd unit files, and alerting rules.
* **Security, Observability & RCA:** TLS/mTLS setup, RBAC boundaries, self-monitoring metrics, and Root Cause Analysis (RCA) playbooks for OOM kills, WAL corruption, and scrape timeouts.

---

## 2. Why Core Foundations Are Critical for High-Availability Systems

Operating Prometheus in enterprise environments requires understanding its performance limits and data model behavior under load. Prometheus relies on an **in-memory-first TSDB design with synchronous scraping mechanics**. Misconfigurations at the foundational level directly impact the availability of your monitoring infrastructure.

```
+-----------------------------------------------------------------------------------+
|                            Prometheus Failure Cascades                             |
+-----------------------------------------------------------------------------------+
|  High-Cardinality Metric Ingestion  -->  Unbounded Head Block Memory Expansion   |
|                                                                                   |
|  Memory Exhaustion (OOM Kills)       <--  Linux Out-Of-Memory Killer Triggers       |
|                                                                                   |
|  Unclean Shutdown / WAL Corruption  -->  Long Startup Times & Replay Bottlenecks  |
|                                                                                   |
|  Monitoring Downtime                -->  Total Loss of Observability & Alerting   |
+-----------------------------------------------------------------------------------+
```

### Critical Operational Guarantees
1. **Predictable Resource Allocation:** Prometheus memory consumption scales linearly with the number of *active time series* ($N_{\text{series}}$) and the rate of sample ingestion ($R_{\text{samples}}$). Understanding TSDB chunking and sample overhead prevents out-of-memory (OOM) failures during traffic surges.
2. **Reliable Failure Isolation:** The **pull model** decouples metric collection from monitoring engine health. If target workloads freeze or experience network isolation, Prometheus fails gracefully by failing scrape jobs and updating the `up` synthetic metric, preventing cascading network saturation back-pressure.
3. **Data Integrity During Crashes:** Prometheus relies on an uncompressed Write-Ahead Log (WAL) written to persistent disk before committing samples to the in-memory Head block. Understanding WAL append semantics ensures zero data loss during node failures.
4. **Alerting Dependability:** Incorrect mathematical processing of metrics (such as evaluating `rate()` over a Gauge instead of a Counter, or improper handling of counter resets) causes false positive or false negative alerts, violating System Level Objectives (SLOs).

---

## 3. Real-World Enterprise Use Cases

### Use Case 1: Infrastructure Fleet Observability (Bare-Metal & Hybrid Cloud)
* **Architecture:** A enterprise deployment monitoring 5,000+ bare-metal servers and virtual instances using `node_exporter` and custom hardware exporters. Prometheus instances run on isolated control-plane nodes across three data centers.
* **Implementation Details:** Serviced via file-based dynamic service discovery (`file_sd_configs`), where an internal CMDB continuously pushes target updates to localized JSON/YAML files watched by Prometheus via `inotify`.
* **SLA/SLO Scale:** 2,500,000 total active metrics per regional server; 15-second scrape intervals; 30-day local retention backed by hourly block snapshots; sub-second alert evaluation loops.

### Use Case 2: Kubernetes Core Control Plane & Master Node Baseline
* **Architecture:** Standalone Prometheus instances running per Kubernetes cluster monitoring core API servers, `etcd` clusters, `kube-scheduler`, and `kube-controller-manager`.
* **Implementation Details:** Direct integration with Kubernetes API using `role: endpoints` and `role: node` service discovery. Hardened via mTLS authentication using Kubernetes Service Account Bearer Tokens and client certificates.
* **SLA/SLO Scale:** 50,000 target pods per cluster; strict Memory Limits ($64\text{GB}$ RAM limit, $16$ vCPUs); high target churn isolation using sample and target bounds (`sample_limit: 10000` per scrape configuration).

---

## 4. Comprehensive Architecture Explanation

Prometheus uses an **autonomous single-node architecture** with an in-memory Time Series Database (TSDB), an internal HTTP retrieval engine, a PromQL evaluation engine, and an alerting rule dispatcher.

### Architectural Diagram

```
+--------------------------------------------------------------------------------------------------------------------+
|                                               PROMETHEUS ENGINE INTERNALS                                          |
|                                                                                                                    |
|   +-------------------+          +-----------------------------------------------------------------------------+   |
|   | Target Discovery  |          |                            SCRAPE RETRIEVAL MANAGER                         |   |
|   | (File SD / K8s)   |--------->| - Target Pool Construction   - Scrape Loop Timers   - Metric Relabeling     |   |
|   +-------------------+          +-----------------------------------------------------------------------------+   |
|                                                                         | (Scrape HTTP GET /metrics)               |
|                                                                         v                                          |
|                                          +--------------------------------------------------------------------+    |
|                                          |                   TSDB INGESTION PIPELINE                          |    |
|                                          | - Validation & Metric Parsing  - Sample Append                      |    |
|                                          +--------------------------------------------------------------------+    |
|                                                                         |                                          |
|                                           +-----------------------------+-----------------------------+            |
|                                           |                                                           |            |
|                                           v                                                           v            |
|                       +---------------------------------------+                   +-----------------------+        |
|                       |            HEAD BLOCK (RAM)           |                   |    WRITE-AHEAD LOG    |        |
|                       | - Active Time Series Hash Map         |                   |         (WAL)         |        |
|                       | - In-Memory Chunks (Gorilla Encoding) |                   | - Disk Append Log     |        |
|                       | - mmap Chunk Files (Recent Closed)    |                   | - 128MB Segment Files |        |
|                       +---------------------------------------+                   +-----------------------+        |
|                                           |                                                           |            |
|                                           +-----------------------------+-----------------------------+            |
|                                                                         | (2-Hour Compaction Window)               |
|                                                                         v                                          |
|                                          +--------------------------------------------------------------------+    |
|                                          |                   PERSISTENT DISK BLOCKS (2h, 6h, 24h)              |    |
|                                          | - Chunk Data (Compressed)    - Inverted Index (index file)         |    |
|                                          | - Meta JSON (Stats/Min-Max)  - Tombstone Files                      |    |
|                                          +--------------------------------------------------------------------+    |
|                                                                         ^                                          |
|                                                                         | (PromQL Queries)                         |
|   +-------------------+                  +------------------------------+-------------------------------------+    |
|   |  Alertmanager     |<-----------------|                         PROMQL ENGINE                              |    |
|   |  (Push Notifications)                | - Rule Evaluation (Alert/Record) - Web API Engine (/api/v1/query)   |    |
|   +-------------------+                  +---------------------------------------------------------------------+    |
|                                                                                                                    |
+--------------------------------------------------------------------------------------------------------------------+
```

### Core Execution Subsystems

#### 1. Discovery & Retrieval Manager
The Retrieval Manager manages targets identified by service discovery mechanisms. For each target, it executes an isolated execution loop:
* Resolves DNS/Endpoints.
* Applies target-level `relabel_configs` (drops targets, modifies scheme/address, replaces labels).
* Issues HTTP/HTTPS `GET` requests to the configured metrics endpoint (e.g., `/metrics`).
* Applies `metric_relabel_configs` to drop or rewrite individual scraped metrics before writing to the TSDB.

#### 2. TSDB Ingestion & Memory Architecture
Data flows into the TSDB through a multi-stage ingestion pipeline:
* **Write-Ahead Log (WAL):** Incoming samples are appended to an uncompressed, on-disk WAL in $128\text{MB}$ segments using sequential IO calls. This protects against data loss in the event of an unclean shutdown.
* **Head Block:** Concurrently, samples are appended to the in-memory **Head Block**. The Head block stores active series in a lock-free hash map. Timestamps and float values are stored in dynamic memory chunks using **Gorilla compression**.
* **Memory-Mapped Chunks (`mmap`):** When an in-memory chunk reaches 120 samples or 2 hours of data, it is cut and converted into a read-only memory-mapped file on disk, freeing active RAM while remaining queryable.
* **Persistent Disk Blocks:** Every 2 hours, the compaction thread processes the mmapped Head block data and flushes a self-contained **2-hour TSDB Block** to persistent disk.

#### 3. Compaction Engine
Background processes continuously merge smaller 2-hour blocks into larger blocks (6 hours, 24 hours) up to a limit defined by retention settings. During compaction:
* Duplicate and deleted series (marked in `tombstones` files) are removed.
* Inverted index structures (`index` files containing posting lists for label names/values) are rewritten for query efficiency.

#### 4. Rule Evaluation Engine & PromQL Processor
At user-defined intervals (`evaluation_interval`), the Rule Engine executes expressions:
* **Recording Rules:** Computes complex calculations and writes synthetic time series back into the TSDB.
* **Alerting Rules:** Evaluates boolean expressions. If `true` for longer than the specified `for` duration, the alert transitions from `PENDING` to `FIRING` status and is dispatched to the Alertmanager via HTTP POST API payload.

---

## 5. Components, Metrics Data Model, & TSDB Internals

### The Data Model Layout
Every sample in Prometheus consists of:
1. **Metric Identifier & Labels:** A key-value pair map defining identity. Syntactically, the metric name is stored as the label `__name__`.
   * *Example:* `http_requests_total{method="POST", handler="/api/v1/checkout"}` is equivalent to `{__name__="http_requests_total", method="POST", handler="/api/v1/checkout"}`.
2. **Timestamp:** A 64-bit integer tracking milliseconds since Unix Epoch.
3. **Value:** A 64-bit IEEE 754 floating-point number (`float64`).

### The Four Metric Types

```
+----------------------------------------------------------------------------------------------------------+
|                                    PROMETHEUS METRIC TYPES MATRIX                                        |
+-----------+--------------------------------+-------------------------------------+-----------------------+
| Type      | Semantic Behavior              | Inverted Index Representation       | Math Engine Usage     |
+-----------+--------------------------------+-------------------------------------+-----------------------+
| Counter   | Monotonically increasing value | Single time-series. Resets to 0     | Must use rate(),      |
|           | (only resets on process restart| on process restart.                 | increase(), irate().  |
|           | or explicit reset).            |                                     | Never use raw values. |
+-----------+--------------------------------+-------------------------------------+-----------------------+
| Gauge     | Arbitrary value that moves     | Single time-series tracking state   | Use raw values,       |
|           | up or down (e.g. Memory, CPU,  | snapshots over time.                | avg_over_time(),      |
|           | Temperature, Queues).          |                                     | delta(), predict_linear()|
+-----------+--------------------------------+-------------------------------------+-----------------------+
| Histogram | Cumulative counters split into | Appends `_bucket{le="v"}`,          | Aggregated using      |
|           | configurable upper-bound       | `_count`, and `_sum` series         | histogram_quantile()  |
|           | threshold buckets.             | dynamically.                        | across targets.       |
+-----------+--------------------------------+-------------------------------------+-----------------------+
| Summary   | Client-side computed quantiles | Appends `{quantile="0.99"}`,        | Cannot be aggregated  |
|           | over sliding time windows.     | `_count`, and `_sum` series.        | across targets. Avoid |
|           |                                |                                     | in modern setups.     |
+-----------+--------------------------------+-------------------------------------+-----------------------+
```

#### Detailed Breakdown: Histogram vs. Summary Metrics

##### Histogram Mechanics
A Histogram samples observations (e.g., request durations) and counts them in configurable buckets while calculating a cumulative sum.

Exposed series for metric `http_request_duration_seconds`:
* `http_request_duration_seconds_bucket{le="0.05"}` 2400
* `http_request_duration_seconds_bucket{le="0.1"}` 4800
* `http_request_duration_seconds_bucket{le="0.5"}` 5100
* `http_request_duration_seconds_bucket{le="+Inf"}` 5105
* `http_request_duration_seconds_sum` 142.5
* `http_request_duration_seconds_count` 5105

*Server-Side Mathematical Quantile Computation:*
To compute the 95th percentile request latency across an entire fleet over a 5-minute rate window:

$$\text{Quantile}_{0.95} = \text{histogram\_quantile}\left(0.95, \sum_{\text{job}}\left(\text{rate}\left(\text{http\_request\_duration\_seconds\_bucket}[5\text{m}]\right)\right)\right)$$

*Mathematical Foundation:* `histogram_quantile` uses **linear interpolation** within the bucket boundaries where the target quantile resides. The accuracy depends on how closely spaced the bucket `le` boundaries are configured.

##### Summary Mechanics
Calculated directly on the client application using a sliding time window algorithm (such as CKMS quantiles).

Exposed series:
* `http_request_duration_seconds{quantile="0.5"}` 0.012
* `http_request_duration_seconds{quantile="0.95"}` 0.084
* `http_request_duration_seconds{quantile="0.99"}` 0.410
* `http_request_duration_seconds_sum` 142.5
* `http_request_duration_seconds_count` 5105

*Critical Failure Mode:* You **cannot** average or mathematically combine quantiles across multiple application instances. $\text{Avg}(\text{p95 instance A}, \text{p95 instance B}) \neq \text{System Level p95}$. Consequently, Summaries should generally be avoided unless client-side strict SLA calculation is required without server computation cost.

### TSDB Internal Storage Mechanics & Compression

#### 1. Gorilla Timestamp Encoding (Delta-of-Delta)
Timestamps are stored as 64-bit integers (milliseconds). Since scrapes occur at regular intervals (e.g., every 15s), timestamp deltas are often constant.
* $T_1 = 1600000000$, $\Delta_1 = T_1 - T_0 = 15000$
* $T_2 = 160000015$, $\Delta_2 = T_2 - T_1 = 15015$
* $D = \Delta_2 - \Delta_1 = +15$ (Delta-of-Delta)

Prometheus stores $D$ using bit-length variable encoding:
* If $D = 0$, store bit `0`. (1 bit overhead per sample)
* If $-63 \le D \le 64$, store bit prefix `10` followed by 7 bits of value.
* If $-255 \le D \le 256$, store bit prefix `110` followed by 9 bits of value.
* If $-2047 \le D \le 2048$, store bit prefix `1110` followed by 12 bits of value.
* Otherwise, store bit prefix `1111` followed by full 32-bit delta.

This compression reduces timestamp overhead from 8 bytes to **~1.37 bytes per sample**.

#### 2. Gorilla Value Encoding (XOR Bitwise Floating-Point Compression)
Float64 values are encoded by computing the XOR value between the current floating-point bit layout and the previous floating-point bit layout:

$$\text{XOR\_Value} = V_{\text{current}} \oplus V_{\text{previous}}$$

* If $\text{XOR\_Value} = 0$ (value didn't change), write single bit `0`.
* If $\text{XOR\_Value} \neq 0$:
  * Bit `1` + control bit `0`: If the number of leading and trailing zero bits in $\text{XOR\_Value}$ are within the block of previous leading and trailing zero bits, store meaningful bits only.
  * Bit `1` + control bit `1`: Store length of leading zero bits (5 bits) + length of meaningful bit sequence (6 bits) + meaningful bits.

This compression reduces 8-byte float64 values to **~1.3 bytes per sample** in production workloads. Overall, Prometheus averages **1.3 to 1.5 bytes total per raw sample on disk**.

---

## 6. Step-by-Step Production Implementation Guide

This section outlines deploying Prometheus directly on enterprise Enterprise Linux (RHEL 9 / Rocky Linux 9 / Ubuntu 22.04 LTS) using systemd.

```
+----------------------------------------------------------------------------------+
|                            Target Linux Filesystem Layout                        |
+----------------------------------------------------------------------------------+
| Path                         | Owner               | Purpose                     |
+------------------------------+---------------------+-----------------------------+
| /etc/prometheus/             | root:prometheus     | Configuration files         |
| /etc/prometheus/rules/       | root:prometheus     | Recording and Alert rules   |
| /etc/prometheus/certs/       | root:prometheus     | TLS Certificates & Keys     |
| /var/lib/prometheus/         | prometheus:prom...  | TSDB storage engine directory|
| /usr/local/bin/prometheus    | root:root           | Prometheus Binary           |
| /usr/local/bin/promtool      | root:root           | Prometheus Management CLI   |
+------------------------------+---------------------+-----------------------------+
```

### Step 1: System User and Directory Tree Creation
Execute the following commands as `root`:

```bash
set -euo pipefail

# Create system security group and isolated system user
groupadd --system prometheus
useradd --system -g prometheus -d /var/lib/prometheus -s /sbin/nologin prometheus

# Prepare production directory hierarchy
mkdir -p /etc/prometheus/rules
mkdir -p /etc/prometheus/certs
mkdir -p /var/lib/prometheus

# Enforce strict permission masks
chmod 0750 /etc/prometheus
chmod 0750 /etc/prometheus/rules
chmod 0700 /etc/prometheus/certs
chmod 0750 /var/lib/prometheus

chown -R root:prometheus /etc/prometheus
chown -R prometheus:prometheus /var/lib/prometheus
```

### Step 2: Extract & Install Binary Tooling
Download and verify the official release binaries (adjusting for architecture and target release version):

```bash
PROM_VERSION="2.51.0"
curl -sSLO "https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz"
curl -sSLO "https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/sha256sums.txt"

# Verify cryptographic hash integrity
grep "prometheus-${PROM_VERSION}.linux-amd64.tar.gz" sha256sums.txt | sha256sum -c -

tar -xzf "prometheus-${PROM_VERSION}.linux-amd64.tar.gz"
cd "prometheus-${PROM_VERSION}.linux-amd64"

# Install system binaries
cp prometheus /usr/local/bin/
cp promtool /usr/local/bin/
chown root:root /usr/local/bin/prometheus /usr/local/bin/promtool
chmod 0755 /usr/local/bin/prometheus /usr/local/bin/promtool

# Clean temp setup files
cd .. && rm -rf "prometheus-${PROM_VERSION}*"
```

### Step 3: Install Node Exporter Target Service
Deploy `node_exporter` on the host to monitor infrastructure telemetry:

```bash
NODE_EXP_VERSION="1.7.0"
curl -sSLO "https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXP_VERSION}/node_exporter-${NODE_EXP_VERSION}.linux-amd64.tar.gz"
tar -xzf "node_exporter-${NODE_EXP_VERSION}.linux-amd64.tar.gz"
cp "node_exporter-${NODE_EXP_VERSION}.linux-amd64/node_exporter" /usr/local/bin/
chown root:root /usr/local/bin/node_exporter
chmod 0755 /usr/local/bin/node_exporter
rm -rf "node_exporter-${NODE_EXP_VERSION}*"

# Setup node_exporter systemd service
cat <<'EOF' > /etc/systemd/system/node_exporter.service
[Unit]
Description=Prometheus Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=nobody
Group=nogroup
Type=simple
ExecStart=/usr/local/bin/node_exporter \
  --collector.systemd \
  --collector.processes \
  --no-collector.infini-band
Restart=always
RestartSec=5s

[Service]
ProtectSystem=strict
ProtectHome=true
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now node_exporter
```

---

## 7. CLI Commands & Flag Breakdown

Running Prometheus in production requires explicit flag parameters to control resource consumption, lifecycle hooks, and storage behavior.

### Prometheus Server CLI Execution Syntax
```bash
/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=30d \
  --storage.tsdb.retention.size=100GB \
  --storage.tsdb.wal-compression \
  --storage.tsdb.min-block-duration=2h \
  --storage.tsdb.max-block-duration=2h \
  --web.listen-address=127.0.0.1:9090 \
  --web.config.file=/etc/prometheus/web-config.yml \
  --web.enable-lifecycle \
  --web.max-connections=512 \
  --query.max-concurrency=20 \
  --query.timeout=2m
```

### Detailed Flag Technical Breakdown

```
+-----------------------------------------------------------------------------------------------------------------------------------------+
|                                                   PROMETHEUS DAEMON CLI FLAGS                                                           |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| Flag                              | Type               | Technical Purpose & Production Impact                                          |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--config.file`                   | Path               | Specifies main configuration file location. Reloadable via HTTP POST           |
|                                   |                    | `/-/reload` or `SIGHUP`.                                                       |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--storage.tsdb.path`             | Path               | Location where the TSDB writes Head blocks, WAL, mmap, and compacted blocks.   |
|                                   |                    | **Must** be backed by fast SSD/NVMe persistent storage.                        |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--storage.tsdb.retention.time`   | Duration (e.g. 30d)| Determines when old blocks are purged based on time. Default is `15d`.         |
|                                   |                    | Eviction runs after background block compaction.                               |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--storage.tsdb.retention.size`   | Bytes (e.g. 100GB) | Limits the max size of TSDB storage on disk. Takes precedence over retention  |
|                                   |                    | time if size limit is exceeded. Excludes WAL & mmap sizes.                      |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--storage.tsdb.wal-compression`  | Boolean (Flag)     | Enables Snappy compression on Write-Ahead Log segments. Reduces WAL disk usage |
|                                   |                    | by up to 50% with minimal CPU overhead (~1-3%). Should always be enabled.     |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--storage.tsdb.min-block-duration`| Duration          | Minimum duration of an in-memory block before compaction (default: `2h`).      |
| `--storage.tsdb.max-block-duration`|                   | Do not alter unless configuring tiering architectures or remote storage limits.|
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--web.enable-lifecycle`          | Boolean (Flag)     | Exposes management endpoints (`/-/reload` and `/-/quit`). Permits hot reloads  |
|                                   |                    | without stopping the process. Secure using network rules or web authentication.|
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--web.config.file`               | Path               | Path to TLS 1.3 and HTTP Basic Authentication configuration file for the server.|
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--query.max-concurrency`         | Integer (e.g. 20)  | Limits concurrent query executions. Prevents expensive, uncontrolled user      |
|                                   |                    | PromQL queries from causing system Out-Of-Memory (OOM) failures.               |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
| `--query.timeout`                 | Duration (e.g. 2m) | Absolute abort threshold for long-running queries before killing context.       |
+-----------------------------------+--------------------+--------------------------------------------------------------------------------+
```

### `promtool` Management Commands

`promtool` is the operational management utility used to validate configurations, inspect TSDB blocks, and debug runtime operations.

```bash
# 1. Syntax validate configuration files (Checks rule references and discovery syntax)
promtool check config /etc/prometheus/prometheus.yml

# 2. Syntax validate standalone alert or recording rule files
promtool check rules /etc/prometheus/rules/infrastructure.yml

# 3. Perform instant PromQL query against running instance
promtool query instant http://localhost:9090 'up{job="node"}'

# 4. Perform range PromQL query over custom window
promtool query range --start=2023-10-01T00:00:00Z --end=2023-10-01T01:00:00Z --step=15s http://localhost:9090 'rate(node_cpu_seconds_total[5m])'

# 5. Deep TSDB Block Layout Analysis & Cardinality Diagnostic
# Identifies top high-cardinality label names, series counts, and memory footprint
promtool tsdb analyze /var/lib/prometheus/
```

#### Example Output of `promtool tsdb analyze`
```
Block ID: 01HGBX50R27PZ9W8TYZ3G0N8VW
Duration: 2h0m0s
Series: 450123
Label names: 112
Postings (label=value pairs): 18450
Decoded chunks: 890452

-----------------------------------------------+
TOP 10 HIGHEST CARDINALITY METRICS:
-----------------------------------------------+
http_requests_total                           : 85200
container_cpu_usage_seconds_total             : 42100
node_filesystem_avail_bytes                   : 12400

-----------------------------------------------+
TOP 10 HIGHEST CARDINALITY LABELS:
-----------------------------------------------+
instance                                      : 1250
pod                                           : 850
user_id                                       : 45000  <-- ALERT: High Cardinality Source
```

---

## 8. Production Configuration Examples

### Primary Configuration (`/etc/prometheus/prometheus.yml`)

```yaml
# Hardened Production Engine Configuration
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  scrape_timeout: 10s
  external_labels:
    environment: 'production'
    datacenter: 'us-east-1'
    cluster_id: 'prod-va-01'

# Alerting Engine Route Target Definition
alerting:
  alertmanagers:
    - scheme: https
      timeout: 5s
      tls_config:
        ca_file: /etc/prometheus/certs/internal_ca.crt
        insecure_skip_verify: false
      basic_auth:
        username: 'prometheus_exporter'
        password_file: '/etc/prometheus/certs/.alertmanager_passwd'
      static_configs:
        - targets:
            - 'alertmanager01.prod.internal:9093'
            - 'alertmanager02.prod.internal:9093'

# Rule Engine Imports
rule_files:
  - "/etc/prometheus/rules/*.yml"

# Scrape Target Specifications
scrape_configs:
  # Self Monitoring Job
  - job_name: 'prometheus'
    metrics_path: '/metrics'
    scheme: 'https'
    tls_config:
      ca_file: /etc/prometheus/certs/internal_ca.crt
      server_name: 'prometheus.prod.internal'
    basic_auth:
      username: 'metrics_reader'
      password_file: '/etc/prometheus/certs/.prometheus_passwd'
    static_configs:
      - targets: ['127.0.0.1:9090']

  # Static Exporters Scraped via File-Based Service Discovery (file_sd)
  - job_name: 'node_exporter'
    scrape_interval: 15s
    scrape_timeout: 12s
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/nodes_*.json'
          - '/etc/prometheus/targets/nodes_*.yml'
        refresh_interval: 2m

    # Target Security Settings
    scheme: 'https'
    tls_config:
      ca_file: /etc/prometheus/certs/internal_ca.crt
      insecure_skip_verify: false

    # Sample Processing & Guardrails
    sample_limit: 5000
    target_limit: 500

    # Label Restructuring via Relabel Configs
    relabel_configs:
      - source_labels: [__address__]
        regex: '(.*):(.*)'
        target_label: instance
        replacement: '${1}'
      - source_labels: [__address__]
        action: replace
        target_label: __param_target
      - action: labelmap
        regex: __meta_custom_label_(.+)

    # Drop Metrics at Scrape Time to Control Cardinality
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: '(node_scrape_collector_duration_seconds|node_scrape_collector_success)'
        action: drop
      - source_labels: [fstype]
        regex: '(tmpfs|autofs|squashfs)'
        action: drop
```

### Web Security Configuration (`/etc/prometheus/web-config.yml`)

```yaml
# TLS 1.3 & Basic Auth Web Transport Hardening
tls_server_config:
  cert_file: /etc/prometheus/certs/server.crt
  key_file: /etc/prometheus/certs/server.key
  min_version: TLS13
  cipher_suites:
    - TLS_AES_128_GCM_SHA256
    - TLS_AES_256_GCM_SHA384
    - TLS_CHACHA20_POLY1305_SHA256
  client_auth_type: "RequireAndVerifyClientCert"
  client_ca_file: /etc/prometheus/certs/internal_ca.crt

# Hashed Credentials (bcrypt hashed via `htpasswd -B`)
basic_auth_users:
  admin: "$2y$10$wN1Q6mZb6bU6A.p1O7tZg.Q8Ovhg09eA4g8Ovhg09eA4g8Ovhg09e"
  metrics_reader: "$2y$10$9Z0L2hR8wU7P1M0N2O3P4e5R6T7Y8U9I0O1P2Q3R4S5T6U7V8W9X0"
```

### Alerting Rules (`/etc/prometheus/rules/infrastructure.yml`)

```yaml
groups:
  - name: infrastructure_core_alerts
    rules:
      - alert: HostNodeDown
        expr: up{job="node_exporter"} == 0
        for: 3m
        labels:
          severity: critical
          tier: infrastructure
        annotations:
          summary: "Node Exporter unreachable target on {{ $labels.instance }}"
          description: "Target {{ $labels.instance }} has been unreachable for more than 3 minutes. Check SSH network access and systemd status."

      - alert: DiskPredictiveFillUp
        expr: >
          (
            node_filesystem_free_bytes{fstype!~"tmpfs|squashfs"} 
            / 
            node_filesystem_size_bytes{fstype!~"tmpfs|squashfs"}
          ) < 0.15 
          and 
          predict_linear(node_filesystem_free_bytes[4h], 86400) < 0
        for: 15m
        labels:
          severity: warning
          tier: storage
        annotations:
          summary: "Disk {{ $labels.mountpoint }} on {{ $labels.instance }} predicted to exhaust space within 24 Hours"
          description: "Mountpoint {{ $labels.mountpoint }} currently has {{ $value | humanizePercentage }} free storage. Linear projection indicates complete exhaustion within 24 hours."

      - alert: PrometheusHighMemoryConsumption
        expr: >
          (process_resident_memory_bytes{job="prometheus"} 
          / 
          node_memory_MemTotal_bytes) > 0.85
        for: 5m
        labels:
          severity: critical
          tier: observability
        annotations:
          summary: "Prometheus instance memory utilization exceeded 85%"
          description: "Prometheus resident memory (RSS) is using {{ $value | humanizePercentage }} of total node physical RAM. Risk of triggering OOM Killer."
```

### Systemd Service Configuration (`/etc/systemd/system/prometheus.service`)

```ini
[Unit]
Description=Prometheus Enterprise Monitoring Engine
Documentation=https://prometheus.io/docs/introduction/overview/
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=prometheus
Group=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=30d \
  --storage.tsdb.retention.size=150GB \
  --storage.tsdb.wal-compression \
  --web.listen-address=0.0.0.0:9090 \
  --web.config.file=/etc/prometheus/web-config.yml \
  --web.enable-lifecycle \
  --query.max-concurrency=20 \
  --query.timeout=2m

ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=10s

# Process Limits Hardening
LimitNOFILE=65536
LimitNPROC=4096
LimitMEMLOCK=infinity
TasksMax=8192

# Isolation Parameters
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/prometheus
PrivateTmp=true
PrivateDevices=true
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
NoNewPrivileges=true
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

Enable and start the service:
```bash
systemctl daemon-reload
systemctl enable --now prometheus
systemctl status prometheus
```

---

## 9. Security Considerations & Hardening Best Practices

### Network Perimeter Isolation Matrix

```
                      +------------------------------------------+
                      |         UNTRUSTED NETWORK ZONE           |
                      +------------------------------------------+
                                           |
                                           |  HTTPS (Port 9090)
                                           |  Basic Auth + TLS 1.3
                                           v
                      +------------------------------------------+
                      |       PROMETHEUS ENGINE (HOST)           |
                      |  - Binding: Dedicated Internal Interface |
                      |  - Mutual TLS (mTLS) Client Verification |
                      +------------------------------------------+
                                           |
                    +----------------------+----------------------+
                    | Scrape Path (HTTPS / mTLS)                  | Management Path
                    v                                             v
+----------------------------------------+     +----------------------------------------+
| TARGET EXPORTERS                       |     | ALERTMANAGER CLUSTER                   |
| (e.g. node_exporter:9100)              |     | (Port 9093 - API POST Auth)            |
| - mTLS Validation via Custom Certs     |     | - Basic Auth + System Bearer Tokens    |
+----------------------------------------+     +----------------------------------------+
```

### Hardening Checklist
1. **Network Binding Controls:**
   Avoid binding the Prometheus engine interface to `0.0.0.0` unless `--web.config.file` with TLS authentication is enforced. Prefer binding to private VPC interface addresses or local loopback interfaces (`127.0.0.1:9090`) paired with reverse proxies like NGINX or Envoy.
2. **Mutual TLS (mTLS) Target Verification:**
   Enforce bilateral certificate authentication between Prometheus and scrape targets. Scrape configs should define explicitly valid `tls_config` attributes with internal CA certificate pinning (`ca_file`).
3. **Endpoint Protection & Disabled Admin API:**
   Keep `--web.enable-admin-api` disabled unless explicitly required for database operations. If enabled, restrict access to the `/api/v1/admin/` route via reverse proxy rules.
4. **Least Privilege Systemd Sandboxing:**
   Run Prometheus as an unprivileged service account (`prometheus`). Set `ProtectSystem=strict` and configure `ReadWritePaths` so the daemon can write only to its designated storage directory (`/var/lib/prometheus`).

---

## 10. Observability & Monitoring Considerations

Prometheus exposes operational telemetry about its own performance on the `/-/metrics` or `/metrics` endpoint. 

### Essential Metrics to Watch

```
+-------------------------------------------------------------------------------------------------------------------------------+
|                                              PROMETHEUS SELF-MONITORING MATRIX                                                |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| Metric Name                                        | Type         | Operational Context & Threshold Warning                   |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `prometheus_tsdb_head_samples_appended_total`      | Counter      | Derivative `rate()` indicates global sample ingestion     |
|                                                    |              | speed (samples/sec).                                      |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `prometheus_tsdb_head_series`                      | Gauge        | Current count of active series in RAM. Rapid spikes       |
|                                                    |              | signal high cardinality problems.                         |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `prometheus_target_scrapes_sample_limit_rejected_total` | Counter| Count of metrics rejected because of `sample_limit`       |
|                                                    |              | thresholds. Non-zero rate indicates dropping targets.    |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `prometheus_target_scrape_pool_targets`            | Gauge        | Active targets count split by pool and health status.     |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `prometheus_tsdb_wal_corruptions_total`            | Counter      | Indicates corruptions detected during WAL replay. Must     |
|                                                    |              | always equal 0.                                           |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `prometheus_engine_query_duration_seconds_bucket`  | Histogram    | Tracks query execution latencies. Look for long tail      |
|                                                    |              | p99 latency degradations.                                 |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
| `process_resident_memory_bytes`                    | Gauge        | Actual physical system memory (RSS) assigned to process.  |
+----------------------------------------------------+--------------+-----------------------------------------------------------+
```

### Self-Monitoring PromQL Diagnostic Queries

```promql
# 1. Total Scrape Ingestion Rate across the engine
sum(rate(prometheus_tsdb_head_samples_appended_total[5m]))

# 2. Percentage of failed target scrapes per scrape job
(sum(up == 0) by (job) / count(up) by (job)) * 100

# 3. Memory per Active Series Tracking (Efficiency Check)
# Values higher than 4KB per series indicate potential memory leaks or bloated label sets
process_resident_memory_bytes{job="prometheus"} / prometheus_tsdb_head_series{job="prometheus"}
```

---

## 11. Common Troubleshooting Scenarios with RCA Steps

### Scenario A: Out-Of-Memory (OOM) Kills Caused by Cardinality Explosion

#### Root Cause Analysis (RCA) Sequence:
1. **Symptom:** Kernel `dmesg` reports `Out of memory: Kill process (prometheus)`. Systemd attempts endless restart loops.
2. **Identification:**
   - Inspect historical metrics for active series trends: `prometheus_tsdb_head_series`.
   - Run `promtool` on the persistent disk storage to find the problematic metrics:
     ```bash
     promtool tsdb analyze /var/lib/prometheus/
     ```
   - Look for labels with high numbers of distinct values (e.g., raw UUIDs, user IP addresses, timestamps injected as label values).
3. **Mitigation:**
   - Update `prometheus.yml` with a `metric_relabel_configs` block to drop high-cardinality metrics or remove high-cardinality labels:
     ```yaml
     metric_relabel_configs:
       - source_labels: [user_id]
         action: labeldrop
       - source_labels: [__name__]
         regex: 'http_request_duration_seconds_bucket'
         action: drop
     ```
   - Enforce safety boundaries on target scrape limits: `sample_limit: 15000`.

---

### Scenario B: WAL Corruption During Host Failure

#### Root Cause Analysis (RCA) Sequence:
1. **Symptom:** Prometheus fails to start, displaying the error: `msg="Error opening TSDB" err="replay WAL: segment X: corrupt header"`.
2. **Identification:**
   - Review startup logs: `journalctl -u prometheus.service -n 100 --no-pager`.
   - Identify the specific corrupted segment path (e.g., `/var/lib/prometheus/wal/00001234`).
3. **Mitigation:**
   - Attempt a standard repair by starting Prometheus with the repair flag:
     ```bash
     prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus
     ```
   - If auto-repair fails, remove or isolate the corrupted WAL segment:
     ```bash
     systemctl stop prometheus
     mkdir /var/lib/prometheus/wal/corrupted_bak
     mv /var/lib/prometheus/wal/00001234 /var/lib/prometheus/wal/corrupted_bak/
     systemctl start prometheus
     ```
   *Note: Enabling WAL compression (`--storage.tsdb.wal-compression`) reduces corruption risks by decreasing overall WAL byte volume.*

---

### Scenario C: Scrape Timeout & Target Dropping (`context deadline exceeded`)

#### Root Cause Analysis (RCA) Sequence:
1. **Symptom:** Upstream target metrics show `up == 0`. Target page displays `context deadline exceeded` under error state.
2. **Identification:**
   - Compare configured `scrape_timeout` against actual network response latencies:
     ```bash
     curl -w "@curl-format.txt" -o /dev/null -s https://target-node:9100/metrics
     ```
   - Inspect target payload body sizes. Massive metric payloads (e.g., 50MB+) take longer to transfer and parse.
3. **Mitigation:**
   - Increase the scrape timeout if appropriate (must be less than or equal to `scrape_interval`):
     ```yaml
     scrape_interval: 30s
     scrape_timeout: 25s
     ```
   - Optimise the collector by disabling unnecessary collectors (such as `systemd` or `processes` in `node_exporter` if not required).

---

## 12. Common Production Mistakes and How to Avoid Them

### Mistake 1: Injecting Unbounded Unique Labels
* **Anti-Pattern:** Adding transient dynamic data (e.g., `user_id`, `email`, `transaction_id`, raw `IP`) into metric labels.
  ```promql
  # BAD: Infinite label combinations cause massive memory usage
  http_requests_total{user_id="849204", path="/checkout"} 1
  ```
* **Remediation:** Track unique IDs in logs or distributed traces (e.g., OpenTelemetry). Metrics are designed to aggregate trends, not trace individual operations.

### Mistake 2: Applying `rate()` or `increase()` to Gauges
* **Anti-Pattern:** Executing rate operations over gauges like memory or temperature.
  ```promql
  # BAD: Counter reset logic distorts gauge calculations
  rate(node_memory_MemFree_bytes[5m])
  ```
* **Remediation:** Use `deriv()` to calculate the per-second rate of change for gauges, or `delta()` to calculate absolute change over time:
  ```promql
  # CORRECT: Calculate per-second trend on gauge
  deriv(node_memory_MemFree_bytes[5m])
  ```

### Mistake 3: Using Summaries for Quantiles Across Multiple Application Nodes
* **Anti-Pattern:** Attempting to sum or average client-computed summary quantiles.
  ```promql
  # BAD: Mathematically invalid operation
  avg(http_request_duration_seconds{quantile="0.95"})
  ```
* **Remediation:** Use Histograms instead. Combine raw buckets first, then evaluate quantiles using `histogram_quantile()`:
  ```promql
  # CORRECT: Aggregates histogram buckets then computes the 95th percentile
  histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
  ```

---

## 13. Enterprise-Level Recommendations & Sizing Formulas

### TSDB Memory Allocation Math
Use the following formula to estimate the baseline physical memory (RAM) required for a standalone Prometheus instance:

$$\text{RAM}_{\text{bytes}} = \left( N_{\text{series}} \times 4096 \text{ bytes} \right) + \left( S_{\text{rate}} \times T_{\text{scrape\_timeout}} \times 1024 \text{ bytes} \right) + \text{QueryOverhead}$$

Where:
* $N_{\text{series}}$ = Total Active In-Memory Series count.
* $4096 \text{ bytes}$ = Baseline RAM allocation per active time series in the Head Block index.
* $S_{\text{rate}}$ = Global sample ingestion rate (samples/sec).
* $\text{QueryOverhead}$ = Buffer allocated for active PromQL queries (recommended safety buffer: 20–30% of physical RAM).

#### Sizing Example
* Active Series: $1,500,000$
* Ingestion Rate: $100,000 \text{ samples/sec}$
* Scrape Timeout: $10\text{s}$

$$\text{RAM}_{\text{Head}} = 1,500,000 \times 4096 = 6,144,000,000 \text{ bytes} \approx 6.14 \text{ GB}$$

Adding overhead buffers brings the recommended server provision to **$16\text{ GB}$ physical RAM**.

### Disk IOPS Sizing Rules
* **Storage Selection:** Always use Enterprise SSD or NVMe storage. Avoid high-latency network block storage (e.g., standard EBS volumes) unless dedicated IOPS are provisioned.
* **IOPS Baseline:** Allocate a baseline of at least **2,000 Read/Write IOPS** to support synchronous WAL writes during heavy ingestion while accommodating 2-hour TSDB block compaction operations.

---

## 14. Advanced Concepts

### Head Block Memory-Mapping (`mmap`) Subsystem
When Prometheus fills an in-memory chunk within the Head block (typically 120 samples or 2 hours of data), it cuts the chunk and converts it into an **`mmap` chunk file** stored on disk under `chunks_head`.

```
+-------------------------------------------------------------------------------+
|                            HEAD BLOCK ARCHITECTURE                            |
|                                                                               |
|   +------------------------------------+  Chunk Full  +-------------------+   |
|   |          IN-MEMORY CHUNKS          | -----------> |   `chunks_head`   |   |
|   |  - Read/Write                      |  (120 Smp/   |   - Disk Storage  |   |
|   |  - Active ingestion                |   2 Hours)   |   - Read-Only     |   |
|   +------------------------------------+              |   - Memory Mapped |   |
|                                                       +-------------------+   |
|                                                                 |             |
|                                                                 | Compaction  |
|                                                                 v             |
|                                                       +-------------------+   |
|                                                       | 2-HOUR TSDB BLOCK |   |
|                                                       | - Permanent Storage|  |
|                                                       +-------------------+   |
+-------------------------------------------------------------------------------+
```

Memory mapping allows Prometheus to reference data on disk as if it were in active memory without loading the entire chunk into physical RAM. The OS page cache automatically manages paging data in and out of memory based on query demand.

### Out-of-Order (OOO) Sample Ingestion
By default, Prometheus drops samples with timestamps older than the newest sample ingested for a given time series. Modern Prometheus versions support an optional **Out-of-Order (OOO) Ingestion Window** to handle delayed telemetry from IoT edge components or asynchronous pipelines.

#### Configuration Snippet
```yaml
storage:
  tsdb:
    # Permits ingestion of samples up to 1 hour back from the current head block time
    out_of_order_time_window: 1h
```

#### Operational Mechanics
When OOO ingestion is enabled:
1. Historical samples falling within the designated window are directed to isolated, non-sequential OOO Head Chunks.
2. Out-of-order chunks are tracked separately in memory and merged back into standard chronological sequence during the compaction cycle.

---

## 15. Integrations with DevOps Tooling

### 1. Terraform (Infrastructure Provisioning)
This example provisions an isolated monitoring security group and deploys a Prometheus instance on AWS EC2.

```hcl
# Terraform HCL Security Hardening Module
resource "aws_security_group" "prometheus_sg" {
  name        = "prometheus-prod-sg"
  description = "Restrict access to Prometheus operational node"
  vpc_id      = var.vpc_id

  # Inbound Prometheus Web Engine access
  ingress {
    from_port   = 9090
    to_port     = 9090
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"] # Restricted internal corporate CIDR
  }

  # Outbound scrape connectivity
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Role = "Observability"
    Tier = "Monitoring Engine"
  }
}
```

### 2. Ansible (Automated Deployment)
This playbook automates deploying `node_exporter` across remote enterprise hosts.

```yaml
---
- name: Deploy Node Exporter Telemetry Agent
  hosts: target_nodes
  become: true
  vars:
    node_exporter_version: "1.7.0"

  tasks:
    - name: Ensure isolation service group exists
      ansible.builtin.group:
        name: node_exporter
        state: present
        system: true

    - name: Ensure isolated service system account exists
      ansible.builtin.user:
        name: node_exporter
        group: node_exporter
        shell: /sbin/nologin
        system: true
        create_home: false

    - name: Download & Extract Binary Package
      ansible.builtin.unarchive:
        src: "https://github.com/prometheus/node_exporter/releases/download/v{{ node_exporter_version }}/node_exporter-{{ node_exporter_version }}.linux-amd64.tar.gz"
        dest: /tmp/
        remote_src: true

    - name: Copy binary to path
      ansible.builtin.copy:
        src: "/tmp/node_exporter-{{ node_exporter_version }}.linux-amd64/node_exporter"
        dest: /usr/local/bin/node_exporter
        owner: root
        group: root
        mode: '0755'
        remote_src: true
      notify: Restart Node Exporter

  handlers:
    - name: Restart Node Exporter
      ansible.builtin.systemd:
        name: node_exporter
        state: restarted
        enabled: true
        daemon_reload: true
```

---

## 16. Technical Architectural Comparison Matrix

| Dimensional Feature | Prometheus (Native Standalone) | VictoriaMetrics (Single Instance) | Thanos / Cortex Framework | Datadog Agent (SaaS Push Model) | InfluxDB (v2.x Engine) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ingestion Model** | **Pull** (Scrape-based) | **Pull & Push** support natively | **Pull** (Local Prom) + **Push** | **Push** (Client agent pushes out) | **Push** (Line Protocol) |
| **Storage Engine Architecture** | Custom TSDB (WAL, Head, 2h Blocks) | Custom MergeTree Engine | Object Storage (S3/GCS) + local TSDB | Proprietary SaaS Backend | TSM Engine (Time Structured Merge Tree) |
| **Query Engine Standard** | PromQL | MetricsQL (PromQL Compatible) | PromQL Engine | Datadog Query Syntax | Flux / InfluxQL |
| **Memory Consumption Overhead** | Medium-High (~1.5 bytes/sample) | Extremely Low (~0.6 bytes/sample)| High (requires central caching) | Low (Client Side Agent offloads) | High (under heavy tag cardinality) |
| **Query Latency Baseline** | Sub-second (Local SSD execution) | Sub-second (Optimised execution)| Medium (Network/S3 latency bounded) | Low-Medium (API bound) | Sub-second (Local indices) |
| **Long-Term Data Archiving** | Not native (requires remote storage) | Native append-only disk blocks | Native (Automated long-term S3 offloading) | Unlimited (dependent on pricing tiers) | Native retention policies |
| **Operational Complexity** | Very Low (Single Go Binary) | Very Low (Single Go Binary) | High (Multiple distributed microservices) | Low (SaaS managed engine) | Medium (Clustering components) |

---

## 17. Visual Technical Cheat Sheet

```
+-------------------------------------------------------------------------------------------------------+
|                                  PROMETHEUS ENGINE OPERATIONAL CHEAT SHEET                            |
+-------------------------------------------------------------------------------------------------------+

1. CORE PROMQL MATHEMATICAL PATTERNS
---------------------------------------------------------------------------------------------------------
- Per-second rate of increase over a 5m window (Counters ONLY):
  rate(http_requests_total[5m])

- Instantaneous rate based on the last two samples (Fast-reacting, sensitive to noise):
  irate(http_requests_total[5m])

- Total increase over a specific time window:
  increase(http_requests_total[1h])

- Rolling average of a Gauge over a 15m time window:
  avg_over_time(node_memory_MemFree_bytes[15m])

- 99th Percentile latency calculation using Histogram buckets:
  histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

---------------------------------------------------------------------------------------------------------
2. CRITICAL ENGINE CLI COMMANDS
---------------------------------------------------------------------------------------------------------
- Hot-reload configuration without downtime:
  curl -X POST http://localhost:9090/-/reload

- Check daemon status & trigger graceful shutdown:
  kill -HUP <prometheus_pid>

- Validate syntax of main configuration file:
  promtool check config /etc/prometheus/prometheus.yml

- Analyze TSDB cardinality and identify top series:
  promtool tsdb analyze /var/lib/prometheus/

---------------------------------------------------------------------------------------------------------
3. TSDB BLOCK DIRECTORY STRUCTURE
---------------------------------------------------------------------------------------------------------
/var/lib/prometheus/
├── 01HGBX50R27PZ9W8TYZ3G0N8VW/     <-- 2-Hour Compressed Storage Block
│   ├── chunks/                     <-- Compressed sample data files
│   │   └── 000001
│   ├── index                       <-- Inverted index file (posting lists)
│   ├── meta.json                   <-- Block metadata (timestamps, min/max values)
│   └── tombstones                  <-- Soft-deleted series markers
├── chunks_head/                    <-- In-memory Head block mapped to disk (mmap)
├── wal/                            <-- Write-Ahead Log directory (uncompressed append log)
│   ├── 00000001                    <-- 128MB WAL segment files
│   └── 00000002
└── lock                            <-- Lock file preventing parallel binary runs
```

---

## 18. Comprehensive Final Learning Summary

Mastering the foundational tier of Prometheus requires treating it not as a passive metric collector, but as an **in-memory database engine** with strict computational requirements.

### Key Operational Invariants
1. **Pull Model Determinism:** Prometheus controls scrape timing, minimizing systemic push storms across target pools. Protect your Prometheus deployment by matching metric scrape intervals to actual alerting and query requirements.
2. **Cardinality Management:** Unbounded label cardinalities are the primary cause of system failures in production environments. Enforce safety checks using `metric_relabel_configs`, set target `sample_limit` caps, and validate metric structures before ingestion.
3. **Data Pipeline Flow:** Telemetry moves through a defined data path: Target $\rightarrow$ Retrieval Loop $\rightarrow$ Relabel Processing $\rightarrow$ Uncompressed WAL Append $\rightarrow$ Gorilla Head Chunk Encoding $\rightarrow$ Memory-Mapped Disk Offload $\rightarrow$ 2-Hour Compacted TSDB Disk Blocks.
4. **Compression Efficiency:** Prometheus compresses 64-bit timestamps (using delta-of-delta encoding) and 64-bit float values (using XOR bitwise encoding) down to roughly **1.3 to 1.5 bytes per sample**, balancing disk efficiency with low CPU utilization during ingestion.

---

### What's Next in Part 2 & Part 3
* **Part 2 (Advanced Scaling & Topologies):** Prometheus High Availability (HA) pairs, Thanos architecture, Cortex, VictoriaMetrics remote storage integration, Prometheus Remote-Write v1/v2 protocol details, and alert deduplication engines.
* **Part 3 (PromQL Deep Dive, Operator & Cloud Native):** Advanced PromQL engine mechanics, subqueries, complex alert vector matching, Kubernetes Prometheus-Operator (`ServiceMonitor`/`PodMonitor`), and custom metric exporter development in Go.

### Q1. Explain the internal architecture of a Prometheus Server and how its core components interact during a scrape and query lifecycle.

**Detailed Answer**:
A Prometheus server operates as a self-contained, single-binary monitoring engine structured around four primary architectural components: the **Retrieval Engine (Scrape Engine)**, the **Time Series Database (TSDB)**, the **HTTP API Server**, and the **Alertmanager Notification Engine Interface**.

```
                       +-------------------------------------------------------+
                       |                   Prometheus Server                   |
                       |                                                       |
+-------------------+  |  +------------------+     +------------------------+  |
| Target (Exporter) |--|->| Retrieval Engine |---> |   TSDB (Storage)       |  |
| /metrics (HTTP)   |  |  +------------------+     |  (Head -> WAL -> Block) |  |
+-------------------+  |            |              +------------------------+  |
                       |            v                          ^               |
                       |  +------------------+                 |               |
                       |  | Rule Evaluation  |-----------------+               |
                       |  +------------------+                                 |
                       |            |                                          |
                       |            v                                          |
+-------------------+  |  +------------------+     +------------------------+  |
| Alertmanager      |<-|--| Notification Eng |     | HTTP API Server        |<-|-- User/Grafana
+-------------------+  |  +------------------+     +------------------------+  |
                       +-------------------------------------------------------+
```

1. **Retrieval Engine**: Driven by configurable scrape loops defined in `prometheus.yml`. At each scrape interval (e.g., `scrape_interval: 15s`), the engine resolves target endpoints via Service Discovery (SD), runs them through `relabel_configs`, and executes HTTP GET requests against target `/metrics` endpoints. The response stream (formatted in Prometheus text or OpenMetrics standard) is parsed using a zero-allocation streaming parser into raw sample primitives: `(Metric Name + Labelset, Timestamp, Float64 Value)`.

2. **Storage Engine (TSDB)**: The parsed samples are submitted to the TSDB ingestion pipeline. Ingested data hits two sub-systems concurrently:
   * **In-Memory Head Block**: Samples are appended to active in-memory chunks. Samples use Gorilla Float64 XOR compression for values and delta-of-delta compression for timestamps.
   * **Write-Ahead Log (WAL)**: To guarantee durability against crashes, raw samples are written to uncompressed WAL segments on disk before the scrape transaction completes.

3. **Rule Evaluation Engine**: Operates independently on a configurable evaluation interval (`evaluation_interval: 15s`). It queries the local TSDB using PromQL to process **Recording Rules** (persisting aggregated time series back to TSDB) and **Alerting Rules**.

4. **Notification Engine**: When an Alerting Rule evaluates to `true` across the specified duration (`for: 5m`), the server transforms the rule state to `Firing` and dispatches alert payloads asynchronously to the designated Alertmanager endpoints over HTTP JSON POST requests.

5. **HTTP API Server**: Provides endpoints (`/api/v1/query`, `/api/v1/query_range`, `/api/v1/label/...`) executing PromQL queries against the TSDB. It coordinates lock-free reads between the active in-memory Head block and compacted historical disk blocks.

**Production Scenario / Practical Example**:
In a 500-node Kubernetes cluster running high-throughput microservices, the Retrieval Engine processes 50,000 scrapes every 15 seconds. If a node suddenly panics, samples residing in the TSDB **Head Block** that were not yet flushed to immutable 2-hour disk blocks are recovered automatically upon server restart by replaying the append-only `.wal` files located at `/prometheus/data/wal/00000xxx`.

---

### Q2. Why does Prometheus use a Pull-based architecture over Push, and what are the architectural exceptions managed via Pushgateway?

**Detailed Answer**:
Prometheus was explicitly designed around a **Pull-based** metric collection model. The engineering trade-offs favoring pull over push in enterprise infrastructure are centered on control, reliability, and service health observability:

* **Centralized Rate Control & Backpressure**: The Prometheus server controls the scrape rate, concurrency, and ingestion volumes. If downstream infrastructure is overloaded, Prometheus scales down scrape frequencies or limits sample counts per scrape (`sample_limit`), preventing push-side target stampedes from crashing the telemetry pipeline.
* **Implicit Liveness Detection**: In a pull model, if a target fails to respond to an HTTP request, the target's missing endpoint immediately generates an `up == 0` metric. In push models, a dead instance simply stops sending metrics, requiring complex side-channel heartbeats or TTL timers to distinguish between a dead service and an idle one.
* **Simplified Service Architecture**: Exporters are dumb HTTP servers presenting state. Targets do not need to manage upstream endpoints, service discovery for telemetry backends, backoff retry queues, or metric buffers in memory.
* **Decoupled Verification**: SREs can inspect raw telemetry instantly by curling target endpoints (`curl http://pod-ip:9100/metrics`) without changing backend routing configurations or needing local test targets.

```
+-------------------+        Push Metrics         +-------------------+        Scrape (Pull)        +-------------------+
| Short-lived Batch | --------------------------> | Prometheus        | <-------------------------- | Prometheus Server |
| Job (Ephemeral)   |                             | Pushgateway       |                             |                   |
+-------------------+                             +-------------------+                             +-------------------+
```

**The Exception: Prometheus Pushgateway**
Prometheus handles short-lived, batch, or ephemeral jobs (e.g., cron jobs, data pipelines that execute for 3 seconds) using the **Pushgateway**. Because these jobs exit before a pull scrape loop occurs, they push their metrics to the Pushgateway via HTTP POST. Prometheus then scrapes the Pushgateway like a standard target.

*Architectural Caveat of Pushgateway*: The Pushgateway acts as a metric cache, **never naturally expiring metrics**. If a job pushes `job_process_failed 1` and exits, that metric persists inside Pushgateway indefinitely until explicitly deleted via HTTP API, potentially firing stale alerts across days. It also turns Prometheus into a push receiver, losing target liveness monitoring (`up` metric tracks the Pushgateway, not the original batch job).

**Production Scenario / Practical Example**:
A Python ETL job runs every 30 minutes for 10 seconds. You push execution metrics to Pushgateway and clean them up post-execution using a curl wrapper:

```bash
#!/bin/bash
# Execute batch process
python3 /opt/scripts/etl_processor.py
EXIT_CODE=$?

# Post metrics to Pushgateway
cat <<EOF | curl --data-binary @- http://pushgateway.monitoring.svc.cluster.local:9191/metrics/job/etl_batch/instance/node-04
# HELP etl_last_execution_status Exit status of the ETL script (0=success).
# TYPE etl_last_execution_status gauge
etl_last_execution_status ${EXIT_CODE}
# HELP etl_last_execution_timestamp_seconds Timestamp of last execution end.
# TYPE etl_last_execution_timestamp_seconds gauge
etl_last_execution_timestamp_seconds $(date +%s)
EOF
```

---

### Q3. Describe the underlying TSDB Data Model, metric format, chunk encoding algorithms, and sample storage mechanics.

**Detailed Answer**:
Prometheus stores all metrics as immutable time series data. A single time series is uniquely identified by its **Metric Name** and an ordered set of key-value pairs called **Labels**.

Mathematically, a time series is defined as a stream of timestamped values:
$$\text{Time Series} = \{ (\text{timestamp}_0, \text{value}_0), (\text{timestamp}_1, \text{value}_1), \dots, (\text{timestamp}_n, \text{value}_n) \}$$
Where:
* **Timestamp**: Unix epoch format in milliseconds (`int64`).
* **Value**: 64-bit IEEE 754 floating-point number (`float64`).

```
Metric Identifier String:
http_requests_total{env="production", method="POST"} 

Internal Hash Mapping:
Series ID (64-bit uint) --> Metadata Map + Data Chunks (Compressed Samples)
```

**Memory & Disk Layout Mechanics**:
To store millions of series without consuming exabytes of memory, TSDB organizes data into discrete **Blocks** covering a default window of 2 hours.

```
/var/lib/prometheus/data/
├── 01J8A5K9Z1N2X3Y4Z5W6V7U8T9 (2-hour block)
│   ├── meta.json             # Block ID, min/max time, series counts
│   ├── index                 # Inverted index mapping labels to Series IDs
│   ├── chunks                # Compressed chunk files (Gorilla-encoded samples)
│   └── tombstones            # Soft-delete markers for API deletion requests
└── wal                       # Write-Ahead Log segments for active Head block
    ├── 00000001
    └── 00000002
```

**Chunk Encoding Algorithms**:
Prometheus leverages specialized compression algorithms within data chunks (typically targeting ~120 samples per 1KB chunk):
1. **Timestamp Compression (Delta-of-Delta)**: Instead of storing full 64-bit timestamps (e.g., 1700000000000, 1700000015000), Prometheus calculates the difference between successive intervals. If scrapes occur regularly at 15-second intervals, the delta-of-delta value is `0`, which compress down to a single bit (`0`).
2. **Value Compression (XOR Floating-Point)**: Based on the **Gorilla paper** (Facebook), sequential floating-point values in monitoring metrics change minimally. Prometheus takes the XOR output of the current float value against the previous float value. If values are identical, it stores a single bit (`0`). If values differ, it stores only the leading and trailing zero bit metadata along with the modified bit values, achieving an average compression ratio of **1.37 bytes per sample**.

**Production Scenario / Practical Example**:
An SRE calculates the disk storage requirements for an enterprise deployment:
* **Metrics Ingestion Rate**: 100,000 samples/sec
* **Retention Period**: 30 days ($2,592,000\text{ seconds}$)
* **Bytes per Sample (Gorilla average)**: ~1.5 bytes

$$\text{Total Samples} = 100,000 \text{ samples/sec} \times 2,592,000 \text{ sec} = 259.2 \times 10^9 \text{ samples}$$
$$\text{Storage Required} = 259.2 \times 10^9 \times 1.5 \text{ bytes} \approx 388.8 \text{ GB}$$
Including index overhead (~20%), the SRE provisions a **470 GB** persistent SSD volume formatted with XFS.

---

### Q4. Walk through the TSDB lifecycle: Head Block, WAL, Chunk Compaction, and Tombstone management.

**Detailed Answer**:
The lifecycle of a sample passing through the Prometheus TSDB is divided into four defined stages: Ingestion (Head), Persistence (WAL), Compaction (Block Creation), and Deletion/Retention (Tombstones).

```
                      +-------------------------------------------------+
                      |                    Head Block                   |
                      |  +-------------------+   +-------------------+  |
Incoming Samples ---> |  | Active Chunks     |   | In-Memory Index   |  |
        |             |  | (Gorilla encoded) |   | (Label -> IDs)    |  |
        |             |  +-------------------+   +-------------------+  |
        |             +-------------------------------------------------+
        |                                      |
        | Simultaneous Write                   | Flush every 2 Hours
        v                                      v
+-------------------+                 +---------------------------------+
| Write-Ahead Log   |                 | Block (Immutable on Disk)       |
| (WAL on Disk)     |                 |  ├── chunks/ (Compressed)       |
+-------------------+                 |  ├── index                      |
                                      |  └── meta.json                  |
                                      +---------------------------------+
                                                       |
                                                       v
                                      +---------------------------------+
                                      | Multi-Block Compaction Engine   |
                                      | (2h + 2h -> 4h -> 8h up to 10%) |
                                      +---------------------------------+
```

1. **Head Block Ingestion**:
   * Incoming samples are written to memory-mapped **Head Blocks**.
   * Head blocks retain the current active 2-hour window of time series data.
   * Concurrently, raw append records are appended to disk in the **WAL** directory (`/data/wal/000000XX`). WAL files are 128MB segments. They serve purely as crash-recovery insurance.

2. **Head Truncation & Block Cutting**:
   * Every 2 hours (or when the Head reaches 3 hours boundary limits), the TSDB cuts a new block.
   * Data covering the oldest 2-hour span in the Head block is frozen, written to a long-term directory block named after a Universally Unique Lexicographically Sortable Identifier (ULID, e.g., `01HGF...`), and deleted from memory.
   * Old WAL segments corresponding to the persisted range are deleted.

3. **Compaction Engine**:
   * Over time, having thousands of small 2-hour blocks degrades PromQL query performance due to multi-file read IOPS overhead.
   * The Compaction Engine continuously merges adjacent 2-hour blocks into larger blocks (e.g., 2h $\rightarrow$ 6h $\rightarrow$ 18h), capped by configuration or 10% of total retention time (whichever is lower).
   * Compaction merges label indexes, removes duplicate samples, and rewrites data chunks sequentially to optimize disk layout for sequential reads.

4. **Tombstones & Retention Enforcement**:
   * When time series are deleted via the Admin API (`POST /api/v1/admin/tsdb/delete_series`), samples are **not** immediately erased from disk chunks (doing so would require expensive block rewrites).
   * Instead, a **Tombstone** entry is written to `tombstones` files inside the block directory specifying the metric pattern and time interval range to filter during reads.
   * During the next Compaction cycle, blocks containing tombstone entries are fully rewritten, and tombstoned data is physically discarded. Old blocks past the `--storage.tsdb.retention.time` limit are completely unlinked from the file system.

**Production Scenario / Practical Example**:
During an incident, an engineer accidentally executes a load test that introduces 10,000,000 high-cardinality unique metric series (e.g., passing unique UUIDs in metrics labels). Memory usage skyrockets to 95%.
The SRE purges the bad metrics via API and forces compaction to reclaim memory and disk space:

```bash
# 1. Delete high-cardinality time series matching emergency tag
curl -X POST \
  -g 'http://localhost:9090/api/v1/admin/tsdb/delete_series?match[]=http_requests_total{uuid=~".+"}'

# 2. Trigger clean tombstone compaction via administrative API
curl -X POST http://localhost:9090/api/v1/admin/tsdb/clean_tombstones
```

---

### Q5. Differentiate between Counter, Gauge, Histogram, and Summary metric types at both conceptual and low-level exposition layer formats.

**Detailed Answer**:
Prometheus supports four fundamental metric types. At the storage layer, Prometheus processes every metric as a simple `(timestamp, float64)` pair; the differentiation exists in the **client library mechanics**, exposition syntax, and **PromQL mathematical function compatibility**.

| Metric Type | Behavioral Property | Values Supported | Primary PromQL Functions | Low-level Exposition Example |
| :--- | :--- | :--- | :--- | :--- |
| **Counter** | Cumulative metric that only increases or resets to zero on restart. | Monotonically increasing `float64` $\ge 0$. | `rate()`, `irate()`, `increase()` | `http_requests_total 4521.0` |
| **Gauge** | Arbitrary value that moves up and down freely. Represents snapshot state. | Monotonically non-restricted `float64`. | `avg()`, `max()`, `min()`, `delta()`, `predict_linear()` | `node_memory_Active_bytes 8431024.0` |
| **Histogram** | Samples observations (durations, sizes) into configurable cumulative buckets. | Cumulative counters per explicit bucket upper bound (`le`). | `histogram_quantile()`, `sum(rate())` | `http_request_duration_seconds_bucket{le="0.5"} 120` |
| **Summary** | Computes streaming quantiles ($\phi$-quantiles) directly on the target client node. | Floating-point quantiles (`quantile="0.99"`). | Direct querying (`quantile`) — **No aggregate PromQL**! | `http_request_duration_seconds{quantile="0.99"} 0.42` |

**Low-Level Exposition Layer Deep Dive**:

1. **Histogram Exposition Representation**:
```text
# HELP http_request_duration_seconds Execution latency in seconds.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.05"} 2400
http_request_duration_seconds_bucket{le="0.1"} 3800
http_request_duration_seconds_bucket{le="0.5"} 4200
http_request_duration_seconds_bucket{le="+Inf"} 4250
http_request_duration_seconds_sum 1245.32
http_request_duration_seconds_count 4250
```
*Mechanics*: Target tracks cumulative count of requests $\le$ each upper bound `le`. Calculates exact `_sum` and total `_count`. Enables cross-instance quantile aggregation via `histogram_quantile()`.

2. **Summary Exposition Representation**:
```text
# HELP http_request_duration_seconds Execution latency in seconds.
# TYPE http_request_duration_seconds summary
http_request_duration_seconds{quantile="0.5"} 0.032
http_request_duration_seconds{quantile="0.9"} 0.120
http_request_duration_seconds{quantile="0.99"} 0.420
http_request_duration_seconds_sum 1245.32
http_request_duration_seconds_count 4250
```
*Mechanics*: Quantiles are calculated on the app node via sliding time windows. **Crucial Architectural Limitation**: You **cannot** aggregate Summaries across 10 application pods using standard PromQL (e.g., averaging 99th percentile across 10 nodes yields mathematically invalid statistics).

**Production Scenario / Practical Example**:
An enterprise SLA requires tracking latency for payment APIs:
* Use **Histogram** when you have multiple load-balanced API instances and need to compute cluster-wide 95th/99th percentile SLAs dynamically:
  ```promql
  histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
  ```
* Use **Summary** only when client memory overhead is tiny, target nodes cannot handle bucket overhead, and queries are bounded strictly to single-instance metrics without aggregation needs.

---

### Q6. Provide a complete, production-grade `prometheus.yml` configuration and explain its core directives (`global`, `scrape_configs`, `rule_files`, `alerting`).

**Detailed Answer**:
The `prometheus.yml` file dictates server execution parameters, target ingestion rules, alerting endpoints, and computational rule paths. 

```yaml
global:
  scrape_interval: 15s     # Default interval for scraping targets
  evaluation_interval: 15s # Interval for evaluating recording/alerting rules
  scrape_timeout: 10s      # Timeout for individual scrape HTTP requests
  external_labels:         # Global labels added to all outgoing metrics/alerts
    cluster: 'us-east-prod-k8s'
    environment: 'production'

rule_files:
  - '/etc/prometheus/rules/*.rules.yml'

alerting:
  alertmanagers:
    - scheme: http
      timeout: 10s
      api_version: v2
      static_configs:
        - targets:
            - 'alertmanager-01.monitoring.svc:9093'
            - 'alertmanager-02.monitoring.svc:9093'

scrape_configs:
  - job_name: 'prometheus-self'
    scrape_interval: 30s
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'kubernetes-nodes'
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
      insecure_skip_verify: false
    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    kubernetes_sd_configs:
      - role: node
    relabel_configs:
      - action: labelmap
        regex: __meta_kubernetes_node_label_(.+)
      - target_label: __address__
        replacement: kubernetes.default.svc:443
      - source_labels: [__meta_kubernetes_node_name]
        regex: (.+)
        target_label: __metrics_path__
        replacement: /api/v1/nodes/${1}/proxy/metrics
```

**Key Section Breakdown**:
1. **`global`**:
   * Configures base-level timers. `scrape_timeout` must be strict: **`scrape_timeout` < `scrape_interval`**; otherwise, scrape loops overlap, creating processing bottlenecks.
   * `external_labels`: Essential for Multi-Cluster Prometheus setups, Thanos, and Cortex integrations to guarantee time series uniqueness globally.
2. **`rule_files`**:
   * Path patterns to load PromQL alerts and recording rules. Evaluated sequentially every `evaluation_interval`.
3. **`alerting`**:
   * Defines destination engines receiving active alert notifications. Utilizing multiple Alertmanagers ensures redundancy. Prometheus broadcasts alerts to **all** configured Alertmanager instances simultaneously, which then handle deduplication.
4. **`scrape_configs`**:
   * The execution matrix defining collection targets. Supports static blocks (`static_configs`) and dynamic discovery providers (`kubernetes_sd_configs`, `ec2_sd_configs`).

**Production Scenario / Practical Example**:
In a multi-datacenter cluster, failing to set `external_labels` causes Thanos/Cortex long-term storage engines to reject metric ingestion due to colliding `__name__` and label signatures. Adding `cluster: us-east-prod-k8s` prevents data overwrite incidents in central SRE dashboards.

---

### Q7. Explain the complete Prometheus Relabeling Lifecycle: `relabel_configs` vs. `metric_relabel_configs` with exact execution pipeline phases.

**Detailed Answer**:
Relabeling is a dynamic string manipulation engine executing regex operations against internal labels. It happens in two discrete stages in the ingestion pipeline:

```
                            PROMETHEUS INGESTION PIPELINE
                            
    +--------------------------------------------------------------------------+
    | 1. TARGET DISCOVERY                                                      |
    |    Discovers endpoints; exposes temporary __meta_* hidden labels         |
    +--------------------------------------------------------------------------+
                                         |
                                         v
    +--------------------------------------------------------------------------+
    | 2. relabel_configs (PRE-SCRAPE TARGET FILTERING & MANIPULATION)          |
    |    - Alters target HTTP options (__address__, __scheme__, __metrics_path__) |
    |    - Drops/Keeps targets before network requests are initiated           |
    +--------------------------------------------------------------------------+
                                         |
                                   HTTP GET /metrics
                                         |
                                         v
    +--------------------------------------------------------------------------+
    | 3. SCRAPE EXECUTION & PARSING                                            |
    |    - Target returns raw metric text                                      |
    +--------------------------------------------------------------------------+
                                         |
                                         v
    +--------------------------------------------------------------------------+
    | 4. metric_relabel_configs (POST-SCRAPE TIME SERIES MANIPULATION)         |
    |    - Drops individual high-cardinality metrics/labels                    |
    |    - Rewrites metric names or specific label values                      |
    +--------------------------------------------------------------------------+
                                         |
                                         v
    +--------------------------------------------------------------------------+
    | 5. TSDB INGESTION                                                        |
    |    - Written to WAL and Head Block                                       |
    +--------------------------------------------------------------------------+
```

1. **`relabel_configs` (Pre-Scrape Phase)**:
   * **Execution Point**: Executed **before** Prometheus makes the HTTP network request to scrape the target.
   * **Scope**: Works on target-level metadata (internal labels prefixed with double underscores, e.g., `__meta_kubernetes_pod_name`, `__address__`, `__scheme__`).
   * **Primary Capabilities**:
     * Modifying target routing parameters (`__address__`, `__metrics_path__`).
     * Filtering targets out completely (`action: drop` or `action: keep`) to avoid scraping untagged pods.
     * Transforming target metadata into permanent time series labels.

2. **`metric_relabel_configs` (Post-Scrape Phase)**:
   * **Execution Point**: Executed **after** data has been fetched over HTTP, parsed, but **before** samples are committed to the TSDB Head block.
   * **Scope**: Works on individual ingested time series samples and actual metric names (`__name__`).
   * **Primary Capabilities**:
     * Dropping specific expensive time series metrics scraped from target endpoints.
     * Stripping sensitive or unnecessary labels (e.g., `client_ip`, `user_id`) to control cardinality explosions.

**Production Scenario / Practical Example**:
A platform team wants to:
1. Only scrape Kubernetes pods that have the annotation `prometheus.io/scrape: "true"` (`relabel_configs`).
2. Drop high-volume HTTP metrics like `http_request_duration_seconds_bucket` for static asset requests (`metric_relabel_configs`).

```yaml
scrape_configs:
  - job_name: 'k8s-pods'
    kubernetes_sd_configs:
      - role: pod

    # PRE-SCRAPE: Filter which targets to initiate HTTP requests to
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)

    # POST-SCRAPE: Filter individual samples returned by scraped pods
    metric_relabel_configs:
      - source_labels: [__name__, path]
        action: drop
        regex: 'http_request_duration_seconds_bucket;/static/.*'
```

---

### Q8. Deep Dive into Prometheus Service Discovery (SD): Compare Static, File-Based, and Kubernetes Native SD mechanisms.

**Detailed Answer**:
Prometheus requires explicit target lists to execute scrape loops. Dynamic discovery abstracts IP shifts in cloud-native platforms via built-in Service Discovery (SD) adapters.

```
                            SERVICE DISCOVERY TYPES
                            
  +------------------------------------------------------------------------+
  | 1. static_configs                                                      |
  |    - Hardcoded IPs/Ports in prometheus.yml                              |
  |    - Requires full server reload (SIGHUP) on any target change          |
  +------------------------------------------------------------------------+

  +------------------------------------------------------------------------+
  | 2. file_sd_configs                                                     |
  |    - Reads JSON/YAML files from local disk                             |
  |    - Uses inotify to automatically auto-reload on file changes         |
  |    - Decouples target management from core configuration              |
  +------------------------------------------------------------------------+

  +------------------------------------------------------------------------+
  | 3. kubernetes_sd_configs                                               |
  |    - Connects directly to K8s API Server Watch API                     |
  |    - Discovers targets real-time via Roles: node, service, pod,        |
  |      endpoints, endpointslice, ingress                                 |
  +------------------------------------------------------------------------+
```

1. **Static Configurations (`static_configs`)**:
   * Hardcoded arrays of endpoints. Ideal for static infrastructure (e.g., database hosts, core switches).
   * **Drawback**: Adding or removing targets requires updating `prometheus.yml` and triggering a process configuration reload (`POST /-/reload` or `SIGHUP`).

2. **File-Based Service Discovery (`file_sd_configs`)**:
   * Reads external JSON or YAML target definitions watched via Linux file system notifications (`inotify`).
   * **Architectural Advantage**: Decouples target management from Prometheus configuration. External automated scripts, Consul agents, or Configuration Management tools (Ansible/Terraform) write node lists to `/etc/prometheus/targets/targets.json`. Prometheus dynamically ingests changed targets within milliseconds without a server reload.

3. **Kubernetes Native Service Discovery (`kubernetes_sd_configs`)**:
   * Queries the Kubernetes API Server via `Watch` HTTP long-polling APIs to track pod, service, and endpoint creation/deletion in real time.
   * **Supported Roles**: `node`, `service`, `pod`, `endpoints`, `endpointslice`, `ingress`.
   * **Metadata Generation**: automatically generates extensive hidden `__meta_kubernetes_*` labels (e.g., `__meta_kubernetes_pod_label_app`, `__meta_kubernetes_pod_ip`) that can be filtered via `relabel_configs`.

**Production Scenario / Practical Example**:
An enterprise platform runs hybrid infrastructure (AWS EC2 instances alongside Kubernetes clusters). SREs deploy **File-SD** for legacy EC2 hosts managed by a Python sync script:

`/etc/prometheus/targets/ec2_nodes.json`:
```json
[
  {
    "targets": ["10.0.12.44:9100", "10.0.12.45:9100"],
    "labels": {
      "environment": "production",
      "datacenter": "us-east-1"
    }
  }
]
```

`prometheus.yml` snippet:
```yaml
scrape_configs:
  - job_name: 'ec2_baremetal'
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/*.json'
        refresh_interval: 5m
```

---

### Q9. Explain the OpenMetrics / Prometheus Text Exposition Format, HTTP Header Negotiation, and target scrape execution mechanics.

**Detailed Answer**:
Prometheus target endpoints output metrics as uncompressed plain text over standard HTTP/HTTPS connections. Understanding the specification guarantees target compatibility and avoids parsing failures.

**HTTP Header Negotiation Lifecycle**:
When Prometheus initiates a scrape GET request, it sends explicit `Accept` HTTP headers favoring **OpenMetrics** syntax, falling back to standard Prometheus text formats:

```http
GET /metrics HTTP/1.1
Host: api-service.prod.svc:8080
User-Agent: Prometheus/2.45.0
Accept: application/openmetrics-text;version=1.0.0;q=0.5,application/openmetrics-text;version=0.0.1;q=0.5,text/plain;version=0.0.4;q=0.1,*/*;q=0.2
Accept-Encoding: gzip
```

**Exposition Rules & Requirements**:
1. **Header Lines**: Every metric family SHOULD have a `# HELP` string detailing its purpose and a `# TYPE` string defining its type (`counter`, `gauge`, `histogram`, `summary`, `untyped`).
2. **Label Formatting**: Labels are wrapped in curly braces (`{}`), comma-separated, with label values enclosed in double quotes (`"`). Double quotes and backslashes within label values must be escaped: `\"` and `\\`.
3. **Line Termination**: Lines must be terminated with a single Unix newline character (`\n`).
4. **EOF Requirements**: The payload **MUST** end with a trailing `# EOF` line in OpenMetrics mode (standard Prometheus text format requires a final trailing newline).

```text
# HELP process_cpu_seconds_total Total user and system CPU time spent in seconds.
# TYPE process_cpu_seconds_total counter
process_cpu_seconds_total{mode="user"} 1420.45
process_cpu_seconds_total{mode="system"} 312.10

# HELP cache_hits_total Counter for cache hits.
# TYPE cache_hits_total counter
cache_hits_total{cache_id="redis-main",status="success"} 99512

# EOF
```

**Scrape Processing Overhead**:
If a metric endpoint streams a 50MB response containing 1,000,000 series lines, the Retrieval Engine stream-parses the payload without loading the entire payload into heap memory simultaneously. If total samples exceed `sample_limit` configured for the job, processing terminates instantly, throwing a target error and dropping the scrape.

**Production Scenario / Practical Example**:
A custom Go application service exposes metrics manually. SRE checks for standard syntax compliance issues that cause parsing failures (e.g., missing `# TYPE` declarations or missing trailing newlines):

```bash
# Debug target parsing directly with curl validating headers
curl -s -H "Accept: application/openmetrics-text;version=1.0.0" \
  http://10.244.2.15:8080/metrics | tail -n 5
```

If the response ends cleanly with `# EOF`, OpenMetrics compliance is verified.

---

### Q10. Analyze the four PromQL Data Types, Vector Matching rules (One-to-One, Many-to-One), and label matching logic.

**Detailed Answer**:
PromQL (Prometheus Query Language) operations operate on four core data types:

1. **Instant Vector**: A set of single-sample time series containing a single value per time series, all sharing the exact same timestamp (e.g., `http_requests_total`).
2. **Range Vector**: A set of time series containing a buffer of historical data points over a specified duration for each series (e.g., `http_requests_total[5m]`). **Range vectors cannot be graphed directly in Grafana**; they must be reduced into Instant Vectors via functions like `rate()`, `avg_over_time()`, etc.
3. **Scalar**: A simple numeric floating-point value with no associated labels (e.g., `100` or `3.1415`).
4. **String**: A simple literal string value (currently used mostly in function arguments).

```
Vector Matching Logic:
Instant Vector A (labels: instance, job)   <operator>   Instant Vector B (labels: instance, job)
                              │
               Matching Pair Found on Labels?
                             ├──> YES: Execute Math/Comparison
                             └──> NO:  Drop Sample from Output
```

**Vector Matching Mechanics**:

**1. One-to-One Vector Matching**:
Evaluates elements on the left side against elements on the right side based on matching identical labelsets.

```promql
# Subtract memory cached from total memory where instance labels match 1:1
node_memory_MemTotal_bytes - node_memory_MemCached_bytes
```
If `ignoring` or `on` keywords are used, matching restricts or drops specific labels:
```promql
method_code:http_errors:rate5m / ignoring(code) method:http_requests:rate5m
```

**2. Many-to-One and One-to-Many Vector Matching**:
Used when an element on one side of the operator can match multiple elements on the other side. Requires explicit usage of `group_left` or `group_right` modifiers to determine which side holds the higher cardinality.

```promql
# Aggregate HTTP errors per path and join with application version label metadata
sum(rate(http_requests_total{status=~"5.."}[5m])) by (app, instance) 
  * on (instance) group_left(version) 
app_version_info
```

*Explanation*: `app_version_info` has 1 metric per instance (cardinality 1). The left-hand aggregated rate metric has multiple entries per instance for varying status codes (cardinality Many). `group_left` directs PromQL to take labels (`version`) from the right side and attach them to each matching item on the left side.

**Production Scenario / Practical Example**:
An SRE computes the percentage of memory used per server node across a heterogeneous fleet:

```promql
(
  (node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) 
  / 
  node_memory_MemTotal_bytes
) * 100
```
Because both `node_memory_MemTotal_bytes` and `node_memory_MemAvailable_bytes` output identical labelsets (`instance="10.0.0.1:9100", job="node-exporter"`), standard **One-to-One** matching executes across every instance seamlessly.

---

### Q11. Compare PromQL functions `rate()`, `irate()`, and `increase()`. Explain how counter resets and extrapolation work under the hood.

**Detailed Answer**:
`rate()`, `irate()`, and `increase()` process monotonically increasing **Counter** time series over a Range Vector interval. Choosing the wrong function leads to inaccurate SLA metrics or missed spikes.

```
                           COUNTER DATA SAMPLES OVER TIME
 Value
   ^
40 |                                                    / * (Sample 4: 40)
30 |                                                   /
20 |                        / * (Sample 2: 20)        /
10 |                       /                         /  <-- RESET (Process Restarts)
 0 |____* (Sample 1: 0)___/________* (Sample 3: 2)__/_________________> Time
        t=0s             t=15s     t=30s            t=45s
```

**1. `rate(v[range])`**:
* **Mechanics**: Calculates the average per-second rate of increase across the **entire time window** defined in the range vector.
* **Math Pipeline**:
  1. Finds all samples in the range.
  2. Scans for value drops (e.g., value goes from `20` to `2`). When a drop occurs, it assumes the counter reset to `0`, adding the pre-reset boundary to the post-reset sequence.
  3. Extrapolates missing data to the boundaries of the time range window if sample points don't align perfectly with range borders.
* **Use Case**: Primary choice for alerting rules, long-term trends, and high-level dashboards. Smooths out temporary spikes.

**2. `irate(v[range])`**:
* **Mechanics**: Calculates the instantaneous per-second rate of increase based strictly on the **last two raw data points** inside the specified range vector.
* **Math Pipeline**: Ignores all historical points in the range except the final two samples. Still handles counter resets between those two samples.
* **Use Case**: High-resolution dashboards where sudden, ultra-short spikes (bursty traffic) must be immediately visible. **Do not use `irate()` in alerting rules**, as brief transient spikes will trigger false alarms.

**3. `increase(v[range])`**:
* **Mechanics**: Calculates the absolute total increase across the time range window.
* **Under the Hood**: `increase(v[r])` is literally syntactic sugar for:
  $$\text{increase}(v[r]) = \text{rate}(v[r]) \times \text{seconds\_in\_range}(r)$$
* **Extrapolation Caveat**: Because `increase()` extrapolates data to cover the full requested time window, `increase(http_requests_total[5m])` may return a floating-point number (e.g., `14.32 requests`) even if the underlying counter only increments by integer values.

**Production Scenario / Practical Example**:
Compare `rate` vs `irate` behavior during a sudden 5-second traffic surge of 1,000 incoming requests:
* `rate(http_requests_total[5m])`: Spreads 1,000 requests over 300 seconds $\rightarrow$ shows a smooth increment of **3.33 req/sec**.
* `irate(http_requests_total[5m])`: Evaluates the last 2 scrapes (15 seconds apart) containing the burst $\rightarrow$ accurately reports a real-time spike of **66.6 req/sec**.

---

### Q12. How does `histogram_quantile()` calculate quantiles? Explain the underlying linear interpolation logic, bucket requirements, and common pitfalls.

**Detailed Answer**:
Prometheus does not store individual raw latency events due to storage costs. Instead, client libraries classify request latencies into cumulative fixed-range buckets. The `histogram_quantile(phi, v)` function estimates the quantile $\phi$ (e.g., $\phi = 0.95$ for 95th percentile) using **linear interpolation** across those cumulative bucket counts.

```
Cumulative Count
  ^
  |                                                +------+ (le="+Inf", count=100)
  |                                 +--------------+ (le="1.0", count=90)  <-- Target 95th falls in here!
  |                  +--------------+ (le="0.5", count=70)
  |   +--------------+ (le="0.1", count=20)
  +---+--------------+--------------+--------------+--------------------> Latency Bucket (le)
```

**Mathematical Step-by-Step Execution**:

1. **Sum Bucket Rates**: SRE runs a query summing rate counts across bucket boundaries:
   ```promql
   histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
   ```
2. **Find Target Rank**: The function computes total observations $N = \text{Count at } le="+Inf"$. The rank of the target sample is calculated: $R = \phi \times N$.
3. **Locate Target Bucket**: Finds the lowest bucket boundary $le_{upper}$ whose cumulative sample count is $\ge R$, along with the preceding lower bucket $le_{lower}$.
4. **Linear Interpolation Calculation**: It assumes samples within the bucket spanning $[le_{lower}, le_{upper}]$ are distributed uniformly. The quantile estimate is computed via:

$$q = le_{lower} + (le_{upper} - le_{lower}) \times \frac{R - N_{lower}}{N_{upper} - N_{lower}}$$

Where:
* $le_{lower}, le_{upper}$: Lower and upper bounds of the target bucket.
* $N_{lower}, N_{upper}$: Cumulative sample counts of the lower and upper bounds.
* $R$: Target sample rank ($\phi \times N$).

**Bucket Boundary Design Rules & Pitfalls**:
* **Missing Bucket Boundaries**: If your highest bucket boundary is `le="1.0"`, but latencies reach `5.0` seconds, all those samples collect in `le="+Inf"`. `histogram_quantile()` will linearly interpolate between `1.0` and $+\infty$, returning highly inaccurate values.
* **`by (le)` Clause Mandate**: You **MUST** include `le` in the `by` aggregation clause of the inner `sum()` function. Omitting `by (le)` strips the bucket threshold label, rendering quantile calculations mathematically impossible.

**Production Scenario / Practical Example**:
An application exposes bucket latencies `{le="0.1"}: 40`, `{le="0.5"}: 80`, `{le="1.0"}: 100`.
To find the median ($\phi = 0.50$):
* $N = 100$ total samples. Target rank $R = 0.50 \times 100 = 50$.
* Rank 50 falls into bucket $[0.1, 0.5]$, where $N_{lower} = 40$ and $N_{upper} = 80$.

$$q = 0.1 + (0.5 - 0.1) \times \frac{50 - 40}{80 - 40} = 0.1 + 0.4 \times \frac{10}{40} = 0.2 \text{ seconds}$$

The calculated 50th percentile latency is **0.2 seconds** (200ms).

---

### Q13. Detail High Availability (HA) topology basics for Prometheus: Dual Scraping, Alert Deduplication via Alertmanager, and native limitations.

**Detailed Answer**:
Prometheus does not natively support a clustered, master-worker, or state-sharing operational model. Server instances operate entirely independently. To achieve High Availability (HA) without complex storage backends (like Thanos or Cortex), SREs deploy **Dual-Scrapes Architecture**.

```
                   +------------------------+
                   |     Service Target     |
                   +------------------------+
                       /                \
          Scrape      /                  \ Scrape
                     v                    v
+-----------------------+              +-----------------------+
| Prometheus Server A   |              | Prometheus Server B   |
| (Independent TSDB)    |              | (Independent TSDB)    |
+-----------------------+              +-----------------------+
           |                                       |
           | Fires Alert                           | Fires Alert
           v                                       v
+--------------------------------------------------------------+
|                    Alertmanager Cluster                      |
| (Gossip Protocol / Mesh Peer-to-Peer Alert Deduplication)    |
+--------------------------------------------------------------+
```

**Architecture Mechanics of Dual-Scrape HA**:

1. **Redundant Server Pair**:
   * Two identical Prometheus instances (Server A and Server B) are deployed with identical target scrape configurations (`prometheus.yml`).
   * Both servers scrape the **exact same targets** independently at the exact same intervals.
   * Both servers execute identical rule evaluation loops and generate independent local time-series data.

2. **Deduplication via Alertmanager Mesh**:
   * Both Prometheus instances evaluate alerting rules simultaneously. When a threshold breaks, **both Prometheus instances send duplicate HTTP alert notifications** to the Alertmanager pool.
   * Alertmanager instances run in a clustered mesh connected via the **Mesh/Gossip protocol** (Weave Net Mesh implementation).
   * Alertmanager deduplicates incoming alerts based on matching alert label hashes (`alertname`, `instance`, `service`) over a configurable deduplication window before sending notifications to PagerDuty or Slack.

**Native Limitations of Basic HA**:
* **Data Divergence**: Samples between Server A and Server B will have slightly different timestamps ($\pm \text{few milliseconds}$) and values if targets change between scrapes. Queries executed on Server A versus Server B may yield slightly different UI graph lines.
* **No Shared Query State**: If Prometheus Server A crashes, Grafana dashboards connected to Server A show missing graph gaps, despite Server B holding the data.
* **No Historical Backfilling**: Server A cannot naturally backfill its missing storage blocks from Server B post-recovery.

**Production Scenario / Practical Example**:
In a Kubernetes deployment, an SRE runs Prometheus HA using a statefulset of 2 replicas with identical Alertmanager target configurations:

```yaml
# Prometheus StatefulSet configuration snippet
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: prometheus-k8s
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: prometheus
          args:
            - "--config.file=/etc/prometheus/prometheus.yml"
            - "--storage.tsdb.path=/prometheus"
            # Alertmanager HA targets
            - "--alertmanager.url=http://alertmanager-0.alertmanager-mesh:9093"
            - "--alertmanager.url=http://alertmanager-1.alertmanager-mesh:9093"
```

---

### Q14. What is Prometheus Federation? Differentiate Hierarchical vs. Cross-Service Federation topologies, detailing trade-offs and performance hazards.

**Detailed Answer**:
Federation allows a Prometheus server to scrape selected time series from another Prometheus server via the standard `/federate` HTTP endpoint.

```
                        HIERARCHICAL FEDERATION
                        
                    +------------------------------+
                    | Global Prometheus Server     |
                    | (Aggregated Long-term / NOC) |
                    +------------------------------+
                       /                        \
      Scrapes /federate                          Scrapes /federate
                     /                            \
                    v                              v
   +--------------------------------+  +--------------------------------+
   | Datacenter A Prometheus Server |  | Datacenter B Prometheus Server |
   | (Scrapes 500 Edge Pods)        |  | (Scrapes 500 Edge Pods)        |
   +--------------------------------+  +--------------------------------+
```

**1. Hierarchical Federation Topology**:
* **Structure**: A centralized "Global" Prometheus server scrapes pre-aggregated metrics from regional edge Prometheus servers.
* **Use Case**: Multi-region or multi-cluster observability where global dashboards require high-level infrastructure visibility without scraping millions of edge pod metrics directly across wide area networks (WAN).

**2. Cross-Service (Functional) Federation Topology**:
* **Structure**: Service-level Prometheus servers scrape metrics from specialized infrastructure servers (e.g., a Dedicated Application Prometheus scrapes database-specific metrics from a specialized Storage Operations Prometheus).
* **Use Case**: Splitting monitoring workloads by domain responsibilities across engineering teams.

**The `/federate` Endpoint Mechanics**:
The downstream Prometheus queries the upstream Prometheus using the special federate API endpoint:
```http
GET /federate?match[]={job="node-exporter",__name__=~"node_cpu_.*"}&match[]={__name__="job:http_requests:rate5m"} HTTP/1.1
```
The upstream server evaluates the `match[]` PromQL expressions instantly against its local TSDB, serializes matching current metrics, and streams them back to the downstream requester.

**Performance Hazards & Critical Trade-offs**:
* **Cardinality Explosions**: Pulling unaggregated, raw raw metrics via federation (e.g., `match[]={__name__=~".+"}`) forces the upstream server to compute massive vector matches, serializing gigabytes of text. This often causes OOM (Out Of Memory) crashes on **both** servers.
* **Double Storage Overhead**: Storage is duplicated. Metrics exist on the local edge server and are written again into the global server TSDB.
* **Rule Dependency Rule**: Federation **MUST ONLY pull pre-aggregated recording rules** or explicit subset series (e.g., pulling `job:http_requests:rate5m` instead of millions of individual raw `http_requests_total` counter instances).

**Production Scenario / Practical Example**:
Regional clusters scrape node metrics locally. A Central Prometheus federates **only** 5-minute pre-aggregated averages from Regional Cluster 1:

`prometheus.yml` on Central Prometheus:
```yaml
scrape_configs:
  - job_name: 'federate-cluster-us-east'
    scrape_interval: 1m
    honor_labels: true  # Preserves original instance/job labels from edge
    metrics_path: '/federate'
    params:
      'match[]':
        - '{job="recording-rules"}' # Pull ONLY pre-computed rules
        - 'cluster:node_cpu:avg_rate5m'
    static_configs:
      - targets: ['prometheus-edge-us-east.company.internal:9090']
```

---

### Q15. Explain the architecture of Node Exporter: textfile collector mechanics, security hardening, systemd deployment, and runtime tuning flags.

**Detailed Answer**:
`node_exporter` is the official Prometheus exporter for Unix/Linux kernel and hardware metrics. It operates by reading Linux `/proc`, `/sys`, and OS-level syscall interfaces, translating low-level kernel metrics into standard Prometheus text format.

```
                                NODE EXPORTER ARCHITECTURE
                                
   +----------------------------------------------------------------------------------+
   | Linux Kernel (/proc, /sys, system calls)                                         |
   +----------------------------------------------------------------------------------+
          │                        │                        │
          v                        v                        v
+------------------+     +------------------+     +------------------+
| cpu collector    |     | meminfo collector|     | diskstats collect| ... [Default Collectors]
+------------------+     +------------------+     +------------------+
          │                        │                        │
          +------------------------+------------------------+
                                   │
                                   v
+-------------------------------------------------------------------------------------+
| textfile collector  <-- Custom scripts write *.prom files into /var/lib/node_exporter|
+-------------------------------------------------------------------------------------+
                                   │
                                   v
+-------------------------------------------------------------------------------------+
| HTTP Server (Default Port :9100)  <-- Scraped by Prometheus Server                   |
+-------------------------------------------------------------------------------------+
```

**1. Collectors Pipeline & Tuning**:
Node exporter uses modular collectors. Expensive collectors (e.g., `bcache`, `arp`, `mountstats`) can cause CPU load or lock up if NFS shares hang.
* **Disabling Unnecessary Collectors**: Limit footprint using `--no-collector.<name>` flags.
* **Enabling Crucial Collectors**: Enable metrics like `--collector.systemd` or `--collector.processes` explicitly.

**2. The Textfile Collector**:
Allows custom shell scripts, cron jobs, or security scanners to expose arbitrary custom metrics by writing static `.prom` metric files into a monitored directory.

**Production-Grade Systemd Unit File with Hardening**:

Create unit file at `/etc/systemd/system/node_exporter.service`:

```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
Type=simple
User=node_exporter
Group=node_exporter
ExecStart=/usr/local/bin/node_exporter \
  --web.listen-address=127.0.0.1:9100 \
  --collector.textfile.directory=/var/lib/node_exporter/textfile_collector \
  --collector.systemd \
  --no-collector.zfs \
  --no-collector.btrfs

# Linux Security Hardening Constraints
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
PrivateDevices=true
ProtectKernelTunables=true
ProtectControlGroups=true
ReadOnlyPaths=/
ReadWritePaths=/var/lib/node_exporter/textfile_collector

Restart=always
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

**Production Scenario / Practical Example**:
An SRE runs a night-time backup script and needs to expose its outcome metrics to Prometheus via the textfile collector:

```bash
#!/bin/bash
# Backup execution script
LOCATION="/var/lib/node_exporter/textfile_collector/db_backup.prom"

if /opt/scripts/perform_db_backup.sh; then
  echo 'db_backup_success{type="mysql"} 1' > "${LOCATION}.$$"
else
  echo 'db_backup_success{type="mysql"} 0' > "${LOCATION}.$$"
fi

echo "db_backup_last_timestamp_seconds $(date +%s)" >> "${LOCATION}.$$"

# Atomic swap to prevent Prometheus reading partial files mid-write
mv "${LOCATION}.$$" "${LOCATION}"
```

---

### Q16. Analyze Scrape Synthetic Metrics: `up`, `scrape_duration_seconds`, `scrape_samples_scraped`, and `scrape_response_size_bytes`.

**Detailed Answer**:
During every scrape loop, Prometheus automatically synthesizes meta-metrics evaluating the performance and health of the target scrape transaction. These metrics are injected into the TSDB alongside the target's actual metric payload.

```
                           SCRAPE SYNTHETIC METRICS METRICS
                           
           Target Endpoint HTTP GET Response (200 OK, 1500 Samples, 45KB)
                                          │
                                          v
+----------------------------------------------------------------------------------+
| Injected Synthetic Metrics:                                                      |
|                                                                                  |
| up{job="api", instance="10.0.0.1:80"} = 1                                        |
| scrape_duration_seconds{job="api", instance="10.0.0.1:80"} = 0.042               |
| scrape_samples_scraped{job="api", instance="10.0.0.1:80"} = 1500                 |
| scrape_response_size_bytes{job="api", instance="10.0.0.1:80"} = 46080            |
| scrape_series_added{job="api", instance="10.0.0.1:80"} = 12                      |
+----------------------------------------------------------------------------------+
```

1. **`up` (Gauge)**:
   * Values: `1` if the scrape succeeded (target returned HTTP 200 OK within `scrape_timeout`); `0` if the scrape failed (connection refused, DNS failure, timeout, parsing error).
   * Fundamental metric for measuring target availability and service uptime SLAs.

2. **`scrape_duration_seconds` (Gauge)**:
   * Stores the latency (in seconds) required to complete the HTTP request network transfer and parse the response text.
   * Key for identifying target exporters experiencing CPU contention or IO blockages.

3. **`scrape_samples_scraped` (Gauge)**:
   * The exact count of raw metrics/samples exposed by the target during this scrape.
   * Essential for tracking **metric cardinality expansion** per pod/instance.

4. **`scrape_response_size_bytes` (Gauge)**:
   * Uncompressed HTTP response payload size in bytes.

5. **`scrape_series_added` (Gauge)**:
   * Number of completely new time series introduced by this target in this specific scrape. High numbers indicate churn (short-lived metric tags).

**Production Scenario / Practical Example**:
An SRE sets up an emergency alert catching "Heavy Target Exporters" that threaten to crash Prometheus memory limits due to sudden metric growth:

```promql
# Alert if any single target exposes more than 50,000 metrics in a single scrape
- alert: TargetExposingExcessiveMetrics
  expr: scrape_samples_scraped > 50000
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Target {{ $labels.instance }} cardinality explosion detected"
    description: "Instance {{ $labels.instance }} under job {{ $labels.job }} is exposing {{ $value }} samples, exceeding safety limit of 50,000."
```

---

### Q17. Storage and Retention Management: Explain `--storage.tsdb.retention.time`, `--storage.tsdb.retention.size`, block compaction sizing, and emergency disk cleanup steps.

**Detailed Answer**:
Prometheus manages disk retention using two CLI execution parameters configured on server startup:

* `--storage.tsdb.retention.time`: Temporal retention limit (e.g., `30d`, `1y`). Default is `15d`.
* `--storage.tsdb.retention.size`: Maximum disk capacity limit for historical block storage (e.g., `500GB`).

```
Disk Retention Trigger Mechanism:
                      ┌───────────────────────────┐
                      │   Total Storage Space     │
                      └─────────────┬─────────────┘
                                    │
           Is Total Block Size > retention.size OR Oldest Block > retention.time?
                                    │
                                 ├──> YES: Delete Oldest Compacted Block Entirely
                                 └──> NO:  Maintain Storage
```

**Compaction Sizing Dynamics**:
The TSDB Compaction engine creates block sizes matching progressive multi-tier time windows: `2h` $\rightarrow$ `6h` $\rightarrow$ `20h`. The maximum size of any single compacted block is capped at **10% of total retention time** or **20 hours** by default. A system configured for `30d` retention will hold historical blocks covering 20-hour windows.

**Emergency Out-Of-Disk-Space Recovery Procedure**:
If disk utilization hits 100%, TSDB panics and shuts down to prevent data corruption. **Never manually execute `rm -rf` inside the active `/wal` directory**, as doing so breaks series integrity and prevents crash recovery.

**Step-by-Step Emergency Cleanup Standard Operating Procedure (SOP)**:

1. **Stop Prometheus Process**:
   ```bash
   systemctl stop prometheus
   ```
2. **Identify and Safely Remove Oldest Compacted Block Directories**:
   Navigate to the data directory, locate the oldest block directory via timestamp, and remove it manually:
   ```bash
   cd /var/lib/prometheus/data/
   # List oldest block ULID directories
   ls -ld 01* | head -n 2
   # Delete the single oldest compacted block directory safely
   rm -rf 01J8A5K9Z1N2X3Y4Z5W6V7U8T9
   ```
3. **Adjust Flags in Systemd Service Configuration**:
   Lower retention parameter values in `/etc/systemd/system/prometheus.service`:
   ```ini
   --storage.tsdb.retention.size=150GB
   --storage.tsdb.retention.time=7d
   ```
4. **Restart Prometheus and Monitor Logs**:
   ```bash
   systemctl start prometheus
   journalctl -u prometheus -f --grep="TSDB"
   ```

---

### Q18. How do you harden a Prometheus deployment? Detail API security, mTLS, Basic Auth, network policies, and RBAC patterns.

**Detailed Answer**:
Out of the box, Prometheus prioritizes simplicity over security: the HTTP API (`:9090`) operates over unencrypted HTTP without authentication, allowing any user to read metrics, inspect scrape configs, or trigger admin deletions if enabled. Production environments require a multi-layered security hardening posture.

```
                  HARDENED PROMETHEUS ARCHITECTURE
                  
Client / Grafana                Kubernetes Ingress / TLS Proxy        Prometheus Container
+---------------+     HTTPS     +----------------------------+  HTTP  +-------------------+
| Authenticated | ------------> | BasicAuth / OAuth Proxy    | -----> | Prometheus API    |
| Query Client  |   (Port 443)  | (mTLS Termination)         | (:9090)| (Non-Root User)   |
+---------------+               +----------------------------+        +-------------------+
                                                                               │
                                                                       NetworkPolicy Enforces
                                                                       Scrape Traffic Only
```

**1. API Authentication & TLS Enforcement**:
Native TLS and Basic Auth can be enforced using the web configuration file option (`--web.config.file=/etc/prometheus/web-config.yml`).

`/etc/prometheus/web-config.yml`:
```yaml
tls_server_config:
  cert_file: /etc/prometheus/certs/server.crt
  key_file: /etc/prometheus/certs/server.key
  client_auth_type: "RequireAndVerifyClientCert"
  client_ca_file: /etc/prometheus/certs/ca.crt

basic_auth_users:
  # Bcrypt hash generated via htpasswd for user 'admin'
  admin: "$2y$10$7L18...UvXqS5x.Z8uO/4mXz56R2K3x8W1v2Y3Z4"
```

**2. Network Policies (Kubernetes Isolation)**:
Restrict access to Prometheus endpoints so only Grafana pods can reach port `9090`, and Prometheus can only connect to target workloads:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: prometheus-security-policy
  namespace: monitoring
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: prometheus
  policyTypes:
    - Ingress
    - Egress
  ingress:
    # Allow inbound access ONLY from Grafana instances
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: grafana
      ports:
        - protocol: TCP
          port: 9090
  egress:
    # Allow egress to scrape targets and cluster API
    - to: []
```

**3. Container Hardening**:
Run the Prometheus container explicitly as non-root with read-only root filesystem configurations.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 65534 # Default 'nobody' user in Prometheus images
  runAsGroup: 65534
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

---

### Q19. Prometheus Operator Architecture: Explain Custom Resource Definitions (CRDs) including `Prometheus`, `ServiceMonitor`, `PodMonitor`, and `PrometheusRule`.

**Detailed Answer**:
The Prometheus Operator automates the operational lifecycle of Prometheus deployments inside Kubernetes. Instead of manually editing single, monolithic `prometheus.yml` ConfigMaps, SREs manage infrastructure declaratively using Kubernetes Custom Resource Definitions (CRDs).

```
                            PROMETHEUS OPERATOR PARADIGM
                            
  +--------------------+         +-------------------+         +--------------------+
  |   ServiceMonitor   |         |    PodMonitor     |         |   PrometheusRule   |
  | (CRD: Service Match|         | (CRD: Pod Direct) |         | (CRD: Rules/Alerts)|
  +--------------------+         +-------------------+         +--------------------+
            │                              │                             │
            +------------------------------+-----------------------------+
                                           │
                                           v Watches & Compiles
                        +------------------------------------+
                        |       Prometheus Operator          |
                        +------------------------------------+
                                           │
                                           v Generates dynamically
                        +------------------------------------+
                        | Secret: prometheus.yml.gz          |
                        +------------------------------------+
                                           │
                                           v Hot-reloads (SIGHUP)
                        +------------------------------------+
                        |      Prometheus StatefulSet        |
                        +------------------------------------+
```

**Core Custom Resource Definitions (CRDs)**:

1. **`Prometheus`**: Defines the desired state of a Prometheus StatefulSet deployment (replica count, storage retention, persistent volume claims, secrets, and label selectors matching targeting monitors).
2. **`ServiceMonitor`**: Declaratively specifies how groups of Kubernetes Services should be scraped. The Operator watches for `ServiceMonitor` manifests, discovers underlying Kubernetes endpoints, and updates the active `prometheus.yml` file dynamically.
3. **`PodMonitor`**: Similar to `ServiceMonitor`, but bypasses Kubernetes Services to target pod endpoints directly (useful for targets without backing Services, like DaemonSets).
4. **`PrometheusRule`**: Defines PromQL alerting and recording rules declaratively. The operator validates syntax and mounts them into Prometheus rule directories automatically.

**Production Scenario / Practical Example**:
An SRE deploys a `ServiceMonitor` targeting a microservice exposing metrics on port `8080`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: payment-service-monitor
  namespace: monitoring
  labels:
    release: prometheus-stack # Label MUST match Prometheus CRD serviceMonitorSelector
spec:
  selector:
    matchLabels:
      app: payment-processor # Targets Services with this label
  namespaceSelector:
    matchNames:
      - production
  endpoints:
    - port: metrics-port # Named port in target Service spec
      path: /metrics
      interval: 15s
      scrapeTimeout: 10s
      metricRelabelings:
        - sourceLabels: [__name__]
          action: drop
          regex: 'debug_.*'
```

---

### Q20. Define Recording Rules: Syntax, evaluation loop mechanics, performance optimization benefits, and metric naming conventions.

**Detailed Answer**:
Recording Rules pre-calculate expensive PromQL expressions (aggregations, rates, complex joins) and save the resulting time series back into the TSDB as a new synthetic metric.

```
                              RECORDING RULE LIFECYCLE
                              
  Query Executed Every 15s (evaluation_interval)
  ┌────────────────────────────────────────────────────────────────────────┐
  │ sum(rate(http_requests_total{status=~"5.."}[5m])) by (job, environment)│
  └────────────────────────────────────────────────────────────────────────┘
                                      │
                                      v Computed Output Written to TSDB
  ┌────────────────────────────────────────────────────────────────────────┐
  │ New Metric: job_environment:http_requests_5xx:rate5m                   │
  └────────────────────────────────────────────────────────────────────────┘
                                      │
                                      v Query Speedup!
  Dashboards and Alert Rules Query the Pre-Calculated Metric Directly in < 1ms
```

**1. Architectural Benefits**:
* **Dashboard Optimization**: Querying `sum(rate(http_requests_total[5m]))` across 10,000 pods on a multi-panel Grafana dashboard forces Prometheus to process millions of samples per request, taking 10+ seconds. Querying a pre-computed recording rule returns in less than **5 milliseconds**.
* **Alerting Engine Offloading**: Alerting rules query single pre-calculated metrics instead of executing expensive nested range vector calculations on every evaluation interval loop.

**2. Metric Naming Convention Standard**:
Standard Prometheus conventions mandate structured naming format for recording rules:
$$\text{level}:\text{metric}:\text{operations}$$

Where:
* **level**: The aggregation level and output labels (`job`, `instance`, `cluster`).
* **metric**: The target metric name being evaluated (`http_requests_total`).
* **operations**: The mathematical operational transformations applied (`rate5m`, `mean`, `sum`).

Example: `job:http_requests_total:rate5m`

**Production Scenario / Practical Example**:
An enterprise platform defines a `PrometheusRule` resource generating recording rules for cross-service API error monitoring:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: http-aggregate-rules
  namespace: monitoring
spec:
  groups:
    - name: http_rate_rules
      interval: 15s # Evaluation interval for this rule group
      rules:
        # Pre-compute 5-minute HTTP request rate grouped by job
        - record: job:http_requests:rate5m
          expr: sum(rate(http_requests_total[5m])) by (job)

        # Pre-compute 5-minute HTTP 5xx error rate grouped by job
        - record: job:http_errors_5xx:rate5m
          expr: sum(rate(http_requests_total{status=~"5.."}[5m])) by (job)

        # Pre-compute error ratio percentage using previous recording rules
        - record: job:http_error_ratio:ratio5m
          expr: |
            job:http_errors_5xx:rate5m 
            / 
            job:http_requests:rate5m
```

Using these recording rules, Grafana dashboards render instantly regardless of underlying node scaling, and alerting rules reference `job:http_error_ratio:ratio5m > 0.05` efficiently.