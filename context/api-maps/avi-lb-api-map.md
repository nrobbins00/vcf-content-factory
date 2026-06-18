# Avi Load Balancer REST API Map

Produced: 2026-06-17  
Source: Live lab controller (`AVI_HOST` from `.env`) + `additional_content/apispecs.yaml` (Avi 32.1.1)  
Lab environment: 29 VSes (13 L4, 16 L7), 2 SEs, 4 tenants (admin, BoxMart, ProviderModeSEGOrg, OrgModeOrganization)

---

## Authentication

Session-based (not Basic Auth despite OpenAPI security scheme listing).

```
POST /login
Body: {"username": "<user>", "password": "<pass>"}
Response sets cookies: sessionid, csrftoken
```

All subsequent requests must include:
- `Cookie: sessionid=<x>; csrftoken=<y>`
- `X-CSRFToken: <y>`  (same token value)
- `Referer: https://<host>`

Java adapter strategy: use `okhttp3.CookieJar` + extract `csrftoken` from login response cookies, inject on every request.

---

## Multi-Tenant Handling

`X-Avi-Tenant: *` header returns objects from all tenants when issued by an admin credential.

**Confirmed behavior:**
- Without header: 7 VSes (admin tenant only)
- With `X-Avi-Tenant: *`: 29 VSes across 4 tenants
- Objects in `*` results include `tenant_ref` URL; extract tenant name from the `#<name>` fragment

**SDK strategy:** Use `X-Avi-Tenant: *` for all discovery and metrics calls. Tag every object with `Tenant` property extracted from `tenant_ref`.

---

## Object Discovery Endpoints

