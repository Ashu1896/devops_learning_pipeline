# ELK Stack - Part 2 - Technical Study Guide & Notes

# ELK Stack Enterprise Study Guide (Part 2/3)
## Advanced Configurations, Performance Tuning, Security Capabilities, Sandboxing, & Scale Boundaries

---

## 1. Part Introduction and Scope

This second installment of the ELK Stack Enterprise Study Guide covers advanced cluster engineering, performance optimization, enterprise security implementation, and scaling limits. While Part 1 established core conceptual mechanics, Part 2 provides the technical depth required to architect, harden, and optimize multi-node Elasticsearch, Logstash, and Kibana (ELK) environments ingesting multi-terabyte daily workloads.

### Scope Covered in This Guide
* **Advanced Storage & Tiering Architectures**: Multi-tier architectures (Hot/Warm/Cold/Frozen), Data Streams, and Searchable Snapshots backed by cloud object storage.
* **Deep Performance Engineering**: Lucene segment merging, JVM heap architecture (Compressed OOPs, ZGC vs. G1GC), OS kernel optimization, and translog durability management.
* **Zero-Trust Enterprise Security**: Transport and HTTP layer mTLS, Role-Based Access Control (RBAC), Attribute-Based Access Control (ABAC), Field-Level Security (FLS), Document-Level Security (DLS), and audit compliance logging.
* **High-Availability & Multi-Cluster Topology**: Cross-Cluster Search (CCS), Cross-Cluster Replication (CCR), and zero-downtime rolling upgrades.
* **Infrastructure Automation**: Infrastructure as Code (IaC) deployment patterns using the Elastic Cloud on Kubernetes (ECK) operator, Terraform, and Ansible.

---

## 2. Why These Concepts Are Critical for High-Availability Systems

At scale, an unoptimized or unsecured Elasticsearch cluster exhibits distinct failure modes:

```
Ingest Burst → Heap Exhaustion (GC Pauses) → Node Unresponsiveness 
   → Master drops Node → Uncoordinated Shard Rebalancing → Disk I/O Saturation → Cascading Failure
```

1. **Preventing Cascading Cluster Failures**: Without circuit breakers (`indices.breaker.total.use_real_memory`) and managed queue depths, high-volume ingestion spikes can induce long JVM Garbage Collection (GC) pauses. Master nodes mistake these pauses for node failures, triggering redundant shard reallocations that flood network backplanes and saturate storage I/O.
2. **Mitigating Cost at Scale**: Storing all historical indices on high-performance NVMe drives quickly becomes cost-prohibitive. Implementing lifecycle management with searchable snapshots reduces storage expenditure by up to 70% while keeping historical logs queryable.
3. **Data Isolation in Multi-Tenant Environments**: Without document-level and field-level security, raw log streams risk exposing PII, PCI-DSS, or HIPAA data to unauthorized operational teams.
4. **Resilience Against Region Outages**: Cross-Cluster Replication (CCR) provides active-passive and active-active cross-datacenter failover, maintaining operational continuity during localized infrastructure outages.

---

## 3. Real-World Enterprise Use Cases

### Enterprise Use Case 1: Multi-Tenant Financial Transaction Audit Trail
* **Scale**: 15 TB/day ingestion, 3-year data retention, peak load of 180,000 write events/sec.
* **Requirements**: Sub-second search responses for internal compliance audits, zero loss of transaction records, strict tenant-based isolation (PCI-DSS compliance).
* **Architectural Design**:
  * **Ingest Tier**: Logstash pipeline with Persistent Queues (PQ) on local SSDs behind a Layer 4 Load Balancer.
  * **Processing**: Logstash parses incoming JSON payloads, redacting Primary Account Numbers (PAN) using `grok` and `hash` filters prior to writing to Elasticsearch.
  * **Storage Architecture**:
    * **Hot Tier** (0–7 days): Dedicated NVMe instance nodes, 30 shards per data stream, primary-to-replica ratio of 1:1.
    * **Warm Tier** (8–30 days): High-density SATA SSD nodes, force-merged to 1 segment per index to maximize read performance and compress data storage.
    * **Cold/Frozen Tier** (31–1095 days): Read-only indices backed by AWS S3 via Searchable Snapshots (`shared` cache mode), incurring near-zero compute overhead when idle.
  * **Security Enforcement**: Custom RBAC policies paired with Document-Level Security (DLS) queries (`{"term": {"tenant_id": "${user_metadata.tenant_id}"}}`) ensure tenants only query their own ledger entries.

### Enterprise Use Case 2: Global Threat Detection & SOC SIEM
* **Scale**: 80 TB/day ingestion across 4 geographic regions (US-East, US-West, EU-Central, AP-Southeast).
* **Requirements**: Centralized threat hunting without centralizing storage, compliance with regional data residency laws (e.g., GDPR).
* **Architectural Design**:
  * **Topology**: Decentralized Elasticsearch clusters deployed within regional cloud boundaries (e.g., Frankfurt for EU, Virginia for US).
  * **Cross-Cluster Search (CCS)**: A central Security Operations Center (SOC) running Kibana executes Cross-Cluster Search across remote clusters. Raw data remains inside its home region while aggregate analytics stream to the central Kibana dashboard.
  * **Cross-Cluster Replication (CCR)**: High-priority security alert indices are replicated unidirectionally to a central cold standby cluster for global incident response.

---

## 4. Comprehensive Architecture Explanation

An enterprise ELK deployment uses dedicated node roles to isolate workloads. This prevents heavy analytical queries from starving ingestion channels, and prevents high write throughput from degrading cluster coordination.

```mermaid
flowchart TD
    subgraph Data Sources
        B1[Beats Agent / Edge]
        FB1[Fluentbit / App Logs]
    end

    subgraph Buffer Layer
        KAFKA[Kafka Queue Cluster]
    end

    subgraph Parsing & Ingestion Tier
        LS1[Logstash Worker Node 1]
        LS2[Logstash Worker Node 2]
    end

    subgraph Elastic Cluster Boundary
        subgraph Master Tier
            M1[Master-Eligible Node 1]
            M2[Master-Eligible Node 2]
            M3[Master-Eligible Node 3]
        end

        subgraph Ingest & Coordination Tier
            C1[Coordinating / Ingest Node 1]
            C2[Coordinating / Ingest Node 2]
        end

        subgraph Data Storage Tiers
            subgraph Hot Tier
                H1[Hot Data Node - NVMe]
                H2[Hot Data Node - NVMe]
            end
            subgraph Warm Tier
                W1[Warm Data Node - SSD]
                W2[Warm Data Node - SSD]
            end
            subgraph Frozen Tier
                FZ1[Frozen Data Node]
            end
        end
    end

    subgraph Object Storage
        S3[(AWS S3 / Blob Storage)]
    end

    subgraph Consumption Layer
        KIBANA[Kibana Enterprise]
        API[External SOC / SIEM Tools]
    end

    B1 --> KAFKA
    FB1 --> KAFKA
    KAFKA --> LS1
    KAFKA --> LS2
    LS1 --> C1
    LS2 --> C2

    C1 --> H1
    C1 --> H2
    C2 --> H1
    C2 --> H2

    H1 -. ILM Rollover .-> W1
    H2 -. ILM Rollover .-> W2
    W1 -. ILM Mount .-> FZ1
    W2 -. ILM Mount .-> FZ1

    FZ1 <--> S3

    KIBANA --> C1
    API --> C2
```

### Critical Components & Internal Mechanics

1. **Dedicated Master Nodes (`node.roles: [ "master" ]`)**:
   * Responsible for global cluster operations: managing shard allocation, index mapping updates, and tracking node join/leave events.
   * **Production Rule**: Run at least 3 dedicated master nodes. Never assign `data` or `ingest` roles to master nodes in production to avoid JVM garbage collection pauses that could cause master node dropouts.
2. **Coordinating-Only Nodes (`node.roles: []`)**:
   * Act as smart routers and aggregation processors. They accept incoming REST queries, scatter requests across relevant data nodes, assemble responses, and execute final scatter-gather operations (e.g., heavy terms aggregations).
3. **Ingest Nodes (`node.roles: [ "ingest" ]`)**:
   * Execute lightweight data transformations via Ingest Pipelines before indexing. These process `grok`, `geoip`, `date`, and `rename` operations directly within Elasticsearch, reducing the need for downstream Logstash processing for standard schemas.
4. **Hot Data Nodes (`node.roles: [ "data_hot", "data_content" ]`)**:
   * Optimized for raw write operations and fast indexing. They run on compute instances with high CPU core counts and local NVMe storage arrays configured in RAID 0 or managed SSD volumes.
5. **Warm / Cold Data Nodes (`node.roles: [ "data_warm" ]`, `[ "data_cold" ]`)**:
   * Optimized for cost-effective storage. Warm nodes use larger attached SSD or HDD storage. Indices mounted on warm nodes are set to read-only and force-merged into optimized Lucene segments.
6. **Frozen Data Nodes (`node.roles: [ "data_frozen" ]`)**:
   * Direct queries to indices stored in object repositories (S3, GCS, Azure Blob). Local disk space is used only as a temporary cache for fetched index pages.

---

## 5. Types, Classifications, and Node Roles

Modern Elasticsearch clusters use fine-grained, specialized node roles. Configuring distinct role capabilities prevents resource contention across nodes.

### Node Role Matrix

| Node Role Keyword | Core Responsibility | CPU Profile | RAM Requirements | Disk Profile |
| :--- | :--- | :--- | :--- | :--- |
| `master` | Cluster state orchestration, metadata updates | Low (2–4 cores) | Moderate (4–8 GB Heap) | Small, highly reliable SSD |
| `ingest` | Executing Ingest Pipeline transformations | High (16–32 cores) | Moderate (8–16 GB Heap) | Minimal transient storage |
| `coordinating` | Query parsing, scatter-gather, final aggregations | High (16–32 cores) | High (16–32 GB Heap) | None required |
| `data_hot` | Ingestion, index creation, immediate search queries | Very High (16–64 cores)| High (32 GB Heap max limit) | Fast Local NVMe (RAID 0/Local attached) |
| `data_warm` | Read-heavy queries, index force-merging | Moderate (8–16 cores) | High (32 GB Heap) | Medium SSD / Provisioned IOPS |
| `data_cold` | Read-only long-term storage | Low-Moderate (4–8 cores)| High (32 GB Heap) | Low-cost Storage / HDD / Mounted Snapshots |
| `data_frozen` | Querying mounted snapshots on cloud storage | High Compute for fetch | High Cache RAM | Small local SSD cache (~10% of total tier data) |
| `ml` | Machine Learning anomaly detection workloads | Extremely High / GPU | High (Outside JVM Heap) | Moderate fast local disk |

