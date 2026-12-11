# WEKA LWH Exporter v2 — Grafana Dashboard

Grafana dashboard for the **WEKA Local WEKA Home (LWH) Prometheus Exporter v2** (updated for **LWH 5.1.2**), scraped from:

```
/api/v3/clusters/<cluster_id>/stats/prometheus/v2            # cluster
/api/v3/clusters/<cluster_id>/stats/prometheus/v2/clients
/api/v3/clusters/<cluster_id>/stats/prometheus/v2/drives
/api/v3/clusters/<cluster_id>/stats/prometheus/v2/quota_domains
```

See [Prometheus scrape example](#prometheus-scrape-example) for setup.

| | |
|---|---|
| Dashboard title | `WEKA LWH Exporter v2` |
| UID | `weka-exporter-v2-2` |
| Grafana | 11.6.x (schemaVersion 41) |
| Datasource | Prometheus |
| Tags | `wekahome`, `weka`, `exporter-v2` |
| Default range / refresh | last 6h / 1m |
| Tested with | LWH 5.1.2 exporter v2 metric set (136 metrics, see [reference](#exporter-v2-metrics-reference-lwh-512)) |

## Screenshots

One screenshot per row (all rows expanded; taken with LWH 5.1.2 exporter v2 on a lab cluster).

<details>
<summary><b>Cluster Info</b>: status, capacity, throughput/IOPS, protection, alerts, latency percentiles, process health</summary>

![Cluster Info row](images/row-01-cluster-info.png)

</details>

<details>
<summary><b>WEKA Clients</b>: POSIX client IOPS, throughput, latency, size distribution, goodput</summary>

![WEKA Clients row](images/row-02-weka-clients.png)

</details>

<details>
<summary><b>Cluster Compute & Network</b>: CPU by role/server, busiest processes, network RX/TX and errors</summary>

![Cluster Compute & Network row](images/row-03-cluster-compute-network.png)

</details>

<details>
<summary><b>Filesystems</b>: capacity breakdown, SSD/OBS capacity, throughput/IOPS/latency by FS, snapshots</summary>

![Filesystems row](images/row-04-filesystems.png)

</details>

<details>
<summary><b>Drives</b>: drive health, SMART, throughput/IOPS/latency, inventory</summary>

![Drives row](images/row-05-drives.png)

</details>

<details>
<summary><b>Latency Distribution & Congestion</b>: read/write duration heatmaps, choking, TX queue full</summary>

![Latency Distribution & Congestion row](images/row-06-latency-congestion.png)

</details>

<details>
<summary><b>Quota Domains</b>: quota domain throughput/IOPS/latency, usage vs limits</summary>

![Quota Domains row](images/row-07-quota-domains.png)

</details>

<details>
<summary><b>Tenants</b>: tenant throughput/IOPS/latency/QoS delay, metadata</summary>

![Tenants row](images/row-08-tenants.png)

</details>

<details>
<summary><b>S3 Protocol</b>: S3 ops, failures, TTFB/TTLB, per-bucket and per-tenant stats, QoS</summary>

![S3 Protocol row](images/row-09-s3-protocol.png)

</details>

## Repository layout

```
.
├── README.md
├── dashboards/
│   └── weka-lwh-exporter-v2.json   # Grafana dashboard JSON model
├── docs/
│   ├── exporter-v2-metrics-lwh-5.1.2.yaml   # metric reference, LWH 5.1.2 (current)
│   └── exporter-v2-metrics-lwh-5.0.2.yaml   # metric reference, LWH 5.0.2 (previous)
└── images/                         # README screenshots, one per dashboard row (row-01 … row-09)
```

## Template variables

| Variable | Source | Used by |
|---|---|---|
| `$cluster` | `label_values(weka_cluster_status, cluster_name)` | All panels |
| `$fs` | `label_values(weka_filesystem_capacity_bytes, fs_name)` | Filesystems, S3 per-bucket panels |
| `$server` | `label_values(weka_cpu_utilization_percent, server_name)` | Compute & Network, Drives |
| `$client` | `label_values(weka_posix_client_metadata_ops_per_second, server_name)` | WEKA Clients |
| `$tenant` | `label_values(weka_tenant_read_ops_per_second, tenant_name)` | Tenants, S3 per-tenant panels |
| `$qd` | `label_values(weka_qd_write_ops_per_second, qd_name)` | Quota Domains |

All variables are multi-select with an `All` (`.*`) option.

## Dashboard sections

| Row | Default | Highlights |
|---|---|---|
| **Cluster Info** | expanded | Cluster / IO / license status, version & HA/license mode, uptime, rebuild progress, link layer, alerts, capacity, inactive drives, role & server counts, throughput, IOPS, protection level, read/write latency percentiles, metadata ops, latency & QoS delay (incl. QoS-excluded), process health |
| **WEKA Clients** | expanded | Per-client POSIX throughput, IOPS, latency (incl. QoS-excluded), metadata ops, latency percentiles, IO-size heatmaps, client CPU, client version distribution, goodput TX/RX ratio |
| **Cluster Compute & Network** | collapsed | CPU by role/server, busiest processes, pending IOs, NIC RX/TX bytes and errors |
| **Filesystems** | collapsed | FS / snapshot / OBS bucket counts, SSD vs. OBS capacity breakdown, per-FS throughput, IOPS, latency, data reduction ratio |
| **Drives** | collapsed | Inactive drives table, drive inventory (`weka_drive_state`), temperature, SMART media errors & critical warnings, per-drive throughput/IOPS/latency |
| **Latency Distribution & Congestion** | collapsed | Read/write duration heatmaps, choking level, TX queue full (cluster + top servers) |
| **Quota Domains** | collapsed | Per-QD throughput, IOPS, latency, usage vs. soft/hard limit |
| **Tenants** | collapsed | Per-tenant throughput, IOPS, latency (with/without QoS), latency percentiles, QoS delay, metadata ops/latency/QoS delay |
| **S3 Protocol** | collapsed | Buckets, SLB connections/requests/resets, API ops & failures, TTFB/TTLB, per-bucket and per-tenant S3 traffic, response codes, TTLB percentiles, QoS rejects/retries, lifecycle ops |

## What changed for LWH 5.1.2

The exporter v2 metric set grew from 102 to 136 metrics (YAML `changed_at: 2026-11-10T14:38:58Z`). Compared with LWH 5.0.2:

**Removed**

| 5.0.2 metric | Replaced by |
|---|---|
| `weka_s3_fs_read_bytes` | `weka_s3_bucket_read_bytes` |
| `weka_s3_fs_write_bytes` | `weka_s3_bucket_write_bytes` |
| `weka_s3_fs_requests` | `weka_s3_bucket_requests` |
| `weka_s3_fs_status` | `weka_s3_bucket_responses` (adds `bucket`, `tenant`, `tenant_name`; also `1xx`) |

**New labels** (query impact)

- 10 `weka_posix_client_{read,write}_{bytes,ops,latency,latency_no_qos,qos_delay}…` metrics now carry `tenant` and `tenant_name`: a client emits one series per tenant. Throughput and IOPS must be `sum`-med over tenants, and the inner `max by (...)` that de-duplicates scrapes must include `tenant, tenant_name`; otherwise only the busiest tenant is counted.
- The 6 `weka_qd_{read,write}_*` metrics gained `tenant` and `tenant_name` (same rule).

**New metrics** (38): `weka_cluster_info`, `weka_cluster_uptime_seconds`, `weka_cluster_rebuild_progress_percent`, `weka_cluster_server_count`, `weka_cluster_metadata_{qos_delay,latency_no_qos}_seconds_avg`, `weka_client_version_info`, `weka_posix_client_goodput_{rx,tx}_ratio`, `weka_drive_state`, `weka_qd_{used,soft_limit,hard_limit}_bytes`, `weka_s3_bucket_*` (4), `weka_s3_qos_*` (5), and per-tenant metadata (4), read/write duration histograms (2) and S3 (10) metrics. They also extend the `cluster_health`, `cluster_inventory` and `cluster_performance` collections.

**Dashboard changes**

- Client and quota-domain queries updated for the new `tenant` labels.
- S3 filesystem panels replaced by per-bucket panels (`S3 Throughput / Requests / Response Codes by Bucket`).
- New panels: Cluster Info (Version, HA / License Mode, Uptime, Rebuild Progress, Servers by Mode / Status, Metadata QoS Delay, Metadata Latency Excluding QoS), WEKA Clients (Client Version Distribution, Goodput TX/RX), Drives (Drive Inventory), Quota Domains (Usage vs Limits, Used % of Hard Limit), Tenants (metadata ops / latency / QoS delay, read/write latency percentiles), S3 Protocol (QoS rejects / retries, per-tenant throughput / requests / response codes / TTLB percentiles / QoS).
- Fixed `Top 10 Clients by CPU Utilization`, which filtered on a non-existent `server` label instead of `server_name`.
- Every metric in the 5.1.2 reference is now used by at least one panel.

## Installation

### Grafana UI

1. **Dashboards → New → Import**.
2. Upload `dashboards/weka-lwh-exporter-v2.json`.
3. Import. The dashboard uses a `Datasource` variable (`DS_PROMETHEUS`, type Prometheus); after import, pick your Prometheus datasource from the dropdown at the top of the dashboard.

## Prometheus scrape example

> Reference: [Export cluster metrics from LWH to Prometheus](https://docs.weka.io/monitor-the-weka-cluster/the-wekaio-support-cloud/export-cluster-metrics-to-prometheus) (WEKA docs)

Exporter V2 is the supported version starting with LWH 5.0 (V1 is deprecated). To enable it, open the cluster in LWH, go to the **Prometheus Exporter** tab, select **Generate Token**, and copy the endpoint URLs under **Prometheus Exporter URL v2**. The token is shown only once. Each cluster has one active token, and generating a new one invalidates the old one.

V2 exposes four endpoints. This dashboard uses metrics from all of them, so add one scrape job per endpoint:

| Endpoint | Content |
|---|---|
| `<base-url>` | Cluster health, capacity, S3 |
| `<base-url>/clients` | Per-client and per-filesystem I/O |
| `<base-url>/drives` | Per-drive health, I/O, network |
| `<base-url>/quota_domains` | Per-quota-domain I/O |

The full metric list is available in LWH via **Download YAML** under **Metric Reference**.

```yaml
# prometheus.yaml
scrape_configs:

  - job_name: weka_cluster
    metrics_path: <base-url>
    scheme: https
    scrape_interval: 1m
    authorization:
      credentials: <your-token>
    static_configs:
      - targets: ['<lwh-host>']

  - job_name: weka_clients
    metrics_path: <base-url>/clients
    scheme: https
    scrape_interval: 1m
    authorization:
      credentials: <your-token>
    static_configs:
      - targets: ['<lwh-host>']

  - job_name: weka_drives
    metrics_path: <base-url>/drives
    scheme: https
    scrape_interval: 1m
    authorization:
      credentials: <your-token>
    static_configs:
      - targets: ['<lwh-host>']

  - job_name: weka_quota_domains
    metrics_path: <base-url>/quota_domains
    scheme: https
    scrape_interval: 1m
    authorization:
      credentials: <your-token>
    static_configs:
      - targets: ['<lwh-host>']
```

| Placeholder | Value |
|---|---|
| `<lwh-host>` | LWH hostname from the cluster settings URL |
| `<base-url>` | Path portion of the endpoint URL from the token dialog (e.g. `/api/v3/clusters/<cluster_id>/stats/prometheus/v2`) |
| `<your-token>` | Authentication token from the token dialog |

Panels use a `1m` minimum interval, so a 1-minute scrape interval is recommended. To limit which metrics are exported, see [Configure selective Prometheus metric collection](https://docs.weka.io/monitor-the-weka-cluster/the-wekaio-support-cloud/configure-selective-prometheus-metric-collection).

## Exporter v2 metrics reference (LWH 5.1.2)

> The information below is for **LWH 5.1.2**. Metric names, labels and endpoints may change in other LWH versions; download the current list from LWH (**Prometheus Exporter** tab → **Metric Reference** → **Download YAML**). The raw 5.1.2 file is in [`docs/exporter-v2-metrics-lwh-5.1.2.yaml`](docs/exporter-v2-metrics-lwh-5.1.2.yaml); the previous 5.0.2 file is kept as [`docs/exporter-v2-metrics-lwh-5.0.2.yaml`](docs/exporter-v2-metrics-lwh-5.0.2.yaml).

136 metrics across 4 endpoints. All values are pre-computed rates, averages or windowed values: **do not apply `rate()`**. Histograms (`untyped`, with an `le` label) are scraped as `<name>_bucket`, and `histogram_quantile()` is applied to them directly. **Dashboard** marks metrics used by this dashboard. **New** marks metrics that are new in 5.1.2 and **Δ labels** marks metrics whose labels changed since 5.0.2.

### Categories

| Category | Endpoint |
|---|---|
| `cluster` | `/` |
| `container` | `/` |
| `drive` | `/drives` |
| `filesystem` | `/clients` |
| `obs` | `/` |
| `posix_client` | `/clients` |
| `process` | `/` |
| `qd` | `/quota_domains` |
| `s3` | `/` |
| `server_network` | `/` |
| `tenant` | `/` |

### Collections

Collections are predefined metric groups that can be used for [selective metric collection](https://docs.weka.io/monitor-the-weka-cluster/the-wekaio-support-cloud/configure-selective-prometheus-metric-collection).

| Collection | Endpoint | Metrics |
|---|---|---|
| `cluster_health` | `/` | `weka_cluster_status`, `weka_cluster_alerts_count`, `weka_cluster_drives_count`, `weka_cluster_container_count`, `weka_cluster_server_count`, `weka_cluster_uptime_seconds`, `weka_cluster_rebuild_progress_percent`, `weka_cluster_protection_level_percent`, `weka_cluster_io_status` |
| `cluster_inventory` | `/` | `weka_cluster_capacity_bytes`, `weka_cluster_license_status`, `weka_cluster_info`, `weka_cluster_link_type`, `weka_obs_buckets_count` |
| `cluster_performance` | `/` | `weka_cluster_read_bytes_per_second`, `weka_cluster_write_bytes_per_second`, `weka_cluster_read_ops_per_second`, `weka_cluster_write_ops_per_second`, `weka_cluster_metadata_ops_per_second`, `weka_cluster_metadata_latency_seconds_avg`, `weka_cluster_metadata_qos_delay_seconds_avg`, `weka_cluster_metadata_latency_no_qos_seconds_avg`, `weka_cluster_read_latency_seconds_avg`, `weka_cluster_write_latency_seconds_avg`, `weka_cluster_read_duration_seconds`, `weka_cluster_write_duration_seconds`, `weka_cluster_api_requests_per_second`, `weka_cluster_choking_level_per_second`, `weka_cluster_choking_level_top_servers`, `weka_cpu_utilization_percent` |

### Endpoint `/` (88 metrics)

<details>
<summary>Show metrics</summary>

| Metric | Type | Labels | Category | Description | Dashboard | Since |
|---|---|---|---|---|---|---|
| `weka_cluster_alerts_count` | gauge | `severity` | cluster | Number of currently active (non-muted) alerts by severity. Emits all 5 severities including zeros while the cluster is reporting; absent once it has stopped. | ✅ |  |
| `weka_cluster_api_requests_per_second` | gauge | `http_code_group` | cluster | Weka management API request rate by HTTP response code group, cluster-wide. Value is already a rate — use directly without rate(). | ✅ |  |
| `weka_cluster_capacity_bytes` | gauge | `capacity_type` | cluster | Cluster storage capacity in bytes by capacity type. | ✅ |  |
| `weka_cluster_choking_level_per_second` | gauge | — | cluster | Rate of IO throttling events on CLIENT processes, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_cluster_choking_level_top_servers` | gauge | `server_name`, `container_id`, `container_name` | cluster | IO throttling event rate for the top 5 CLIENT servers by choking level. This query scans the full choking.choking_level_all stat (~5.6M series at scale). | ✅ |  |
| `weka_cluster_container_count` | gauge | `mode`, `status` | cluster | Count of Weka containers by mode. role is omitted — a container can hold processes of multiple roles making role-based counts ambiguous. Use weka_container_process_count for role breakdown. | ✅ |  |
| `weka_cluster_drives_count` | gauge | `status` | cluster | Count of cluster drives by provisioning status (active or total). | ✅ |  |
| `weka_cluster_info` | gauge | `version`, `link_type`, `ha_mode`, `license_mode`, `data_reduction_licensed` | cluster | Always 1. Carries the cluster's stable configuration and running software version as labels. More than one series indicates an upgrade in progress. | ✅ | New |
| `weka_cluster_io_status` | gauge | `status` | cluster | Weka cluster I/O status. Value is always 1; the current status is carried in the status label. | ✅ |  |
| `weka_cluster_license_status` | gauge | `status` | cluster | Weka cluster license status. Value is always 1; the current status is carried in the status label. | ✅ |  |
| `weka_cluster_link_type` | gauge | `link_type` | cluster | Weka cluster data-plane link layer type. Value is always 1; ETH=Ethernet, IB=InfiniBand. | ✅ |  |
| `weka_cluster_metadata_latency_no_qos_seconds_avg` | gauge | `op_type` | cluster | Average metadata latency excluding QoS throttle delay, in seconds per op type at the POSIX Driver layer, cluster-wide. Pure storage latency, with throttle time removed. | ✅ | New |
| `weka_cluster_metadata_latency_seconds_avg` | gauge | `op_type` | cluster | Average metadata latency in seconds per op type at the POSIX Driver layer, cluster-wide. Value is already an average. | ✅ |  |
| `weka_cluster_metadata_ops_per_second` | gauge | `op_type` | cluster | Metadata operation rate per op type at the POSIX Driver layer, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_cluster_metadata_qos_delay_seconds_avg` | gauge | `op_type` | cluster | Average QoS throttle delay in seconds per op type at the POSIX Driver layer, cluster-wide. Value is already an average — use directly without rate(). A non-zero value means QoS limits are throttling that metadata op type. | ✅ | New |
| `weka_cluster_protection_level_percent` | gauge | `num_failures` | cluster | Percentage of cluster data at each protection level. num_failures=0 means data is fully protected; higher values indicate data at risk. Emits all observed protection levels including zero-percent entries while the cluster is reporting; absent once it has stopped. | ✅ |  |
| `weka_cluster_read_bytes_per_second` | gauge | — | cluster | Read throughput in bytes/sec at the POSIX Driver layer, cluster-wide. Counts all protocols. Value is already a rate. | ✅ |  |
| `weka_cluster_read_duration_seconds` | untyped | `le` | cluster | Read operation duration histogram, cluster-wide, all protocols. le label is in seconds (converted from microseconds). | ✅ |  |
| `weka_cluster_read_latency_seconds_avg` | gauge | — | cluster | Average read latency in seconds at the POSIX Driver layer, cluster-wide. | ✅ |  |
| `weka_cluster_read_ops_per_second` | gauge | — | cluster | Read IOPS at the POSIX Driver layer, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_cluster_read_qos_delay_seconds_avg` | gauge | — | cluster | Average QoS throttle delay in seconds for read operations, cluster-wide across all processes. Value is already an average — use directly without rate(). Subtract from weka_cluster_read_latency_seconds_avg for latency without QoS contribution. | ✅ |  |
| `weka_cluster_rebuild_progress_percent` | gauge | — | cluster | Rebuild completion as a percentage, 0 to 100. Always emitted, including 0 when no rebuild is running. A rebuild is in progress only while weka_cluster_status{status="REBUILDING"} is 1. | ✅ | New |
| `weka_cluster_server_count` | gauge | `mode`, `status` | cluster | Count of physical servers by mode and status. A backend server counts as active only when every container on it is active. | ✅ | New |
| `weka_cluster_status` | gauge | `status` | cluster | 1 if the cluster is in an operational state (OK/REBUILDING/REDISTRIBUTING), 0 otherwise. A single series is emitted; the status label carries the current cluster status. | ✅ |  |
| `weka_cluster_txq_full_per_second` | gauge | — | cluster | Cluster-wide TX queue full events per second across all ports. | ✅ |  |
| `weka_cluster_txq_full_top_servers` | gauge | `server_name`, `container_id`, `container_name`, `process_id` | cluster | TX queue full rate for the top 5 servers/processes (snapshot ranking per scrape cycle). Labels identify the offending server/container/process. | ✅ |  |
| `weka_cluster_uptime_seconds` | gauge | — | cluster | Seconds since the cluster last started serving IO. Only meaningful while weka_cluster_io_status{status="STARTED"} is 1. | ✅ | New |
| `weka_cluster_write_bytes_per_second` | gauge | — | cluster | Write throughput in bytes/sec at the POSIX Driver layer, cluster-wide. Counts all protocols. Value is already a rate. | ✅ |  |
| `weka_cluster_write_duration_seconds` | untyped | `le` | cluster | Write operation duration histogram, cluster-wide, all protocols. le label is in seconds (converted from microseconds). | ✅ |  |
| `weka_cluster_write_latency_seconds_avg` | gauge | — | cluster | Average write latency in seconds at the POSIX Driver layer, cluster-wide. | ✅ |  |
| `weka_cluster_write_ops_per_second` | gauge | — | cluster | Write IOPS at the POSIX Driver layer, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_cluster_write_qos_delay_seconds_avg` | gauge | — | cluster | Average QoS throttle delay in seconds for write operations, cluster-wide across all processes. Value is already an average — use directly without rate(). Subtract from weka_cluster_write_latency_seconds_avg for latency without QoS contribution. | ✅ |  |
| `weka_container_pending_ios_per_second` | gauge | `server_name`, `container_name`, `container_id`, `mode`, `role` | container | Rate of pending I/O operations per second per container. Value is already a rate — use directly in dashboards without rate(). | ✅ |  |
| `weka_container_process_count` | gauge | `server_name`, `container_id`, `container_name`, `mode`, `role`, `status` | container | Number of Weka processes per server container, by role, mode, and status. | ✅ |  |
| `weka_cpu_utilization_percent` | gauge | `server_name`, `container_id`, `container_name`, `mode`, `role`, `process_id` | process | Per-process CPU utilization as a percentage (0..100). Derived from the Weka reactor's idle vs. cycles_per_second counters; value is already averaged over the rate window — use directly without rate(). | ✅ |  |
| `weka_obs_buckets_count` | gauge | `status` | obs | Number of object store buckets. Only emitted if cluster has tiered filesystems. | ✅ |  |
| `weka_s3_api_failures` | gauge | `api` | s3 | S3 API failure count per API type, cluster-wide (server-side 5xx + handler errors). | ✅ |  |
| `weka_s3_api_ops` | gauge | `api` | s3 | S3 API operations per API type, cluster-wide (per-interval gauge — do not apply rate()). | ✅ |  |
| `weka_s3_api_ttfb_seconds` | gauge | `api` | s3 | S3 server-side time-to-first-byte per API type, cluster-wide, in seconds. | ✅ |  |
| `weka_s3_api_ttlb_seconds` | gauge | `api` | s3 | S3 server-side time-to-last-byte per API type, cluster-wide, in seconds. | ✅ |  |
| `weka_s3_bucket_ops_per_second` | gauge | `op_type` | s3 | S3 bucket management operation rate per operation type, cluster-wide. op_type={create\|list\|delete}. Value is already a rate. | ✅ |  |
| `weka_s3_bucket_read_bytes` | gauge | `fs_name`, `fs_id`, `bucket`, `tenant`, `tenant_name` | s3 | S3 read bytes per bucket, cluster-wide. Values are windowed per scrape interval — do not apply rate() or increase(). bucket="_all" means the cluster does not report per-bucket attribution (below 5.1.30) and the series covers the whole filesystem. Under the per-cluster tenant-metrics toggle only root-owned buckets are emitted, with no indication in the output that the rest were withheld. | ✅ | New |
| `weka_s3_bucket_requests` | gauge | `fs_name`, `fs_id`, `bucket`, `tenant`, `tenant_name`, `api` | s3 | S3 API requests per bucket and API type, cluster-wide. Values are windowed per scrape interval — do not apply rate() or increase(). bucket="_all" means the cluster does not report per-bucket attribution (below 5.1.30) and the series covers the whole filesystem. Under the per-cluster tenant-metrics toggle only root-owned buckets are emitted, with no indication in the output that the rest were withheld. | ✅ | New |
| `weka_s3_bucket_responses` | gauge | `fs_name`, `fs_id`, `bucket`, `tenant`, `tenant_name`, `code` | s3 | S3 HTTP response count per bucket and code class, cluster-wide. code={1xx\|2xx\|3xx\|4xx\|5xx}. Values are windowed per scrape interval — do not apply rate() or increase(). bucket="_all" means the cluster does not report per-bucket attribution (below 5.1.30) and the series covers the whole filesystem. Under the per-cluster tenant-metrics toggle only root-owned buckets are emitted, with no indication in the output that the rest were withheld. | ✅ | New |
| `weka_s3_bucket_write_bytes` | gauge | `fs_name`, `fs_id`, `bucket`, `tenant`, `tenant_name` | s3 | S3 write bytes per bucket, cluster-wide. Values are windowed per scrape interval — do not apply rate() or increase(). bucket="_all" means the cluster does not report per-bucket attribution (below 5.1.30) and the series covers the whole filesystem. Under the per-cluster tenant-metrics toggle only root-owned buckets are emitted, with no indication in the output that the rest were withheld. | ✅ | New |
| `weka_s3_buckets_count` | gauge | — | s3 | Total number of S3 protocol buckets on the cluster. Distinct from weka_obs_buckets_count. | ✅ |  |
| `weka_s3_lifecycle_bucket_ops_per_second` | gauge | `op_type`, `bucketname` | s3 | S3 lifecycle task file operation rate per operation type and S3 bucket, cluster-wide. Value is already a rate — use directly in dashboards without rate(). | ✅ |  |
| `weka_s3_lifecycle_ops_per_second` | gauge | `op_type`, `shard` | s3 | S3 lifecycle task file operation rate per action type, cluster-wide. Shard granularity. op_type={processed\|deleted}. | ✅ |  |
| `weka_s3_qos_rejects_per_second` | gauge | `api` | s3 | S3 QoS bucket-busy gate rejection rate (HTTP 503) per API type, cluster-wide. "Bucket" here is the QoS rate-limit token bucket, not an S3 bucket. Value is already a rate. | ✅ | New |
| `weka_s3_qos_retry_attempts_per_second` | gauge | `op` | s3 | S3 QoS retry attempt rate per operation type, cluster-wide. A session may retry more than once, so this is at least weka_s3_qos_retry_sessions_per_second. Value is already a rate. | ✅ | New |
| `weka_s3_qos_retry_canceled_per_second` | gauge | `op` | s3 | Rate of S3 QoS retry sessions aborted by context cancellation — client disconnect or timeout — per operation type, cluster-wide. Value is already a rate. | ✅ | New |
| `weka_s3_qos_retry_exhausted_per_second` | gauge | `op` | s3 | Rate of S3 QoS retry sessions that exhausted their retry budget and returned HTTP 503, per operation type, cluster-wide. Value is already a rate. | ✅ | New |
| `weka_s3_qos_retry_sessions_per_second` | gauge | `op` | s3 | S3 QoS retry session rate per operation type, cluster-wide — requests that hit EXFULL and entered the retry path. Value is already a rate. | ✅ | New |
| `weka_s3_slb_active_connections` | gauge | — | s3 | Active S3 load-balancer downstream connections, cluster-wide. | ✅ |  |
| `weka_s3_slb_requests_per_second` | gauge | `http_code_group` | s3 | S3 load-balancer request rate per HTTP response code group, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_s3_slb_rx_resets_per_second` | gauge | — | s3 | Rate of S3 load-balancer TCP connection resets received, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_s3_slb_tx_resets_per_second` | gauge | — | s3 | Rate of S3 load-balancer TCP connection resets sent, cluster-wide. Value is already a rate. | ✅ |  |
| `weka_s3_ttlb_seconds` | untyped | `le` | s3 | S3 time-to-last-byte duration histogram, cluster-wide. le labels in seconds (converted from milliseconds). Values are windowed; do not apply rate(). For per-API average TTLB use weka_s3_api_ttlb_seconds. | ✅ |  |
| `weka_server_network_receive_bytes_per_second` | gauge | `server_name`, `container_id`, `container_name`, `mode` | server_network | Per-server network receive throughput in bytes/sec, summed across all ports. | ✅ |  |
| `weka_server_network_receive_errors_per_second` | gauge | `server_name`, `container_id`, `container_name`, `mode`, `error_type` | server_network | Per-server network receive errors by error type (errors, missed, no_mbufs). | ✅ |  |
| `weka_server_network_transmit_bytes_per_second` | gauge | `server_name`, `container_id`, `container_name`, `mode` | server_network | Per-server network transmit throughput in bytes/sec, summed across all ports. | ✅ |  |
| `weka_server_network_transmit_errors_per_second` | gauge | `server_name`, `container_id`, `container_name`, `mode` | server_network | Per-server network transmit errors per second. | ✅ |  |
| `weka_tenant_metadata_latency_no_qos_seconds_avg` | gauge | `tenant`, `tenant_name`, `op_type` | tenant | Average metadata latency excluding QoS throttle delay, in seconds per op type at the POSIX Driver layer, per tenant. Pure storage latency, with throttle time removed. | ✅ | New |
| `weka_tenant_metadata_latency_seconds_avg` | gauge | `tenant`, `tenant_name`, `op_type` | tenant | Average metadata latency in seconds per op type at the POSIX Driver layer, per tenant. Value is already an average. | ✅ | New |
| `weka_tenant_metadata_ops_per_second` | gauge | `tenant`, `tenant_name`, `op_type` | tenant | Metadata operation rate per op type at the POSIX Driver layer, per tenant. Value is already a rate. | ✅ | New |
| `weka_tenant_metadata_qos_delay_seconds_avg` | gauge | `tenant`, `tenant_name`, `op_type` | tenant | Average QoS throttle delay in seconds per op type at the POSIX Driver layer, per tenant. Value is already an average — use directly without rate(). A non-zero value means QoS limits are throttling that metadata op type. | ✅ | New |
| `weka_tenant_read_bytes_per_second` | gauge | `tenant`, `tenant_name` | tenant | Read throughput in bytes/sec at the POSIX Driver layer, per tenant. Counts all protocols. Value is already a rate. | ✅ |  |
| `weka_tenant_read_duration_seconds` | untyped | `tenant`, `tenant_name`, `le` | tenant | Read operation duration histogram, per tenant, all protocols. le label is in seconds (converted from microseconds). | ✅ | New |
| `weka_tenant_read_latency_no_qos_seconds_avg` | gauge | `tenant`, `tenant_name` | tenant | Average read latency excluding QoS throttle delay, in seconds, per tenant. Pure storage latency, with throttle time removed. | ✅ |  |
| `weka_tenant_read_latency_seconds_avg` | gauge | `tenant`, `tenant_name` | tenant | Average read latency in seconds at the POSIX Driver layer, per tenant. | ✅ |  |
| `weka_tenant_read_ops_per_second` | gauge | `tenant`, `tenant_name` | tenant | Read IOPS at the POSIX Driver layer, per tenant. Value is already a rate. | ✅ |  |
| `weka_tenant_read_qos_delay_seconds_avg` | gauge | `tenant`, `tenant_name` | tenant | Average QoS throttle delay in seconds for read operations, per tenant. Value is already an average — use directly without rate(). A non-zero value means the tenant's reads are being throttled by QoS limits. | ✅ |  |
| `weka_tenant_s3_qos_rejects_per_second` | gauge | `tenant`, `tenant_name`, `api` | tenant | S3 QoS bucket-busy gate rejection rate (HTTP 503) per tenant and API type, cluster-wide. "Bucket" here is the QoS rate-limit token bucket, not an S3 bucket. Value is already a rate. Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_qos_retry_attempts_per_second` | gauge | `tenant`, `tenant_name`, `op` | tenant | S3 QoS retry attempt rate per tenant and operation type, cluster-wide. A session may retry more than once, so this is at least weka_tenant_s3_qos_retry_sessions_per_second. Value is already a rate. Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_qos_retry_canceled_per_second` | gauge | `tenant`, `tenant_name`, `op` | tenant | Rate of S3 QoS retry sessions aborted by context cancellation — client disconnect or timeout — per tenant and operation type, cluster-wide. Value is already a rate. Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_qos_retry_exhausted_per_second` | gauge | `tenant`, `tenant_name`, `op` | tenant | Rate of S3 QoS retry sessions that exhausted their retry budget and returned HTTP 503, per tenant and operation type, cluster-wide. Value is already a rate. Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_qos_retry_sessions_per_second` | gauge | `tenant`, `tenant_name`, `op` | tenant | S3 QoS retry session rate per tenant and operation type, cluster-wide — requests that hit EXFULL and entered the retry path. Value is already a rate. Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_read_bytes` | gauge | `tenant`, `tenant_name` | tenant | S3 read bytes per tenant, cluster-wide. Values are windowed per scrape interval — do not apply rate() or increase(). Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_requests` | gauge | `tenant`, `tenant_name`, `api` | tenant | S3 API requests per tenant and API type, cluster-wide. Values are windowed per scrape interval — do not apply rate() or increase(). Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_status` | gauge | `tenant`, `tenant_name`, `code` | tenant | S3 HTTP response count per tenant and code class, cluster-wide. code={1xx\|2xx\|3xx\|4xx\|5xx}. Values are windowed per scrape interval — do not apply rate() or increase(). Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_ttlb_seconds` | untyped | `tenant`, `tenant_name`, `le` | tenant | S3 time-to-last-byte duration histogram per tenant, cluster-wide. le labels in seconds (converted from milliseconds). Values are windowed — apply histogram_quantile() directly, without rate(). The top finite bucket is 0.5s, so quantiles above it saturate there rather than reporting the true tail. Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_s3_write_bytes` | gauge | `tenant`, `tenant_name` | tenant | S3 write bytes per tenant, cluster-wide. Values are windowed per scrape interval — do not apply rate() or increase(). Root is excluded; absent entirely on clusters below 5.1.30, which do not report the tenant parameter. | ✅ | New |
| `weka_tenant_write_bytes_per_second` | gauge | `tenant`, `tenant_name` | tenant | Write throughput in bytes/sec at the POSIX Driver layer, per tenant. Counts all protocols. Value is already a rate. | ✅ |  |
| `weka_tenant_write_duration_seconds` | untyped | `tenant`, `tenant_name`, `le` | tenant | Write operation duration histogram, per tenant, all protocols. le label is in seconds (converted from microseconds). | ✅ | New |
| `weka_tenant_write_latency_no_qos_seconds_avg` | gauge | `tenant`, `tenant_name` | tenant | Average write latency excluding QoS throttle delay, in seconds, per tenant. Pure storage latency, with throttle time removed. | ✅ |  |
| `weka_tenant_write_latency_seconds_avg` | gauge | `tenant`, `tenant_name` | tenant | Average write latency in seconds at the POSIX Driver layer, per tenant. | ✅ |  |
| `weka_tenant_write_ops_per_second` | gauge | `tenant`, `tenant_name` | tenant | Write IOPS at the POSIX Driver layer, per tenant. Value is already a rate. | ✅ |  |
| `weka_tenant_write_qos_delay_seconds_avg` | gauge | `tenant`, `tenant_name` | tenant | Average QoS throttle delay in seconds for write operations, per tenant. Value is already an average — use directly without rate(). A non-zero value means the tenant's writes are being throttled by QoS limits. | ✅ |  |

</details>

### Endpoint `/clients` (28 metrics)

<details>
<summary>Show metrics</summary>

| Metric | Type | Labels | Category | Description | Dashboard | Since |
|---|---|---|---|---|---|---|
| `weka_client_version_info` | gauge | `server_name`, `container_id`, `container_name`, `weka_version` | posix_client | Always 1. One series per POSIX client container, carrying the WEKA version it runs. Count by weka_version for the version distribution, or filter by weka_version to list the clients running a given version. | ✅ | New |
| `weka_filesystem_capacity_bytes` | gauge | `fs_name`, `fs_id`, `capacity_type` | filesystem | Per-filesystem capacity in bytes, broken out by capacity type. | ✅ |  |
| `weka_filesystem_data_reduction_ratio` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem data reduction ratio (uncompressed bytes / compressed bytes stored on SSD). 1.0 means no reduction. | ✅ |  |
| `weka_filesystem_read_bytes_per_second` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem read throughput in bytes/sec. Value is already a rate. | ✅ |  |
| `weka_filesystem_read_latency_seconds_avg` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem average read latency in seconds. | ✅ |  |
| `weka_filesystem_read_ops_per_second` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem read IOPS. Value is already a rate. | ✅ |  |
| `weka_filesystem_snapshot_count` | gauge | `fs_name`, `fs_id` | filesystem | Number of snapshots per filesystem. | ✅ |  |
| `weka_filesystem_write_bytes_per_second` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem write throughput in bytes/sec. Value is already a rate. | ✅ |  |
| `weka_filesystem_write_latency_seconds_avg` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem average write latency in seconds. | ✅ |  |
| `weka_filesystem_write_ops_per_second` | gauge | `fs_name`, `fs_id` | filesystem | Per-filesystem write IOPS. Value is already a rate. | ✅ |  |
| `weka_posix_client_goodput_rx_ratio` | gauge | `server_name`, `container_id`, `container_name` | posix_client | Fraction of data packets received exactly once by POSIX clients running on CLIENT servers, 0 to 1. Value is already a ratio of rates. Use directly in dashboards without rate(). Does not account for dropped or corrupted packets. | ✅ | New |
| `weka_posix_client_goodput_tx_ratio` | gauge | `server_name`, `container_id`, `container_name` | posix_client | Fraction of data packets transmitted on the first attempt by POSIX clients running on CLIENT servers, 0 to 1. Value is already a ratio of rates. Use directly in dashboards without rate(). Below 1 means retransmission. | ✅ | New |
| `weka_posix_client_metadata_latency_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `op_type` | posix_client | Per-POSIX-client average metadata-op latency in seconds, by op_type. | ✅ |  |
| `weka_posix_client_metadata_ops_per_second` | gauge | `server_name`, `container_id`, `container_name`, `op_type` | posix_client | Metadata operation rate per op_type, per POSIX client. Value is already a rate. | ✅ |  |
| `weka_posix_client_read_bytes_per_second` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client read throughput in bytes/sec. | ✅ | Δ labels |
| `weka_posix_client_read_duration_seconds` | untyped | `server_name`, `container_id`, `container_name`, `le` | posix_client | Read operation duration histogram per POSIX client. le in seconds. Do not apply rate() before histogram_quantile(). | ✅ |  |
| `weka_posix_client_read_latency_no_qos_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client average read latency excluding QoS-induced delay, in seconds. | ✅ | Δ labels |
| `weka_posix_client_read_latency_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client average read latency in seconds. | ✅ | Δ labels |
| `weka_posix_client_read_ops_per_second` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client read IOPS. | ✅ | Δ labels |
| `weka_posix_client_read_qos_delay_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client average QoS throttle delay applied to read ops, in seconds. | ✅ | Δ labels |
| `weka_posix_client_read_size_bytes` | untyped | `server_name`, `container_id`, `container_name`, `le` | posix_client | Read operation size distribution per POSIX client (le in bytes). | ✅ |  |
| `weka_posix_client_write_bytes_per_second` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client write throughput in bytes/sec. | ✅ | Δ labels |
| `weka_posix_client_write_duration_seconds` | untyped | `server_name`, `container_id`, `container_name`, `le` | posix_client | Write operation duration histogram per POSIX client. le in seconds. Do not apply rate() before histogram_quantile(). | ✅ |  |
| `weka_posix_client_write_latency_no_qos_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client average write latency excluding QoS-induced delay, in seconds. | ✅ | Δ labels |
| `weka_posix_client_write_latency_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client average write latency in seconds. | ✅ | Δ labels |
| `weka_posix_client_write_ops_per_second` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client write IOPS. | ✅ | Δ labels |
| `weka_posix_client_write_qos_delay_seconds_avg` | gauge | `server_name`, `container_id`, `container_name`, `tenant`, `tenant_name` | posix_client | Per-POSIX-client average QoS throttle delay applied to write ops, in seconds. | ✅ | Δ labels |
| `weka_posix_client_write_size_bytes` | untyped | `server_name`, `container_id`, `container_name`, `le` | posix_client | Write operation size distribution per POSIX client (le in bytes). | ✅ |  |

</details>

### Endpoint `/drives` (11 metrics)

<details>
<summary>Show metrics</summary>

| Metric | Type | Labels | Category | Description | Dashboard | Since |
|---|---|---|---|---|---|---|
| `weka_drive_inactive` | gauge | `server_name`, `disk_id`, `serial`, `model`, `target_state` | drive | 1 for each inactive drive. Active drives emit no series. Alert on any series existing. | ✅ |  |
| `weka_drive_read_bytes_per_second` | gauge | `server_name`, `disk` | drive | Read throughput in bytes/sec, per drive per server. Value is already a rate. | ✅ |  |
| `weka_drive_read_latency_seconds_avg` | gauge | `server_name`, `disk` | drive | Per-drive average read latency in seconds. | ✅ |  |
| `weka_drive_read_ops_per_second` | gauge | `server_name`, `disk` | drive | Per-drive read IOPS. | ✅ |  |
| `weka_drive_smart_composite_temp_celsius` | gauge | `server_name`, `disk` | drive | NVMe SMART composite temperature per drive per server, in Celsius. | ✅ |  |
| `weka_drive_smart_critical_warnings` | gauge | `server_name`, `disk` | drive | NVMe SMART critical warning indicator, per drive per server. Non-zero indicates a SMART warning condition. | ✅ |  |
| `weka_drive_smart_media_errors` | gauge | `server_name`, `disk` | drive | NVMe SMART media error count, per drive per server. | ✅ |  |
| `weka_drive_state` | gauge | `server_name`, `disk_id`, `serial`, `model`, `status` | drive | Always 1. One series per drive, carrying the drive's server, identity and target state. Count by server_name for per-host drive inventory. | ✅ | New |
| `weka_drive_write_bytes_per_second` | gauge | `server_name`, `disk` | drive | Write throughput in bytes/sec, per drive per server. Value is already a rate. | ✅ |  |
| `weka_drive_write_latency_seconds_avg` | gauge | `server_name`, `disk` | drive | Per-drive average write latency in seconds. | ✅ |  |
| `weka_drive_write_ops_per_second` | gauge | `server_name`, `disk` | drive | Per-drive write IOPS. | ✅ |  |

</details>

### Endpoint `/quota_domains` (9 metrics)

<details>
<summary>Show metrics</summary>

| Metric | Type | Labels | Category | Description | Dashboard | Since |
|---|---|---|---|---|---|---|
| `weka_qd_hard_limit_bytes` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name`, `owner` | qd | Quota domain hard limit in bytes. No series when no hard limit is set. | ✅ | New |
| `weka_qd_read_bytes_per_second` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name` | qd | Quota domain read throughput in bytes/sec. Value is already a rate. | ✅ | Δ labels |
| `weka_qd_read_latency_seconds_avg` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name` | qd | Quota domain average read latency in seconds. | ✅ | Δ labels |
| `weka_qd_read_ops_per_second` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name` | qd | Quota domain read IOPS. Value is already a rate. | ✅ | Δ labels |
| `weka_qd_soft_limit_bytes` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name`, `owner` | qd | Quota domain soft limit in bytes. No series when no soft limit is set. | ✅ | New |
| `weka_qd_used_bytes` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name`, `owner` | qd | Bytes currently charged to the quota domain, as reported in the cluster's latest quota report. | ✅ | New |
| `weka_qd_write_bytes_per_second` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name` | qd | Quota domain write throughput in bytes/sec. Value is already a rate. | ✅ | Δ labels |
| `weka_qd_write_latency_seconds_avg` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name` | qd | Quota domain average write latency in seconds. | ✅ | Δ labels |
| `weka_qd_write_ops_per_second` | gauge | `inode`, `qd_name`, `fs_name`, `path`, `tenant`, `tenant_name` | qd | Quota domain write IOPS. Value is already a rate. | ✅ | Δ labels |

</details>