### Virtual Services
```
GET /api/virtualservice?page_size=200&fields=uuid,name,tenant_ref,cloud_ref,
    application_profile_ref,vip,services,type,enabled
X-Avi-Tenant: *
```
- Response: `{count: N, results: [...], next: "<url>"}` (paginated; follow `next` until absent)
- Key fields: `uuid`, `name`, `tenant_ref`, `cloud_ref`, `application_profile_ref` (URL#name), `vip[0].ip.addr`, `services[0].port`, `enabled`
- `type` field = SNI topology (`VS_TYPE_NORMAL`, `VS_TYPE_VH_PARENT`, `VS_TYPE_VH_CHILD`) — **NOT** L4/L7 discriminator

### Service Engines
```
GET /api/serviceengine?page_size=200&fields=uuid,name,tenant_ref,se_group_ref,
    ha_context_data,mgmt_ip_address
X-Avi-Tenant: *
```
- UUID format: `se-<vmac>` (e.g., `se-00505682cac1`)
- Useful properties: `name`, `se_group_ref`, `ha_context_data`, `mgmt_ip_address.addr`

### Controller Cluster
```
GET /api/cluster
```
- Returns single object (NOT paginated `{count, results}` — bare object)
- Key fields: `uuid` (e.g., `cluster-d521f3a0-9afb-499e-a4b8-1f75158049ff`), `nodes[]`
- `nodes[].name` = node IP, `nodes[].vm_uuid` = hypervisor VM UUID

### Tenants
```
GET /api/tenant?page_size=200&fields=uuid,name
```
- Response: paginated `{count, results}`

### Clouds
```
GET /api/cloud?page_size=200&fields=uuid,name,vtype
X-Avi-Tenant: *
```
- `vtype`: `CLOUD_VCENTER`, `CLOUD_NSXT`, `CLOUD_NONE`, etc.

### Pools
```
GET /api/pool?page_size=200&fields=uuid,name,tenant_ref,cloud_ref,servers
X-Avi-Tenant: *
```

### Application Profiles (required for VS classification)
```
GET /api/applicationprofile?page_size=200&fields=uuid,name,type
X-Avi-Tenant: *
```
Cache `uuid → type` at startup. Types observed in lab:
- `APPLICATION_PROFILE_TYPE_L4` — TCP/UDP virtual services
- `APPLICATION_PROFILE_TYPE_HTTP` — HTTP/HTTPS virtual services (L7)
- `APPLICATION_PROFILE_TYPE_SSL` — SSL passthrough (L4 variant)
- `APPLICATION_PROFILE_TYPE_DNS` — DNS virtual services
- `APPLICATION_PROFILE_TYPE_SYSLOG` — Syslog (L4 variant)

---

## VS L4 vs L7 Classification — CRITICAL

**`VS.type` IS NOT the L4/L7 discriminator.** It indicates SNI virtual hosting topology only.

**The correct discriminator is `ApplicationProfile.type`:**
- L4 VS (for L4 metrics): `APPLICATION_PROFILE_TYPE_L4`, `APPLICATION_PROFILE_TYPE_SSL`
- L7 VS (for L7 metrics): `APPLICATION_PROFILE_TYPE_HTTP`
- DNS VS: `APPLICATION_PROFILE_TYPE_DNS`
- Other L4-like: `APPLICATION_PROFILE_TYPE_SYSLOG`

**SDK strategy:** At discovery time, extract the ApplicationProfile UUID from `application_profile_ref`, look up `uuid → type` in the cached profile map, and stamp a `ProfileType` property on the VS object. Only request metric categories appropriate for that profile type (see metrics section below).

---

## Analytics Metrics API — `is_null` WARNING

**`is_null` is NEVER set in live responses.** The spec claims `is_null=true` for inapplicable metrics, but lab testing shows:
- L4 VS asking L7 metric: `value=0.0, is_null=<absent>`
- L7 VS asking L4 metric: `value=100.0, is_null=<absent>` (valid)
- L7 VS asking L7 metric: `value=0.0, is_null=<absent>` (valid, no traffic)

**Consequence:** The adapter CANNOT use `is_null` to skip invalid metrics. It MUST pre-classify VSes by ApplicationProfile type and only request the metric categories that apply.

---

## Analytics: Per-Entity GET

```
GET /api/analytics/metrics/<entity_type>/<uuid>?
    metric_id=<comma-separated>&step=300&limit=1
```

Entity types: `virtualservice`, `serviceengine`, `controller`

- `step` = seconds. `step=5` accepted if real-time is enabled on the object; `step=300` is the safe default (5-min rollup).
- `limit` = number of data points returned (use `limit=1` for latest-value collection)
- Controller metrics use the **cluster UUID** from `GET /api/cluster` (confirmed: `cluster-<uuid>` format works)
- SE metrics use the SE `uuid` field (confirmed: `se-<vmac>` format)

**Response structure:**
```json
{
  "step": 300,
  "start": "2026-06-17T21:25:00+00:00",
  "stop":  "2026-06-17T21:25:00+00:00",
  "entity_uuid": "<uuid>",
  "metric_entity": "VSERVER_METRICS_ENTITY",
  "series": [
    {
      "header": {"name": "l4_client.avg_bandwidth", "units": "BITS_PER_SECOND", "statistics": {...}},
      "data": [{"timestamp": "...", "value": 0.0}]
    }
  ]
}
```

Map of `units` enum → VCF Ops data type:
| Avi units | VCF Ops type |
|---|---|
| `PERCENT` | float, unit=percent |
| `BITS_PER_SECOND` | double, isRate=true |
| `PER_SECOND` | double, isRate=true |
| `MILLISECONDS` | double, unit=msec |
| `METRIC_COUNT` | double |
| `SECONDS` | double |
| `BYTES` | double |

---

## Batch Metrics Collection

```
POST /api/analytics/metrics/collection/
X-Avi-Tenant: *
Body:
{
  "metric_requests": [
    {
      "id": "caller-assigned-string",
      "entity_uuid": "<uuid>",
      "metric_entity": "VSERVER_METRICS_ENTITY",
      "metric_id": "l4_client.apdexc,l4_client.avg_bandwidth",
      "step": 300,
      "limit": 1
    },
    ...
  ]
}
```

Entity type strings: `VSERVER_METRICS_ENTITY` (VS), `SE_METRICS_ENTITY` (SE), `CONTROLLER_METRICS_ENTITY` (controller)

**Response format (confirmed):**
```json
{
  "series": {
    "<combined-ids>": {
      "<entity-uuid>": [{"header": {...}, "data": [...]}]
    }
  }
}
```

**Gotcha:** The response key is a **comma-joined string of all request `id` values** that share the same `metric_entity` type — not individual IDs. The inner dict is keyed by entity UUID. Iterate the inner dict by UUID; don't rely on matching caller `id` back to response key.

**Recommended SDK pattern:** Issue one batch POST per entity type per collection cycle (all VS metrics in one call, all SE metrics in one call, controller metrics in one call). Correlate results by entity UUID from the inner dict.

---

## Health Score API

```
GET /api/analytics/healthscore/virtualservice/<uuid>?step=300&limit=1
GET /api/analytics/healthscore/serviceengine/<uuid>?step=300&limit=1
GET /api/analytics/healthscore/pool/<uuid>?step=300&limit=1
```

Response: same `{series: [...]}` structure as metrics. Confirmed fields in `data[]`:
- `value` — composite health score (0.0–100.0)
- `performance_value` — uint32 performance component
- `reason` — string explanation (may be empty for healthy objects)

---

## P0 Metrics by Resource Kind

Derived from `additional_content/avi-metrics-ranked.csv` (troubleshooting_priority=P0).

### VirtualService (L4 — profile types: L4, SSL)
Categories to request: `L4_CLIENT`, `L4_SERVER`, `DOS`, `SOURCE_INSIGHTS`, `SERVICE_INSIGHTS`

Key P0 metrics: `l4_client.apdexc`, `l4_client.apdexrtt`, `l4_client.avg_bandwidth`, `l4_client.avg_connections_dropped`, `l4_client.avg_errored_connections`, `l4_client.avg_dos_attacks`, `l4_client.avg_dos_bandwidth`, `l4_client.avg_dos_syn_flood`, `l4_client.avg_policy_drops`, `l4_client.avg_rx_bytes_dropped`, `l4_client.avg_rx_pkts_dropped`, `l4_client.pct_connection_errors`, `l4_client.pct_connections_dos_attacks`, `l4_client.max_open_conns`, `l4_server.apdexc`, `l4_server.avg_connections_dropped`, `l4_server.avg_errored_connections`, `l4_server.avg_health_status`, `l4_server.pct_connection_errors`, `l4_server.pct_connection_saturation`, `l4_server.sum_health_check_failures`, `l4_server.avg_total_rtt`, `l4_server.avg_uptime`, `dos.avg_attack_count`, `dos.sum_attack_duration`

### VirtualService (L7 — profile type: HTTP)
All L4 metrics above PLUS categories: `L7_CLIENT`, `L7_SERVER`, `HTTP2_CLIENT`, `ICAP_STATS`, `NSXT_STATS`

Additional P0 metrics: `l7_client.apdexr`, `l7_client.avg_application_response_time`, `l7_client.avg_client_rtt`, `l7_client.avg_error_responses`, `l7_client.avg_resp_4xx`, `l7_client.avg_resp_5xx`, `l7_client.avg_ssl_errors`, `l7_client.avg_ssl_failed_connections`, `l7_client.avg_waf_attacks`, `l7_client.avg_waf_rejected`, `l7_client.pct_response_errors`, `l7_client.pct_ssl_failed_connections`, `l7_client.pct_waf_attacks`, `l7_server.apdexr`, `l7_server.avg_application_response_time`, `l7_server.avg_error_responses`, `l7_server.avg_pool_error_responses`, `l7_server.avg_resp_4xx_errors`, `l7_server.avg_resp_5xx_errors`, `l7_server.avg_resp_latency`, `l7_server.avg_timeouts`, `l7_server.pct_response_errors`, `http2_client.avg_error_responses`, `http2_client.pct_response_errors`

### ServiceEngine
Categories: `SE_STATS`, `SE_IF`, `VM_STATS`

Key P0 metrics: `se_stats.avg_cpu_usage`, `se_stats.avg_mem_usage`, `se_stats.avg_packet_buffer_usage`, `se_stats.avg_rx_bytes_dropped`, `se_stats.avg_rx_pkts_dropped`, `se_stats.avg_connections_dropped`, `se_stats.avg_dos_bandwidth`, `se_stats.pct_connections_dropped`, `se_stats.pct_rx_bytes_dropped`, `se_stats.pct_syn_cache_usage`, `se_stats.sum_connection_dropped_memory_limit`, `se_stats.sum_connection_dropped_packet_buffer_stressed`, `se_stats.sum_packet_dropped_packet_buffer_stressed`, `se_if.avg_connection_table_usage`, `se_if.avg_rx_bytes_dropped_non_vs`, `se_if.avg_rx_pkts_dropped_non_vs`, `se_if.sum_connection_dropped_syn_seen_limit`, `se_if.sum_connection_dropped_table_limit`, `vm_stats.avg_cpu_usage`, `vm_stats.avg_mem_usage`, `vm_stats.avg_uptime`, `vm_stats.avg_net_dropped`, `vm_stats.avg_net_errors_rx`, `vm_stats.avg_net_errors_tx`

### Controller
Categories: `CONTROLLER_STATS`

P0 metrics: `controller_stats.avg_cpu_usage`, `controller_stats.avg_mem_usage`, `controller_stats.avg_disk_usage`

---

## Lab Environment Summary

| Resource | Count |
|---|---|
| Tenants | 4 (admin, BoxMart, ProviderModeSEGOrg, OrgModeOrganization) |
| VSes (L4) | 13 |
| VSes (L7) | 16 |
| VSes (DNS) | 0 |
| Service Engines | 2 |
| Controller nodes | 1 |

Installed Avi solutions on VCF Ops instance (both will be replaced):
- `vcf-avi` (AviAdapter) v9.1.0.0.25407309
- `MPforNSXAdvancedLB` (NSXAdvancedLBAdapter) v9.1.0.0.25434112