---

## 6. Step-by-Step Production Implementation Guide

This section covers deploying a secure 3-Node Elastic Cluster on Enterprise Linux (RHEL 9 / Rocky Linux 9).

### Step 1: Kernel Subsystem & Operating System Optimization
Run these commands on all nodes to prevent memory paging failures and file descriptor exhaustion under load.

```bash
# 1. Disable Swap System-Wide
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# 2. Configure Kernel Parameters for Virtual Memory & File Descriptors
sudo tee /etc/sysctl.d/99-elasticsearch.conf <<'EOF'
# Allow Lucene to use mmapfs without running out of memory maps
vm.max_map_count=262144
# Disable swap space usage unless absolutely required
vm.swappiness=1
# Adjust maximum open file descriptors for the OS
fs.file-max=2097152
# Increase network socket listen queue depth
net.core.somaxconn=1024
EOF

sudo sysctl --system

# 3. Increase User Resource Limits
sudo tee /etc/security/limits.d/99-elasticsearch.conf <<'EOF'
elasticsearch soft nofile 65535
elasticsearch hard nofile 65535
elasticsearch soft nproc 4096
elasticsearch hard nproc 4096
elasticsearch soft memlock unlimited
elasticsearch hard memlock unlimited
EOF
```

### Step 2: Infrastructure Public Key Infrastructure (PKI) Certificate Generation
Generate Transport Layer Security (TLS) certificates for intra-cluster transport (Port 9300) and client-to-cluster HTTP communications (Port 9200).

```bash
# Execute on administrative machine with Elastic binaries installed
/usr/share/elasticsearch/bin/elasticsearch-certutil ca \
  --out /tmp/ca.p12 \
  --pass "" \
  --silent

# Generate Node Certificate Bundle incorporating Subject Alternative Names (SAN)
/usr/share/elasticsearch/bin/elasticsearch-certutil cert \
  --ca /tmp/ca.p12 \
  --ca-pass "" \
  --out /tmp/elastic-certificates.p12 \
  --pass "" \
  --dns node1.prod.internal,node2.prod.internal,node3.prod.internal \
  --ip 10.0.10.11,10.0.10.12,10.0.10.13 \
  --silent

# Distribute node certificate bundle to secure system directories
sudo mkdir -p /etc/elasticsearch/certs
sudo mv /tmp/elastic-certificates.p12 /etc/elasticsearch/certs/
sudo chown -R root:elasticsearch /etc/elasticsearch/certs
sudo chmod 750 /etc/elasticsearch/certs
sudo chmod 640 /etc/elasticsearch/certs/elastic-certificates.p12
```

### Step 3: JVM Environment Configuration
Configure heap allocation using the JVM options file (`/etc/elasticsearch/jvm.options.d/heap.options`). Ensure JVM Heap size does not exceed 32 GB to maintain Compressed Ordinary Object Pointers (Compressed OOPs).

```properties
# /etc/elasticsearch/jvm.options.d/heap.options
-Xms31g
-Xmx31g

# Use G1 Garbage Collector (Standard for modern JVM versions > 11)
-XX:+UseG1GC
-XX:InitiatingHeapOccupancyPercent=45
-XX:G1ReservePercent=15
```

### Step 4: Secure Production `elasticsearch.yml` Node Deployment
Below is a fully hardened, production-grade configuration for a combined Master/Data node (`node1.prod.internal`).

```yaml
# ======================== Cluster & Node Identity ========================
cluster.name: prod-telemetry-cluster
node.name: node1.prod.internal
node.roles: ["master", "data_hot", "ingest"]

# ================================= Paths =================================
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# ================================= Memory ================================
bootstrap.memory_lock: true

# ================================= Network ===============================
network.host: 10.0.10.11
http.port: 9200
transport.port: 9300

# ============================== Discovery ================================
discovery.seed_hosts:
  - "10.0.10.11:9300"
  - "10.0.10.12:9300"
  - "10.0.10.13:9300"
cluster.initial_master_nodes:
  - "node1.prod.internal"
  - "node2.prod.internal"
  - "node3.prod.internal"

# ================= Security & TLS Configuration (xpack) ==================
xpack.security.enabled: true
xpack.security.enrollment.enabled: false

# Transport Layer TLS (Node-to-Node communication on Port 9300)
xpack.security.transport.ssl.enabled: true
xpack.security.transport.ssl.verification_mode: certificate
xpack.security.transport.ssl.keystore.path: certs/elastic-certificates.p12
xpack.security.transport.ssl.truststore.path: certs/elastic-certificates.p12

# HTTP Layer TLS (Client-to-Node communication on Port 9200)
xpack.security.http.ssl.enabled: true
xpack.security.http.ssl.keystore.path: certs/elastic-certificates.p12
xpack.security.http.ssl.truststore.path: certs/elastic-certificates.p12

# ====================== Circuit Breakers & Safeguards ====================
indices.breaker.total.use_real_memory: true
indices.breaker.total.limit: 95%
indices.breaker.request.limit: 60%
indices.breaker.fielddata.limit: 40%

# Disk Watermarks
cluster.routing.allocation.disk.watermark.low: 85%
cluster.routing.allocation.disk.watermark.high: 90%
cluster.routing.allocation.disk.watermark.flood_stage: 95%
```

### Step 5: Bootstrapping Service & Internal Credentials
Start the node and set up built-in system authentication credentials.

```bash
# Enable system service and initialize bootstrap
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl start elasticsearch.service

# Auto-generate secure randomized passwords for native authentication realms
/usr/share/elasticsearch/bin/elasticsearch-setup-passwords auto --batch \
  -u "https://10.0.10.11:9200" --cacert /etc/elasticsearch/certs/elastic-certificates.p12
```

---

## 7. Standard CLI Commands with Deep Technical Explanations

### 1. Diagnostic Analysis of Unassigned Shards
Examines why a primary or replica shard is unassigned and cannot be allocated.

```bash
curl --cacert /etc/elasticsearch/certs/elastic-certificates.p12 \
  -u elastic:YourStrongPassword \
  -X GET "https://10.0.10.11:9200/_cluster/allocation/explain?pretty" \
  -H 'Content-Type: application/json' \
  -d '{
    "index": "logs-syslog-prod-2026.03.28",
    "shard": 0,
    "primary": false
  }'
```
* **Technical Explanation of Output Attributes**:
  * `allocate_explanation`: Explains why the allocation deciders approved or blocked shard assignment.
  * `deciders`: Lists individual allocation deciders. For example, `SameShardAllocationDecider` prevents primary and replica shards from residing on the same node, while `DiskThresholdDecider` blocks allocation if target nodes exceed their disk high watermark limit.

### 2. Zero-Downtime Index Reindexing Execution
Asynchronously transfers documents between indices (for example, when updating mapping types or changing shard counts).

```bash
curl --cacert /etc/elasticsearch/certs/elastic-certificates.p12 \
  -u elastic:YourStrongPassword \
  -X POST "https://10.0.10.11:9200/_reindex?wait_for_completion=false&requests_per_second=5000" \
  -H 'Content-Type: application/json' \
  -d '{
    "source": {
      "index": "payment-audit-v1",
      "size": 2000
    },
    "dest": {
      "index": "payment-audit-v2",
      "op_type": "create"
    }
  }'
```
* **Flag & Parameters Breakdown**:
  * `wait_for_completion=false`: Prevents HTTP connection timeout by executing the task asynchronously in the background and returning a Task ID.
  * `requests_per_second=5000`: Throttles reindex operations to avoid overwhelming target node write queues or driving high JVM memory usage during data copy operations.
  * `size: 2000`: Defines the batch document count per internal scroll request. Increasing batch size improves throughput but requires more JVM heap space per read block.

### 3. Evicting Inverted Index Fielddata Cache
Instantly releases JVM heap space consumed by memory-heavy fielddata structures (generated when executing sorting or aggregations on unmapped `text` fields).

```bash
curl --cacert /etc/elasticsearch/certs/elastic-certificates.p12 \
  -u elastic:YourStrongPassword \
  -X POST "https://10.0.10.11:9200/_cache/clear?fielddata=true"
```
* **Technical Impact**: Flushing fielddata releases allocated heap memory back to the JVM immediately. However, pending or subsequent aggregations on `text` fields will experience temporary latency spikes while fielddata is re-computed.

---

## 8. Production Configuration Examples

### Production Logstash Pipeline (`logstash.conf`)
This production pipeline reads from Apache Kafka, parses structured fields using Grok, drops unauthorized debug lines, sanitizes customer PII, and outputs data using an index routing alias.

```ruby
input {
  kafka {
    bootstrap_servers => "10.0.20.10:9092,10.0.20.11:9092,10.0.20.12:9092"
    topics => ["app-logs-production"]
    group_id => "logstash-es-ingest-group"
    client_id => "ls-worker-node-01"
    codec => "json"
    consumer_threads => 8
    auto_offset_reset => "latest"
    enable_auto_commit => "true"
    metadata_max_age_ms => 60000
  }
}

filter {
  # Drop raw debug messages to preserve cluster storage
  if [log][level] == "DEBUG" {
    drop { }
  }

  # Parse structured Syslog pattern strings
  grok {
    match => { "message" => "%{TIMESTAMP_ISO8601:log_timestamp} %{LOGLEVEL:log_level} \[%{DATA:service_name}\] %{GREEDYDATA:log_payload}" }
    overwrite => [ "message" ]
  }

  # Convert extracted raw text string into a native Elastic Date type
  date {
    match => [ "log_timestamp", "ISO8601" ]
    target => "@timestamp"
    remove_field => [ "log_timestamp" ]
  }

  # Hash personally identifiable data (PII) using SHA-256
  fingerprint {
    source => ["customer_email"]
    target => "customer_email_hashed"
    method => "SHA256"
    key => "ENTERPRISE_SALT_KEY_PROD"
    remove_field => ["customer_email"]
  }
}

output {
  elasticsearch {
    hosts => ["https://10.0.10.11:9200", "https://10.0.10.12:9200"]
    ssl_enabled => true
    ssl_certificate_authorities => ["/etc/logstash/certs/ca.crt"]
    user => "logstash_internal_writer"
    password => "ExtremelySecureLogstashPassword99!"
    
    # Direct routing into an elastic Data Stream
    action => "create"
    data_stream => true
    data_stream_type => "logs"
    data_stream_dataset => "ecommerce"
    data_stream_namespace => "production"

    # Ingestion optimization
    workers => 4
    bulk_max_size => 1500
  }
}
```

### Custom Role Definition with Document-Level Security (DLS) & Field-Level Security (FLS)
This API request creates a security role that restricts users to viewing log entries marked for their specific department (`finance`), while redacting the raw `payload_unencrypted` string field.

```json
POST /_security/role/finance_restricted_auditor
{
  "cluster": ["monitor"],
  "indices": [
    {
      "names": [ "logs-ecommerce-production-*" ],
      "privileges": [ "read", "view_metadata" ],
      "field_security": {
        "except": [ "payload_unencrypted", "internal_ip_address" ]
      },
      "query": {
        "term": {
          "department.keyword": "finance"
        }
      }
    }
  ]
}
```

---

## 9. Security Considerations & Hardening Best Practices

```
                                Zero-Trust Access Pipeline
                                
  +------------------+         +---------------------+         +----------------------+
  | External Client  |  mTLS   |  HTTP Layer (9200)  |  RBAC   | Document & Field     |
  | (Kibana / API)   | ------> |  Certificate Check  | ------> | Security Evaluation  |
  +------------------+         +---------------------+         +----------------------+
                                                                          |
                                                                          v
  +------------------+         +---------------------+         +----------------------+
  | Target Data Node | <------ | Node-to-Node (9300) | <------ | Query Engine Executed|
  | Local Storage    |  mTLS   |  Certificate Check  |  DLS    | Filtering Applied    |
  +------------------+         +---------------------+         +----------------------+
```

### Encryption Architecture (In-Transit & At-Rest)
* **Node Transport Security (Port 9300)**: Configure Mutual TLS (mTLS) across all node-to-node channels. Set `xpack.security.transport.ssl.verification_mode: full` to validate hostnames against Subject Alternative Names (SANs) in certificates. This prevents untrusted hosts from joining the cluster.
* **Storage At-Rest Encryption**: Use LUKS-encrypted block storage backed by a Key Management Service (KMS). This ensures that extracted NVMe storage drives cannot be read offline.

### Granular Access Control Systems
* **Role-Based Access Control (RBAC)**: Assign roles based on the principle of least privilege. Do not use the superuser `elastic` account for daily automation scripts, Logstash outputs, or API monitoring connections.
* **Document-Level Security (DLS)**: Uses Lucene queries to filter which documents are returned to a user based on their role credentials.
* **Field-Level Security (FLS)**: Excludes specific sensitive object fields (such as credit card numbers or internal IP addresses) from search query responses.

### Compliance Auditing Setup
Enable security auditing logs to record failed authorization checks, illegal document access attempts, and configuration changes.

```yaml
# Add to elasticsearch.yml
xpack.security.audit.enabled: true
xpack.security.audit.logfile.events.include: "access_denied, access_granted, authentication_failed"
xpack.security.audit.logfile.events.ignore_filters.users: ["kibanasystem", "logstash_internal_writer"]
```

---

## 10. Observability & Monitoring Considerations

Monitoring cluster health requires watching core system and JVM metrics. If key thresholds are breached, take corrective action before a cluster failure occurs.

```
+-----------------------------------------------------------------------------------------+
|                                    CRITICAL METRICS                                     |
+------------------------------------+------------------+---------------------------------+
| Metric Name                        | Warning Threshold| Action Required                 |
+------------------------------------+------------------+---------------------------------+
| jvm.mem.pools.old.peak_used_percent| > 85%            | Scale nodes / Fix Aggregations  |
| thread_pool.write.rejected         | > 0 (Sustained)  | Adjust queue / Add Data Nodes   |
| cluster.status                     | RED              | Restore unassigned primary shard|
| disk.watermark.flood_stage         | > 95%            | Purge data / Expand Disk Volume |
+------------------------------------+------------------+---------------------------------+
```

### Key Prometheus Metrics Matrix

| Metric Key Name | Exporter Name / Path | Target Safe Threshold | Critical Alert Remediation |
| :--- | :--- | :--- | :--- |
| `elasticsearch_jvm_memory_used_bytes` | `jvm.mem.heap_used_percent` | `< 75%` | Flush fielddata caches; reduce `search.max_buckets` values. |
| `elasticsearch_threadpool_rejected_count` | `thread_pool.write.rejected` | `0` | Ingestion pipeline backpressure; scale hot data node instance count. |
| `elasticsearch_cluster_status` | `cluster.health.status` | `Green (1)` | **Yellow**: Replicate shards. **Red**: Recover unassigned primary shard immediately. |
| `elasticsearch_gc_collection_time_seconds`| `jvm.gc.collectors.old.time` | `< 200ms/min` | Inspect G1GC logs; tune high allocation rates or query page sizes. |
| `elasticsearch_filesystem_data_free_bytes`| `fs.summary.available_bytes` | `> 15% Free` | Trigger ILM tier migration; run segment force-merging. |

### Diagnostic Alert Policy Example (Prometheus Alertmanager Rule)
```yaml
groups:
  - name: elasticsearch_cluster_alerts
    rules:
      - alert: ElasticsearchHighWriteRejections
        expr: increase(elasticsearch_threadpool_rejected_count{threadpool="write"}[5m]) > 50
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Elasticsearch node {{ $labels.instance }} is rejecting indexing writes"
          description: "Write threadpool is saturated. Ingestion pipelines are experiencing backpressure."

      - alert: ElasticsearchOldGenGCHeapSaturation
        expr: (elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"}) * 100 > 88
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Elasticsearch node {{ $labels.instance }} JVM Heap > 88%"
          description: "Node experiencing JVM heap saturation. Risk of out-of-memory failure."
```

---

## 11. Common Troubleshooting Scenarios with RCA Steps

### Scenario 1: Cluster Status is RED Due to Unassigned Primary Shards

#### Root Cause Analysis (RCA) Pipeline Flow:
```
Cluster State Red -> Identify Missing Shards -> Check Node Connectivity 
   -> Check Disk Space -> Run Allocation Explain -> Execute Direct Allocation / Restore
```

1. **Step 1: Locate the specific unassigned primary shards.**
   ```bash
   curl -s -k -u elastic:Password "https://localhost:9200/_cat/shards?v=true" | grep UNASSIGNED
   ```
2. **Step 2: Inspect the cluster allocation deciders for failure root causes.**
   ```bash
   curl -s -k -u elastic:Password "https://localhost:9200/_cluster/allocation/explain?pretty"
   ```
   *Common Root Causes*: Nodes containing the shard were removed from the cluster, or local disk space exceeded the `cluster.routing.allocation.disk.watermark.flood_stage` threshold (95%), causing Elasticsearch to lock the cluster in read-only mode.
3. **Step 3: Clear the read-only block after freeing disk space.**
   ```bash
   curl -s -k -u elastic:Password -X PUT "https://localhost:9200/_all/_settings" \
     -H 'Content-Type: application/json' -d '{ "index.blocks.read_only_allow_delete": null }'
   ```
4. **Step 4: Force allocate the primary shard if the original data node is lost permanently.** *Warning: This creates an empty primary shard and results in data loss for that shard.*
   ```bash
   curl -s -k -u elastic:Password -X POST "https://localhost:9200/_cluster/reroute" \
     -H 'Content-Type: application/json' -d '{
       "commands": [
         {
           "allocate_empty_primary": {
             "index": "syslog-production-2026.03.01",
             "shard": 0,
             "node": "node2.prod.internal",
             "accept_data_loss": true
           }
         }
       ]
     }'
   ```

---

### Scenario 2: High Write Rejections (`thread_pool.write.rejected` Spikes)

#### Root Cause Analysis Pipeline:
1. Check CPU load and IOPS status on hot data nodes using `iostat -xz 1` or `top`. High disk I/O latency prevents worker threads from completing write tasks before queue capacities fill up.
2. Determine current threadpool usage across nodes:
   ```bash
   curl -s -k -u elastic:Password "https://localhost:9200/_cat/thread_pool/write?v=true&h=host,active,queue,rejected"
   ```
3. If `queue` is sitting at the maximum capacity (e.g., 1024), write requests will be rejected with HTTP Status Code `429 Too Many Requests`.
4. **Mitigation**:
   * Temporarily increase refresh intervals on bulk ingestion indices from `1s` to `30s` to reduce segment creation overhead:
     ```bash
     curl -X PUT "https://localhost:9200/my-data-stream/_settings" -H 'Content-Type: application/json' -d '{"index.refresh_interval": "30s"}'
     ```
   * Scale out the ingestion layer by adding more `data_hot` nodes, or split write workloads by re-sharding indices to increase overall primary target availability.

---

## 12. Common Mistakes and How to Avoid Them

### 1. Assigning JVM Heap Sizes Greater Than 32 GB
* **Anti-Pattern**: Allocating 48 GB of RAM to JVM heap on a node with 64 GB of available system memory.
* **Why It Breaks Performance**: The JVM uses Compressed Ordinary Object Pointers (Compressed OOPs) when heap sizes remain under approximately ~31.5 GB. Compressed OOPs store memory pointers as 32-bit offsets instead of full 64-bit addresses. Exceeding this threshold forces the JVM to switch to 64-bit pointers, consuming significantly more memory per object and often reducing net usable heap space.
* **Production Rule**: Set `-Xms` and `-Xmx` to no more than `30g` or `31g`. Leave the remaining 50%+ of system memory available for Lucene filesystem caching.

### 2. Over-Sharding Cluster Inventories
* **Anti-Pattern**: Creating daily indices with 10 primary shards for log sources ingesting only 500 MB per day.
* **Why It Breaks Performance**: Every shard requires dedicated JVM heap memory to track segment metadata and field definitions. Tens of thousands of small shards can exhaust node heap memory and degrade cluster state propagation, even when idle.
* **Production Rule**: Maintain individual shard sizes between **20 GB and 50 GB** for log search workloads. Aim to keep total cluster shards under 1,000 per 30 GB heap allocation.

### 3. Aggregating Directly on Unmapped Dynamic `text` Fields
* **Anti-Pattern**: Querying aggregations or sorting operations directly on fields defined as `text` without enabling sub-field keywords (`field.keyword`).
* **Why It Breaks Performance**: Aggregating on `text` fields requires loading string data into heap memory as `fielddata`. Unlike `keyword` fields (which use disk-backed `doc_values`), `fielddata` structures consume large amounts of heap space and can quickly trigger circuit breakers.
* **Production Rule**: Always use `keyword` sub-fields for aggregations, sorting, and exact match filtering. Disable `fielddata` on standard `text` fields.

---

## 13. Enterprise-Level Recommendations

### Lucene Segment & Translog Tuning Guidelines
* **Translog Flush Frequency**: During bulk data ingestion, set `index.translog.durability` to `async`. This flushes the translog to disk in background intervals rather than on every individual write request, improving index write throughput.
  ```json
  PUT /my-index-pattern/_settings
  {
    "index.translog.durability": "async",
    "index.translog.sync_interval": "15s"
  }
  ```
* **Lucene Segment Force-Merging**: When an Index Lifecycle Management (ILM) policy moves an index from the Hot tier to the Warm tier, execute a force-merge to reduce the index to a single Lucene segment (`max_num_segments=1`). This reclaims deleted document space, compresses indices on disk, and improves search execution speeds.

```bash
curl -s -k -u elastic:Password -X POST "https://localhost:9200/logs-prod-2026.02.01/_forcemerge?max_num_segments=1"
```

### OS Kernel Memory Mapping Parameters
Ensure `vm.max_map_count` is configured correctly on the underlying Linux host OS before starting Elasticsearch. Lucene uses memory-mapped files (`mmapfs`) to map index files directly into process address space for fast read access. If `vm.max_map_count` is set too low (e.g., the default OS limit of `65530`), Elasticsearch will run out of memory map allocations and crash under high query loads.

---

## 14. Advanced Concepts

### Index Lifecycle Management (ILM) Multi-Tier Strategy

```
  +-----------------------------------------------------------------------------------+
  |                                 HOT TIER (0-7 Days)                               |
  |  * High Storage I/O (NVMe SSD)                                                    |
  |  * Handles high write loads & active real-time queries                            |
  |  * Rollover trigger: Index size reaches 50 GB OR age reaches 7 days               |
  +-----------------------------------------------------------------------------------+
                                            |
                                            v
  +-----------------------------------------------------------------------------------+
  |                                WARM TIER (8-30 Days)                              |
  |  * Standard Storage I/O (Attached SSD / HDD)                                      |
  |  * Read-only workloads, zero active write operations                              |
  |  * Index optimized: Force-merged to 1 segment, replicas reduced to 1              |
  +-----------------------------------------------------------------------------------+
                                            |
                                            v
  +-----------------------------------------------------------------------------------+
  |                               COLD TIER (31-90 Days)                              |
  |  * Lower-cost storage arrays                                                      |
  |  * Fully read-only historical queries                                             |
  |  * Optional: Fully mounted searchable snapshot                                    |
  +-----------------------------------------------------------------------------------+
                                            |
                                            v
  +-----------------------------------------------------------------------------------+
  |                               FROZEN TIER (91-365 Days)                           |
  |  * Backed by Object Storage (AWS S3, GCP Cloud Storage)                           |
  |  * Local nodes cache only minimal index metadata                                  |
  |  * Queries fetch required data blocks on-demand from object storage               |
  +-----------------------------------------------------------------------------------+
                                            |
                                            v
  +-----------------------------------------------------------------------------------+
  |                                   DELETE PHASE                                    |
  |  * Expired indices safely pruned from storage                                     |
  +-----------------------------------------------------------------------------------+
```

#### Production ILM Policy Declaration Payload
```json
PUT /_ilm/policy/enterprise_telemetry_lifecycle_policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_primary_shard_size": "45gb",
            "max_age": "7d"
          },
          "set_priority": { "priority": 100 }
        }
      },
      "warm": {
        "min_age": "0d",
        "actions": {
          "forcemerge": { "max_num_segments": 1 },
          "allocate": { "number_of_replicas": 1 },
          "set_priority": { "priority": 50 }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "readonly": {},
          "set_priority": { "priority": 0 }
        }
      },
      "frozen": {
        "min_age": "90d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "s3_backup_repository"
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

### Searchable Snapshots Mechanics
Searchable Snapshots decouple storage from compute by allowing frozen tier nodes to query backed-up indices directly from object repositories (like AWS S3 or Google Cloud Storage).
* **Shared Mount Mode**: The data node caches minimal Lucene metadata and index structures on its local SSD. When search queries request un-cached index segments, the system streams those specific block segments from object storage on demand. This allows single-node footprint deployments to query petabytes of historical logs without storing the entire dataset on local drives.

---

## 15. Integration with Other DevOps Tools

### Elastic Cloud on Kubernetes (ECK) Operator Deployment Definition
The following Manifest illustrates deploying a production-hardened cluster using the official Kubernetes Custom Resource Definition (CRD).

```yaml
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: elastic-prod-cluster
  namespace: logging
spec:
  version: 8.12.0
  image: docker.elastic.co/elasticsearch/elasticsearch:8.12.0
  nodeSets:
  # Dedicated Master Tier
  - name: master-tier
    count: 3
    config:
      node.roles: ["master"]
      xpack.security.authc:
        anonymous:
          username: anonymous
          roles: []
          authz_exception: false
    podTemplate:
      spec:
        containers:
        - name: elasticsearch
          resources:
            requests:
              memory: 8Gi
              cpu: 2
            limits:
              memory: 8Gi
              cpu: 4
  # Dedicated Hot Storage Tier
  - name: hot-data-tier
    count: 6
    config:
      node.roles: ["data_hot", "data_content", "ingest"]
      indices.breaker.total.use_real_memory: true
    podTemplate:
      spec:
        affinity:
          podAntiAffinity:
            preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    elasticsearch.k8s.elastic.co/statefulset-name: elastic-prod-cluster-es-hot-data-tier
                topologyKey: kubernetes.io/hostname
        containers:
        - name: elasticsearch
          resources:
            requests:
              memory: 32Gi
              cpu: 8
            limits:
              memory: 32Gi
              cpu: 16
    volumeClaimTemplates:
    - metadata:
        name: elasticsearch-data
      spec:
        accessModes:
        - ReadWriteOnce
        resources:
          requests:
            storage: 1000Gi
        storageClassName: fast-nvme-sc
```

### Infrastructure Management with Terraform
```hcl
# Create AWS S3 Storage Bucket for Elasticsearch Searchable Snapshots
resource "aws_s3_bucket" "es_snapshot_bucket" {
  bucket        = "corp-elasticsearch-snapshots-prod"
  force_destroy = false
}

resource "aws_s3_bucket_server_side_encryption_configuration" "es_bucket_crypto" {
  bucket = aws_s3_bucket.es_snapshot_bucket.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

# Attach IAM Policy allowing EC2 Data Nodes access to object storage buckets
resource "aws_iam_policy" "es_s3_snapshot_policy" {
  name        = "ElasticsearchS3SnapshotAccessPolicy"
  description = "Allows Elasticsearch cold/frozen data tiers access to S3 object storage"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "s3:GetObject",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:ListBucket",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ]
        Effect   = "Allow"
        Resource = [
          aws_s3_bucket.es_snapshot_bucket.arn,
          "${aws_s3_bucket.es_snapshot_bucket.arn}/*"
        ]
      }
    ]
  })
}
```

---

## 16. Comparison Tables with Competing Enterprise Platforms

```
                     Storage Cost vs Search Capability Trade-off
                     
   High ^
        |                                        [Elasticsearch / OpenSearch]
        |                                         (Full-text Indexing, High Cost)
 SEARCH |
 CAPABILITY                                [ClickHouse]
        |                                  (Structured Analytics, Med Cost)
        |       [Grafana Loki]
        |       (Label Indexing, Low Cost)
    Low +--------------------------------------------------------------------->
        Low                                                              High
                                   STORAGE EFFICIENCY / COST SAVINGS
```

| Metric / Dimension | Elasticsearch (v8.x) | OpenSearch (v2.x) | ClickHouse | Grafana Loki | Datadog SaaS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Architecture** | Java/Lucene Sharded Index Engine | Java/Lucene Sharded Index Engine | Column-oriented DBMS (C++) | Chunk Store with Label Indexing (Go) | Closed SaaS Multi-tenant Infrastructure |
| **Ingestion Latency** | Low (~1 second refresh rate) | Low (~1 second refresh rate) | Ultra Low (Real-time stream/batch) | Low (Stream ingest backplane) | Near Real-time (SaaS API) |
| **Full-Text Search Capabilities** | Industry Gold Standard (Rich Query DSL) | Rich Lucene-based Query Support | Limited (Requires String pattern functions) | Low (Regex matching on unindexed payloads) | Advanced Full-Text Indexing |
| **Storage Footprint & Cost** | High (mitigated by Frozen snapshots) | High (mitigated by Remote Store) | Extremely Compressed (3-5x smaller than ELK) | Extremely Low (Stores compressed raw chunks) | Enterprise SaaS Ingestion pricing |
| **Aggregation Performance**| Very High (via Doc Values) | Very High (via Doc Values) | Exceptionally Fast (Peta-scale SQL processing) | Moderate (Calculated dynamically at query execution) | Fast (Pre-computed Metrics) |
| **Ideal Target Use Cases** | SOC SIEM, APM, Full-Text Search, Analytics | Cloud-Native Log Aggregation, Open-source SIEM | High-throughput Metric Analytics & Structured Log Aggregation | Low-cost Kubernetes Pod Logging | Fully-Managed Application Observability |

---

## 17. Visual Cheat Sheet

### Essential `elasticsearch.yml` Hardening Options
```yaml
# Memory Safeguards
bootstrap.memory_lock: true                  # Prevents memory swapping to disk
indices.breaker.total.use_real_memory: true  # Enables real memory usage circuit breaker
indices.breaker.total.limit: 95%             # Aborts high-memory allocations before JVM crashes

# Security Guardrails
xpack.security.enabled: true                 # Enables RBAC, DLS, FLS, and API security
xpack.security.transport.ssl.enabled: true   # Enables TLS encryption on transport port 9300
xpack.security.transport.ssl.verification_mode: certificate # Enforces certificate authority checks
```

### Critical Terminal Operational Diagnostic Commands
```bash
# Check overall cluster health status
curl -k -u user:pass https://localhost:9200/_cluster/health?pretty

# List all index shard states across cluster nodes
curl -k -u user:pass "https://localhost:9200/_cat/shards?v=true"

# Check node role allocations and JVM memory usage
curl -k -u user:pass "https://localhost:9200/_cat/nodes?v=true&h=name,role,heap.percent,ram.percent,cpu"

# Diagnose unassigned shard allocation failures
curl -k -u user:pass -X GET "https://localhost:9200/_cluster/allocation/explain?pretty"

# Cancel running long-lived tasks causing node CPU pressure
curl -k -u user:pass -X POST "https://localhost:9200/_tasks/TASK_ID:_cancel"
```

---

## 18. Comprehensive Final Learning Summary

Operating enterprise Elasticsearch clusters efficiently requires balancing performance tuning, data tiering, and system security:

1. **Memory Topology Safeguards**: Keep maximum JVM Heap sizes bounded to **`< 32 GB`** to ensure the JVM uses Compressed Ordinary Object Pointers (Compressed OOPs). Allocate remaining system RAM to the host filesystem cache to support fast Lucene operations.
2. **Workload Separation via Dedicated Node Roles**: Isolate `master`, `ingest`, `coordinating`, and `data` node roles to prevent resource contention. Heavy analytical queries or write spikes should not destabilize cluster coordination.
3. **Data Tiering via Index Lifecycle Management**: Use ILM policies to move data through Hot, Warm, Cold, and Frozen storage tiers. Storing historical logs in object storage using searchable snapshots maintains searchability while significantly reducing operational storage costs.
4. **Zero-Trust Enterprise Security**: Secure intra-cluster transport communications with mTLS (port 9300) and restrict HTTP client endpoints (port 9200). Use RBAC, Document-Level Security (DLS), and Field-Level Security (FLS) to isolate sensitive fields and maintain multi-tenant data privacy.

### Q21. How do you design an enterprise Data Tiering and Index Lifecycle Management (ILM) strategy for petabyte-scale Elasticsearch clusters using Searchable Snapshots?

**Detailed Answer**:
Designing a petabyte-scale data tiering strategy requires balancing ingest throughput, query latency, hardware cost, and retention policies. Elasticsearch implements architecture tiering via node roles (`data_hot`, `data_warm`, `data_cold`, `data_frozen`, `data_content`) combined with Index Lifecycle Management (ILM).

1. **Hot Tier (`data_hot`)**: Tailored for write performance and recent log searching. Uses NVMe/SSD storage. Shards are actively written to and queried. Refresh intervals are tuned (e.g., 30s), and primary shards equal the number of ingest threads or dedicated nodes.
2. **Warm Tier (`data_warm`)**: Data is read-only or infrequently updated. Indices are rolled over, shrinked to fewer primary shards, and force-merged to 1 segment to optimize Lucene read efficiency. Storage transitions to high-density SSDs or HDD arrays.
3. **Cold Tier (`data_cold`)**: Data is queried infrequently. Read-only indices are backed up to cheap object storage (AWS S3, GCP GCS) as **Fully Mounted Searchable Snapshots**. Local disk acts only as a cache for metadata and index headers, reducing compute and local storage costs by up to 50%.
4. **Frozen Tier (`data_frozen`)**: Data is retained strictly for compliance or historical audits. Uses **Partially Mounted Searchable Snapshots** directly querying object storage. Local storage is purely a minimal transient cache for active query pages. Direct search overhead increases latency, but storage costs plummet by up to 90%.

ILM automates transitions through these phases using phase actions (`rollover`, `shrink`, `forcemerge`, `read_only`, `allocate`, `searchable_snapshot`, `delete`).

**Production Scenario / Practical Example**:
An enterprise processing 20 TB of security logs per day configures an ILM policy targeting 90-day retention.

```json
PUT _ilm/policy/security_logs_ilm_policy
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
        "min_age": "1d",
        "actions": {
          "shrink": { "number_of_shards": 1 },
          "forcemerge": { "max_num_segments": 1 },
          "set_priority": { "priority": 50 }
        }
      },
      "cold": {
        "min_age": "7d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "s3_cold_repository",
            "force_merge_index": true
          },
          "set_priority": { "priority": 25 }
        }
      },
      "frozen": {
        "min_age": "30d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "s3_frozen_repository"
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

---

### Q22. How does the JVM Heap and Memory Management work in Elasticsearch, and what are the trade-offs of the 32 GB Heap limit?

**Detailed Answer**:
Elasticsearch runs on Java and relies heavily on both the **JVM Heap** and the **OS Page Cache** (off-heap memory). Understanding the memory split is vital for cluster stability:

1. **JVM Heap**: Used for internal data structures, cluster state, in-memory inverted index structures, fielddata (if enabled), query caches, and active request thread execution. 
2. **OS Page Cache (Off-Heap)**: Stores Lucene segment files, terms dictionary, doc values, and inverted index files. Lucene relies on the operating system kernel caching files in RAM to achieve near-instant disk I/O.

**The 32 GB Heap Boundary (Compressed OOPs)**:
In 64-bit JVMs, object pointers (Ordinary Object Pointers or OOPs) require 64 bits of memory. Java uses *Compressed OOPs* to encode 64-bit pointers into 32-bit offsets by aligning objects on 8-byte boundaries. This allows the JVM to address up to ~$31.7\text{ GB}$ of RAM using 32-bit pointers. 
If heap size exceeds this threshold (~31-32 GB depending on JDK build), JVM disables Compressed OOPs, switching to full 64-bit pointers. This instantly wastes 40-50% of heap capacity on pointer overhead, resulting in *less usable memory* at 33 GB than at 31 GB.

**Garbage Collection Tuning (G1GC vs ZGC)**:
- **G1GC**: Standard default. High throughput, but garbage collection pauses can scale with heap size. Important parameters: `-XX:InitiatingHeapOccupancyPercent=45` and `-XX:G1ReservePercent=15`.
- **ZGC / Generational ZGC**: Ultra-low latency GC introduced in modern JDKs. Keeps pause times under 1 millisecond regardless of heap size, making it ideal for massive off-heap/on-heap nodes, though it adds roughly 2-5% CPU execution overhead.

Rule of thumb: Allocate **50% of system RAM to JVM Heap (max ~31 GB)** and leave **50% for OS Page Cache**.

**Production Scenario / Practical Example**:
On a dedicated 64 GB RAM instance, set heap bounds explicitly in `/etc/elasticsearch/jvm.options.d/heap.options`:

```ini
-Xms31g
-Xmx31g
-XX:+UseG1GC
-XX:InitiatingHeapOccupancyPercent=45
-XX:G1ReservePercent=15
```

Verify Compressed OOPs are enabled after startup:

```bash
curl -X GET "localhost:9200/_nodes/stats/jvm?pretty" | grep "using_compressed_ordinary_object_pointers"
# Output must be: "using_compressed_ordinary_object_pointers": "true"
```

---

### Q23. What are the operational differences between `_source`, `stored_fields`, `doc_values`, and `fielddata`?

**Detailed Answer**:
Elasticsearch uses distinct storage mechanisms tailored for specific operations (full-text search, sorting, aggregations, document retrieval).

| Feature | Storage Location | Data Format | Primary Purpose | Memory Impact |
| :--- | :--- | :--- | :--- | :--- |
| **`_source`** | Lucene Stored Field | Original raw JSON blob | Document retrieval, reindexing, ILM operations. | Disk space overhead; zero heap overhead during search. |
| **`stored_fields`** | Lucene Stored Fields | Individual fields written explicitly | Quick retrieval of single fields without parsing entire raw JSON. | Minimal disk impact; zero heap impact. |
| **`doc_values`** | On-Disk Columnar Store | Column-oriented structure built at index time | Aggregations, sorting, and scripting on non-text fields. | Kept off-heap; mapped directly via OS Page Cache. High I/O performance. |
| **`fielddata`** | In-Heap Data Structure | Uninverted text field data built dynamically at query time | Aggregations and sorting on Analyzed `text` fields. | **Extremely dangerous**. Loads entire field dictionary into JVM Heap; causes OutOfMemory (OOM). |

**Architectural Recommendation**:
Keep `doc_values` enabled by default (enabled for all fields except `text`). Disable `_source` only when storage is heavily constrained and reindexing capabilities are not required. Never enable `fielddata` on analyzed `text` fields; use multi-fields with `keyword` mapping instead.

**Production Scenario / Practical Example**:
An enterprise logging schema optimization for high-cardinality fields:

```json
PUT /logs-app-v1
{
  "mappings": {
    "properties": {
      "message": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "user_id": {
        "type": "keyword",
        "doc_values": true
      },
      "payload_debug": {
        "type": "text",
        "index": false,
        "doc_values": false
      }
    }
  }
}
```

---

### Q24. How do you construct an optimal shard sizing strategy, and how do you resolve severe over-sharding in a cluster?

**Detailed Answer**:
Over-sharding occurs when a cluster contains thousands of small shards (< 10 GB). Each shard is a separate Lucene index requiring heap memory to store file handle descriptors, terms dictionaries, and field mappings in memory. 

**Shard Sizing Golden Rules**:
1. **Target Shard Size**: 
   - Time-series / Logging data: **30 GB to 50 GB per shard**.
   - Search-heavy application data: **10 GB to 30 GB per shard**.
2. **Shard to Heap Ratio**: Keep total shards under **20 shards per GB of JVM Heap**. (A 30 GB heap cluster node should host maximum ~600 total shards including primaries and replicas).
3. **Primary Shard Allocation**: Math heuristic: `Primary Shards = Daily Data Volume / 40GB`.

**Mitigating Over-Sharding**:
1. **Shrink API**: Reduces primary shards of existing read-only indices.
2. **ILM Rollover**: Transition from time-based indices (`logs-2026.03.30`) to size-based rollover conditions (`max_primary_shard_size: 50gb`).
3. **Reindex into Datastreams**: Consolidate small indices into unified daily/weekly datastreams.

**Production Scenario / Practical Example**:
Executing a zero-downtime shrink operation on a over-sharded historical index `logs-2026-01` (currently 20 shards, total 10GB):

```bash
# Step 1: Force all shards onto a single node and make read-only
curl -X PUT "localhost:9200/logs-2026-01/_settings" -H 'Content-Type: application/json' -d '{
  "settings": {
    "index.routing.allocation.require._name": "node-1",
    "index.blocks.write": true
  }
}'

# Step 2: Shrink from 20 shards to 1 shard
curl -X POST "localhost:9200/logs-2026-01/_shrink/logs-2026-01-shrunk" -H 'Content-Type: application/json' -d '{
  "settings": {
    "index.number_of_shards": 1,
    "index.number_of_replicas": 1,
    "index.routing.allocation.require._name": null,
    "index.blocks.write": null
  }
}'
```

---

### Q25. How do you configure Logstash execution pipelines for maximum performance and handle backpressure using Persistent Queues (PQ)?

**Detailed Answer**:
Logstash pipeline performance hinges on its internal threading model:
`Input Plugins -> In-Memory / Persistent Queue -> Worker Threads (Filter & Output Plugins)`

**Worker Tuning Parameters**:
- `pipeline.workers`: Number of threads processing filter/output stages. Optimal value: Set equal to system CPU cores (`grep -c processor /proc/cpuinfo`).
- `pipeline.batch.size`: Max events a worker retrieves from queues per iteration. High volume logging benefits from `125` to `500`. (Higher values increase JVM heap consumption).
- `pipeline.batch.delay`: Max time (in ms) to wait for batch creation. Default `50ms`.

**Persistent Queues (PQ) and Backpressure**:
By default, Logstash uses memory-bounded queues. If Elasticsearch suffers from GC pauses or network degradation, upstream beats/inputs stop receiving events, or Logstash crashes losing in-flight events.
Persistent Queues protect against data loss by buffering events to disk:

1. **At-Least-Once Delivery**: Events are written and committed to disk before dynamic filter processing.
2. **Backpressure Buffering**: Acts as an absorbent buffer when Elasticsearch returns HTTP 429 (Too Many Requests) or network timeouts occurs.

**Production Scenario / Practical Example**:
Configuration inside `/etc/logstash/logstash.yml` for high-throughput enterprise nodes:

```yaml
pipeline.workers: 16
pipeline.batch.size: 250
pipeline.batch.delay: 50

queue.type: persisted
queue.max_bytes: 50gb
queue.drain: true
path.queue: /var/lib/logstash/queues
```

Monitoring backpressure metrics via API:

```bash
curl -X GET "localhost:9600/_node/stats/pipelines?pretty"
# Look for "events" -> "queue_push_duration_in_millis" spikes which indicates downstream backpressure.
```

---

### Q26. Explain Elasticsearch Search Performance Optimization using Filter Context, Query Context, Node Query Cache, and Request Cache.

**Detailed Answer**:
Optimizing search latency requires leveraging caching architectures and executing query clauses in the correct context.

1. **Query Context vs. Filter Context**:
   - **Query Context (`must`, `should`)**: Answers *"How well does the document match?"*. Calculates dynamic relevance score (`_score`) using BM25. Cannot be cached efficiently.
   - **Filter Context (`filter`, `must_not`)**: Answers *"Does the document match?"* (Yes/No boolean evaluation). Skips scoring algorithms. **Results are cached automatically in the Node Query Cache**.

2. **Node Query Cache (LRU Bitset Cache)**:
   - Caches non-scoring bitsets produced by filter contexts across Lucene segments.
   - Default allocation: `10%` of JVM heap.
   - Highly reusable for repeating queries (e.g., status codes, tenant IDs, date ranges).

3. **Shard Request Cache**:
   - Caches the full aggregation and hit result payload of local shard responses for queries with `size=0`.
   - Invalidated automatically as soon as any Lucene segment in the targeted index refreshes.

**Production Scenario / Practical Example**:
In an e-commerce platform processing millions of API calls, refactor an inefficient scoring query into a performance-optimized filter query.

*Poorly Performing Scoring Query*:
```json
GET /orders/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "status": "completed" } },
        { "range": { "created_at": { "gte": "2026-01-01" } } }
      ]
    }
  }
}
```

*Optimized Filtered and Cached Query*:
```json
GET /orders/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "status": "completed" } },
        { "range": { "created_at": { "gte": "2026-01-01" } } }
      ]
    }
  },
  "stats": ["user_dashboard_search"]
}
```

---

### Q27. What happens under the hood during the Elasticsearch Write Path, and how do you optimize it for high ingest workloads?

**Detailed Answer**:
When a client sends an index request (e.g., `POST /index/_doc`), the write path follows these sequential steps:

1. **Routing**: Node acting as coordinating node routes request to the target primary shard using formula: `shard = hash(routing_key) % number_of_primary_shards`.
2. **Indexing & Translog Writing**: Primary node processes the doc into:
   - **Index Buffer (Memory)**: Raw document parsed into Lucene structures.
   - **Translog (Transaction Log)**: Write-ahead append-only file written to disk to ensure durability across crashes.
3. **Refresh**: Index Buffer flushes to create a new Lucene segment in **OS Page Cache**. Once refreshed, data is searchable. (Default: Every 1s).
4. **Flush**: Translog reaches max size (`index.translog.flush_threshold_size`, default 512MB) or duration (30 mins). Lucene segments in OS Page Cache are committed (`fsync`) permanently to physical disk, and translog truncates.
5. **Replication**: Primary node forwards write parallelly to replica shards. Once replicas return confirmation, coordinating node responds to client.

```
Client -> Coordinating Node -> Primary Shard (Index Buffer + Translog)
                                    │
                                    ├──> Refresh (1s) ──> Lucene Segment (Page Cache) [Searchable]
                                    ├──> Flush (512MB) ─> fsync to Physical Disk [Persisted]
                                    └──> Replicas (Parallel Replication)
```

**Ingest Optimization Strategies**:
- Increase `refresh_interval` (e.g., `30s` or `-1` during bulk loads).
- Disable `translog` synchronous `fsync` (`index.translog.durability: async`).
- Tune Bulk Request Size (5-15MB payload, batch sizes 1000-5000 docs).
- Scale primary shards to equal total write nodes.

**Production Scenario / Practical Example**:
Tuning index settings for high ingest rates (e.g., log ingest pipeline handling 100k events/sec):

```json
PUT /logs-high-throughput/_settings
{
  "index": {
    "refresh_interval": "30s",
    "translog.durability": "async",
    "translog.sync_interval": "15s",
    "translog.flush_threshold_size": "1gb",
    "number_of_replicas": 0
  }
}
```
*(Re-enable replicas to 1 after bulk operations complete).*

---

### Q28. How do you implement Role-Based Access Control (RBAC), Document-Level Security (DLS), and Field-Level Security (FLS) in Elasticsearch?

**Detailed Answer**:
Enterprise multi-tenant clusters demand strict data isolation. Elasticsearch provides granular native security controls through Security APIs and configuration mapping.

1. **Role-Based Access Control (RBAC)**: Maps administrative or operational permissions at cluster-level and index-level.
2. **Document-Level Security (DLS)**: Limits documents returned to a user by executing an implicit internal query filter (e.g., limiting tenant users to docs matching their `tenant_id`).
3. **Field-Level Security (FLS)**: Grants or restricts access to specific JSON fields in indexed documents (e.g., hiding PII data like `ssn` or `credit_card` fields from analytical users).

**Production Scenario / Practical Example**:
Create a role for an external client analyst who is only authorized to view web traffic logs matching their own dynamic `tenant_id` ("acme_corp"), and restrict them from accessing private internal network telemetry metadata.

```bash
curl -X POST "localhost:9200/_security/role/tenant_acme_analyst" \
  -H 'Content-Type: application/json' -d '{
  "cluster": ["monitor"],
  "indices": [
    {
      "names": [ "web-logs-*" ],
      "privileges": [ "read", "view_index_metadata" ],
      "field_security": {
        "grant": [ "ip", "request_path", "http_status", "response_time" ],
        "except": [ "client_internal_payload", "server_private_ip" ]
      },
      "query": {
        "term": { "tenant_id": "acme_corp" }
      }
    }
  ]
}'
```

Assign role to user `john_doe`:

```bash
curl -X POST "localhost:9200/_security/user/john_doe" \
  -H 'Content-Type: application/json' -d '{
  "password" : "StrongPassword123!",
  "roles" : [ "tenant_acme_analyst" ],
  "full_name" : "John Doe",
  "email" : "jdoe@acme.com"
}'
```

---

### Q29. How do you implement End-to-End Encryption (mTLS) for Transport and HTTP layers across a multi-node Elasticsearch cluster?

**Detailed Answer**:
Securing Elasticsearch networks involves two separate communications layers:
1. **Transport Layer (Node-to-Node)**: Internal cluster protocol (Port 9300). Require mutual TLS (mTLS) to prevent rogue nodes from joining cluster state.
2. **HTTP Layer (Client-to-Node)**: REST API interactions (Port 9200). Secures REST calls via TLS.

**Implementation Steps**:
1. Generate an internal Certificate Authority (CA) using `elasticsearch-certutil`.
2. Issue Node Certificates with proper IP addresses and Subject Alternative Names (SAN).
3. Configure `elasticsearch.yml` for TLS verification on both ports.

**Production Scenario / Practical Example**:
Generating cluster certificates:

```bash
# 1. Create CA
./bin/elasticsearch-certutil ca --out /etc/elasticsearch/certs/ca.p12 --pass ""

# 2. Generate certificates for node-1
./bin/elasticsearch-certutil cert --ca /etc/elasticsearch/certs/ca.p12 \
  --name "node-1" \
  --dns "node-1.internal.net" \
  --ip "10.0.1.10" \
  --out /etc/elasticsearch/certs/node-1.p12 \
  --pass ""
```

Configure `/etc/elasticsearch/elasticsearch.yml`:

```yaml
# ------------------ Security Configuration ------------------
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
xpack.security.transport.ssl.verification_mode: certificate
xpack.security.transport.ssl.keystore.path: certs/node-1.p12
xpack.security.transport.ssl.truststore.path: certs/node-1.p12

xpack.security.http.ssl.enabled: true
xpack.security.http.ssl.keystore.path: certs/node-1.p12
xpack.security.http.ssl.truststore.path: certs/node-1.p12
```

---

### Q30. How do Cross-Cluster Search (CCS) and Cross-Cluster Replication (CCR) work, and how do you architect a Multi-Region Disaster Recovery model?

**Detailed Answer**:
Cross-Cluster features enable federated execution across independent Elasticsearch clusters.

- **Cross-Cluster Search (CCS)**: Allows a local cluster node to execute federated queries against remote clusters without replicating raw index data. Unifies multi-region logs into a single Kibana view.
- **Cross-Cluster Replication (CCR)**: Active-Passive cross-region streaming replication driven at the Lucene segment level. Replicas follow primary index changes asynchronously.

**Multi-Region DR Architecture (Active-Passive)**:
- **Primary Region (e.g., us-east-1)**: Handles 100% of incoming log/app write traffic.
- **Secondary Region (e.g., us-west-2)**: Standby cluster configured with CCR to replicate indices from Primary.
- **Traffic Failover**: Global load balancer (Route53/Cloudflare) diverts write/read endpoints to secondary region during primary outage.

```
               [ Global Load Balancer ]
                    │          │
         (Active)   │          │ (Failover)
                    ▼          ▼
             ┌──────────┐  CCR  ┌──────────┐
  Ingest ───>│ US-East-1├──────>│ US-West-2│
             │ (Leader) │      │ (Follower)│
             └──────────┘      └──────────┘
```

**Production Scenario / Practical Example**:
Configure remote cluster connection on Follower Cluster:

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.remote": {
      "primary_cluster": {
        "seeds": [ "10.100.1.10:9300", "10.100.1.11:9300" ]
      }
    }
  }
}
```

Initiate CCR on Follower Cluster:

```json
PUT /app-logs-2026-follower/_ccr/follow
{
  "remote_cluster": "primary_cluster",
  "leader_index": "app-logs-2026",
  "settings": {
    "index.number_of_replicas": 1
  }
}
```

---

### Q31. What are the CPU and performance trade-offs between Grok vs. Dissect filter plugins in Logstash, and how do you optimize string parsing?

**Detailed Answer**:
String parsing in ingestion pipelines can quickly consume high CPU load.

- **Grok Plugin**: Uses Regular Expressions (Oniguruma regex engine). Highly powerful, but regex evaluation cost scales exponentially with string length and complex backtracking patterns. A single un-anchored bad pattern can cause severe CPU saturation ("Catastrophic Backtracking").
- **Dissect Plugin**: Uses pure string splitting without regex. Performs rigid positional matching using delimiters (e.g., spaces, brackets). It runs up to **5x to 10x faster** than Grok with minimal CPU footprint.

**Optimization Heuristic**:
Always use `dissect` first for structured log lines (Syslog, Nginx access logs, Apache logs). Use `grok` *only* for conditional, unstructured string variations that dissect cannot handle. If using Grok, anchor all expressions using string start `^` and end `$` boundaries.

**Production Scenario / Practical Example**:
Benchmarking an Nginx log line parser.

*Inefficient Grok Implementation*:
```ruby
filter {
  grok {
    match => { "message" => "%{IPORHOST:client_ip} %{USER:ident} %{USER:auth} \[%{HTTPDATE:timestamp}\] \"%{WORD:verb} %{DATA:request} HTTP/%{NUMBER:httpversion}\" %{NUMBER:status} %{NUMBER:bytes}" }
  }
}
```

*High-Performance Dissect Refactoring*:
```ruby
filter {
  dissect {
    mapping => {
      "message" => '%{client_ip} %{ident} %{auth} [%{timestamp}] "%{verb} %{request} HTTP/%{httpversion}" %{status} %{bytes}'
    }
  }
  mutate {
    convert => {
      "status" => "integer"
      "bytes" => "integer"
    }
  }
}
```

---

### Q32. How does Filebeat handle backpressure, spooling, and zero data-loss guarantees when Elasticsearch/Logstash is unavailable?

**Detailed Answer**:
Filebeat ensures **At-Least-Once** log delivery using a combination of persistent state tracking, internal queuing, and explicit backpressure handling.

1. **State Tracking (Registrar File)**:
   - Filebeat stores file inodes, line offset pointers, and state flags in `/var/lib/filebeat/registry`.
   - Offsets are committed *only after* downstream endpoints (Logstash/Elasticsearch) acknowledge receipt (ACKs) of sent log batches.

2. **Internal Architecture Queuing**:
   - Harvesters read lines -> Send to Publisher -> Queued in **Memory Queue** or **Disk-Assisted Queue**.
   - If output endpoint returns HTTP 429, connection timeout, or 503 errors, Filebeat retries sending the current batch indefinitely, applying exponential backoff.

3. **Backpressure Propagation**:
   - When output pipeline stops acknowledging events, Filebeat's internal queue fills up completely.
   - Once queue is full, Harvesters pause reading physical log files.
   - Physical log files accumulate on host disk (acts as the ultimate fallback buffer), ensuring zero data loss as long as host log rotation doesn't purge unread files.

**Production Scenario / Practical Example**:
Production `/etc/filebeat/filebeat.yml` configured for high availability and local disk spooling during network partition events:

```yaml
filebeat.inputs:
- type: filestream
  id: application-logs
  paths:
    - /var/log/apps/*.log
  backoff.min: 1s
  backoff.max: 60s

queue.disk:
  path: "${path.data}/diskqueue"
  max_size: 10GB
  segment_size: 10MB

output.logstash:
  hosts: ["10.0.2.15:5044", "10.0.2.16:5044"]
  loadbalance: true
  worker: 4
  compression_level: 3
```

---

### Q33. How do you design multi-tenant isolation in Kibana using Spaces, SSO Integration (SAML/OIDC), and RBAC Role Mapping?

**Detailed Answer**:
Kibana Spaces isolate dashboards, index patterns, visualizations, alerts, and saved objects into logical boundaries. However, Kibana Spaces *do not enforce data-level security on their own*; they must be combined with Elasticsearch RBAC roles.

**Enterprise Architecture Design**:
1. **SSO Provider (Okta / Azure AD / Keycloak)**: Authenticates users and passes SAML Attributes / OIDC Groups (e.g., `Group: SecOps-Team`).
2. **Elasticsearch Role Mapping API**: Translates IdP groups into fine-grained Elasticsearch security roles.
3. **Kibana Feature Privileges**: Defines per-space read/write permissions for specific features (e.g., Dev Tools access disabled for regular users).

**Production Scenario / Practical Example**:
Map an Enterprise Azure AD SAML group `SecOps-Admins` to grant full access to Kibana `Security-Space` while strictly denying access to `Financial-Space`.

```json
POST /_security/role_mapping/saml_secops_mapping
{
  "roles": [ "secops_es_data_role", "kibana_secops_space_role" ],
  "rules": {
    "field": { "groups": "SecOps-Admins" }
  },
  "enabled": true
}
```

Define the associated `kibana_secops_space_role`:

```json
POST /_security/role/kibana_secops_space_role
{
  "cluster": [],
  "indices": [],
  "kibana": [
    {
      "base": [],
      "feature": {
        "dashboard": ["all"],
        "discover": ["all"],
        "dev_tools": ["none"]
      },
      "spaces": ["security_operations"]
    }
  ]
}
```

---

### Q34. What is Mapping Explosion, how does it degrade Elasticsearch cluster health, and how do you mitigate it using `flattened` types and Runtime Fields?

**Detailed Answer**:
**Mapping Explosion** occurs when dynamic mapping creates thousands of distinct fields in an index schema (e.g., parsing arbitrary dynamic JSON objects or user tracking payloads). 

**Cluster Impact**:
- Every field definition must be tracked in the **Cluster State**.
- Cluster state updates must be propagated across every master and data node via consensus.
- Massive cluster state creates severe GC overhead, high network utilization during updates, master node freezes, and can trigger whole-cluster crashes.

**Mitigation Strategies**:
1. **`index.mapping.total_fields.limit`**: Sets hard limits on total fields allowed per index (Default: `1000`).
2. **`flattened` Field Type**: Maps an entire complex nested JSON object with arbitrary keys into a single field structure. Allows equality searching without expanding cluster state.
3. **Runtime Fields (Schema-on-Read)**: Fields evaluated dynamically at search execution time via Painless scripts without creating structural schema mappings.

**Production Scenario / Practical Example**:
Handling unpredictable third-party webhook payloads using the `flattened` data type:

```json
PUT /webhook-events
{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "event_type": { "type": "keyword" },
      "metadata": {
        "type": "flattened"
      }
    }
  }
}
```

Insert arbitrary unstructured doc:

```json
POST /webhook-events/_doc/1
{
  "timestamp": "2026-03-30T10:00:00Z",
  "event_type": "user.signup",
  "metadata": {
    "user_id": 9823,
    "utm_source": "google",
    "nested_config": { "feature_flag_a": true }
  }
}
```

Query the flattened object without field explosion:

```json
GET /webhook-events/_search
{
  "query": {
    "term": { "metadata.utm_source": "google" }
  }
}
```

---

### Q35. How do you diagnose and resolve Hotspotting and Shard Imbalance across Elasticsearch Data Nodes?

**Detailed Answer**:
Hotspotting occurs when a single data node experiences disproportionately high CPU utilization, disk usage, or network I/O compared to peers in the cluster.

**Causes & Diagnostics**:
1. **Data Skew**: Dynamic routing keys sending most documents to a single shard.
   - Diagnostic: `GET _cat/shards?v` (Check document counts and disk sizes per shard).
2. **Indexing Bottleneck**: Heavy write load targeting indices whose primary shards are poorly distributed.
   - Diagnostic: Check node CPU via `GET _cat/nodes?v&h=name,cpu,heap.percent,fielddata.memory_size`.
3. **Expensive Thread Execution**: CPU spent on complex aggregations or regular expressions.
   - Diagnostic: Run API `GET _nodes/hot_threads` to analyze stack traces of running CPU-bound threads.
4. **Disk Watermark Enforcements**:
   - Low Watermark (85%): Stops allocating new shards to node.
   - High Watermark (90%): Attempts to relocate shards away from node.
   - Flood Stage Watermark (95%): Blocks write operations (`read_only_allow_delete`).

**Production Scenario / Practical Example**:
Investigating and manually clearing a node hotspot caused by a stuck high-watermark allocation block:

```bash
# 1. Identify hot node stack trace
curl -X GET "localhost:9200/_nodes/hot_threads"

# 2. Inspect cluster allocation blocks
curl -X GET "localhost:9200/_cat/allocation?v"

# 3. Temporarily route shards away from stressed node `node-3`
curl -X PUT "localhost:9200/_cluster/settings" -H 'Content-Type: application/json' -d '{
  "transient": {
    "cluster.routing.allocation.exclude._name": "node-3"
  }
}'

# 4. Clear read-only block on indices trapped in flood_stage
curl -X PUT "localhost:9200/*/_settings" -H 'Content-Type: application/json' -d '{
  "index.blocks.read_only_allow_delete": null
}'
```

---

### Q36. How do you design Zero-Downtime Snapshot and Restore architectures for disaster recovery and compliance?

**Detailed Answer**:
Elasticsearch snapshots are incremental backups of Lucene indices backed by object storage repositories (AWS S3, GCP Cloud Storage, Azure Blob, MinIO). 

**Snapshot Execution Mechanics**:
- Snapshots are non-blocking operations executed in the background while writes continue.
- Due to Lucene segment immutability, snapshots only write new Lucene segment files created since the prior snapshot, drastically reducing storage footprint and execution time.
- Restores can target whole indices, specific indices, or index settings without bringing down the cluster.

**Production Scenario / Practical Example**:
Register an AWS S3 Snapshot Repository and set up automated Snapshot Lifecycle Management (SLM).

```json
PUT /_snapshot/s3_backup_repo
{
  "type": "s3",
  "settings": {
    "bucket": "prod-es-snapshots-bucket",
    "base_path": "cluster-backups",
    "compress": true,
    "max_snapshot_bytes_per_sec": "150mb"
  }
}
```

Configure an automated SLM policy taking hourly snapshots with strict retention rules:

```json
PUT /_slm/policy/hourly_prod_backup
{
  "schedule": "0 0 * * * ?",
  "name": "<hourly-snap-{now/d}>",
  "repository": "s3_backup_repo",
  "config": {
    "indices": ["*"],
    "include_global_state": true
  },
  "retention": {
    "expire_after": "30d",
    "min_count": 24,
    "max_count": 720
  }
}
```

Zero-Downtime Restore of single production index `app-logs` to staging environment:

```json
POST /_snapshot/s3_backup_repo/hourly-snap-2026.03.30/_restore
{
  "indices": "app-logs",
  "rename_pattern": "app-logs",
  "rename_replacement": "staging-restored-app-logs"
}
```

---

### Q37. How does Vector Search (kNN) work in Elasticsearch, and how do you tune memory for dense vector indexing using HNSW graphs?

**Detailed Answer**:
Elasticsearch supports vector search for AI/ML workloads (semantic search, RAG architectures) using the `dense_vector` field type.

**HNSW (Hierarchical Navigable Small World) Mechanics**:
- Vector similarity searches execute via approximate nearest neighbor (kNN) algorithms using HNSW graphs.
- **Memory Footprint**: HNSW graphs are held **entirely off-heap** in native memory allocated by Lucene. High-dimensional vectors (e.g., OpenAI `text-embedding-3-large` with 3072 dimensions) consume substantial native RAM.
- Heap Calculation: $RAM \approx \text{Number of Vectors} \times \text{Dimensions} \times 4\text{ bytes} \times 1.5$ (accounting for graph link overhead).

**Tuning Parameters**:
- `m`: Number of bi-directional links created per vector node (Default: `16`). Higher `m` improves search recall but increases memory usage and build time.
- `ef_construction`: Number of nearest neighbors evaluated during graph construction (Default: `100`). Higher values yield better precision at the cost of indexing speed.

**Production Scenario / Practical Example**:
Mapping an index optimized for dense vector embeddings and executing a hybrid search (combining BM25 text score + Vector Similarity via Reciprocal Rank Fusion - RRF):

```json
PUT /knowledge-base
{
  "mappings": {
    "properties": {
      "article_text": { "type": "text" },
      "vector_embedding": {
        "type": "dense_vector",
        "dims": 1536,
        "index": true,
        "similarity": "cosine",
        "index_options": {
          "type": "hnsw",
          "m": 16,
          "ef_construction": 100
        }
      }
    }
  }
}
```

Hybrid Query Execution using RRF:

```json
GET /knowledge-base/_search
{
  "retriever": {
    "rrf": {
      "retrievers": [
        {
          "standard": {
            "query": { "match": { "article_text": "cloud security baseline" } }
          }
        },
        {
          "knn": {
            "field": "vector_embedding",
            "query_vector": [ 0.023, -0.012, "...1536 float values..." ],
            "k": 10,
            "num_candidates": 100
          }
        }
      ],
      "rank_window_size": 50
    }
  }
}
```

---

### Q38. How does the Raft-based Consensus Engine work in modern Elasticsearch (7.x+), and how do Dedicated Master Nodes prevent Split-Brain scenarios?

**Detailed Answer**:
Modern Elasticsearch (7.x and later) removed the old `minimum_master_nodes` setting and replaced it with a custom implementation of the **Raft Consensus Protocol**.

**Raft Consensus Mechanics in Elasticsearch**:
1. **Cluster State Management**: The cluster state contains index metadata, mappings, shard routing allocations, and active node lists. Only the elected **Master Node** can mutate cluster state.
2. **Two-Phase Commit State Publishing**:
   - Master node proposes cluster state change to all master-eligible nodes.
   - Master node waits for ACKs from a **Quorum** ($N/2 + 1$) of master-eligible nodes.
   - Once quorum ACKs, Master sends a `commit` command, applying updates atomically across the cluster.
3. **Split-Brain Prevention**:
   If a network partition splits a cluster into two segments (e.g., 2 nodes vs 3 nodes in a 5-node master cluster), only the partition containing a true mathematical majority (3 nodes) can achieve quorum and elect a leader. The minority partition pauses all metadata mutations, eliminating split-brain split states.

**Dedicated Master Node Best Practices**:
- Always deploy exactly **3 Dedicated Master Nodes** (`node.roles: ["master"]`) in production clusters.
- Master nodes do not store client index data (`data` role removed) and perform no heavy ingestion or search processing, shielding them from JVM heap starvation and GC pauses.

**Production Scenario / Practical Example**:
Node role definitions in an enterprise deployment:

*Dedicated Master Node Config (`/etc/elasticsearch/elasticsearch.yml`)*:
```yaml
node.name: master-node-1
node.roles: [ "master" ]
discovery.seed_hosts: ["10.0.1.10:9300", "10.0.1.11:9300", "10.0.1.12:9300"]
cluster.initial_master_nodes: ["master-node-1", "master-node-2", "master-node-3"]
```

*Dedicated Data Node Config*:
```yaml
node.name: data-hot-node-1
node.roles: [ "data_hot", "data_content" ]
discovery.seed_hosts: ["10.0.1.10:9300", "10.0.1.11:9300", "10.0.1.12:9300"]
```

---

### Q39. How do Synthetic `_source` and Index Compression Codecs minimize storage footprint in high-volume logging clusters?

**Detailed Answer**:
In enterprise logging environments processing petabytes per month, index storage space dominates operational cost. Two advanced capabilities optimize disk utilization:

1. **Synthetic `_source` (ES 8.x+)**:
   - Standard Elasticsearch stores double copy of values: once inside inverted indices / `doc_values`, and once inside the raw `_source` JSON blob.
   - Synthetic `_source` eliminates storing the monolithic raw JSON blob entirely. Instead, when a query requests document source (`_source`), Elasticsearch dynamically reconstructs the JSON on the fly from indexed fields and `doc_values`.
   - Results in a **40-60% disk storage reduction**.

2. **Index Compression Codecs**:
   - `default`: Uses LZ4 compression algorithm (balanced CPU utilization and compression ratio).
   - `best_compression`: Uses DEFLATE compression algorithm. Increases CPU overhead slightly during segment flushes and force-merges, but yields an extra **15-25% reduction** in index size on disk.

**Production Scenario / Practical Example**:
Configuring a ultra-compressed mapping schema using Synthetic `_source` and `best_compression`:

```json
PUT /compressed-telemetry-logs
{
  "settings": {
    "index": {
      "codec": "best_compression",
      "refresh_interval": "30s"
    }
  },
  "mappings": {
    "synthetic": { "mode": "enabled" },
    "properties": {
      "@timestamp": { "type": "date" },
      "host": { "type": "keyword" },
      "http": {
        "properties": {
          "status": { "type": "integer" },
          "url": { "type": "keyword" }
        }
      },
      "message": { "type": "keyword" }
    }
  }
}
```

---

### Q40. How do you evaluate the architectural trade-offs between processing logs via Beats Processing, Logstash Filters, and Elasticsearch Ingest Pipelines?

**Detailed Answer**:
When designing high-throughput log ingestion architectures, processing can occur at three distinct layers. Choosing the right tier depends on throughput demands, CPU availability, and transformation complexity.

```
┌─────────────────┐       ┌─────────────────┐       ┌──────────────────────┐
│  Edge Devices   │ ────> │ Data Pipeline   │ ────> │  Storage Engine      │
│ (Beats Processing)      │(Logstash Filters)       │(ES Ingest Pipelines) │
└─────────────────┘       └─────────────────┘       └──────────────────────┘
  Lightweight edge          Heavy enrichment,         Data-node CPU impact,
  parsing only              buffers, multi-route      no extra hop needed
```

| Dimension | Beats Processing | Logstash Filters | Elasticsearch Ingest Pipelines |
| :--- | :--- | :--- | :--- |
| **Execution Point** | Edge Node / Client Server | Centralized Ingestion Layer | Elasticsearch Data or Ingest Nodes |
| **CPU / Resource Impact** | Offloaded entirely to client host. Extremely minimal memory footprint. | Dedicated processing layer. Isolate processing load away from data storage engines. | **Consumes Data Node CPU/Heap**. Heavy pipeline execution directly impacts search latency. |
| **Pipeline Capabilities** | Simple line filtering, basic field drops, simple condition drops. | **Enterprise-grade**: Complex regex, grok parsing, JDBC enrichment, multi-destination routing. | Intermediate transformations, Painless scripts, GEO-IP lookup, string splitting. |
| **Buffering / Queuing** | Minimal memory queue or small local disk queue. | **High**: Built-in Persistent Queues (PQ) buffer gigabytes of data during outages. | Zero queuing layer; relies entirely on client retries or external message brokers (Kafka). |

**Architectural Recommendation**:
1. Use **Beats** for lightweight initial parsing, dropping unwanted debug lines at source.
2. Introduce **Logstash** when you require complex transformations, enrichment against external databases, persistent queue buffering, or routing logs to multiple outputs (S3 archive + Elasticsearch).
3. Use **Elasticsearch Ingest Pipelines** (on dedicated `node.roles: ["ingest"]` nodes) for simple schema standardization (ECS alignment) when deploying simple architectures without Logstash instances.

**Production Scenario / Practical Example**:
Deploying dedicated Ingest Nodes inside an Elasticsearch cluster to handle Ingest Pipeline processing without degrading data node query performance:

*Elasticsearch Ingest Node Config (`/etc/elasticsearch/elasticsearch.yml`)*:
```yaml
node.name: ingest-node-1
node.roles: [ "ingest" ]
```

Define Ingest Pipeline using painless script and GeoIP lookup:

```json
PUT _ingest/pipeline/network_logs_processor
{
  "description": "Standardize network logs and add GeoIP metadata",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": ["%{IP:client_ip} %{WORD:http_method} %{URIPATHPARAM:request}"]
      }
    },
    {
      "geoip": {
        "field": "client_ip",
        "target_field": "geo"
      }
    },
    {
      "script": {
        "lang": "painless",
        "source": "ctx.processed_at = new Date();"
      }
    }
  ]
}
```