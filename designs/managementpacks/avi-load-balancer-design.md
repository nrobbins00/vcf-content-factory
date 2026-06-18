# Design Artifact: Avi Load Balancer Management Pack

## Original Request

Build a single unified Tier 2 Java SDK management pack (`AviLoadBalancer` adapter kind) that
replaces both `vcf-avi` (AviAdapter) and `MPforNSXAdvancedLB` (NSXAdvancedLBAdapter). Collect
all 143 P0 analytics metrics from the Avi controller REST API across all resource types and all
tenants. Separate L4 and L7 dashboards required.

## Tier Decision

**Tier 2 (Java SDK adapter).** Multiple Tier 2 triggers fire:

| Trigger | Evidence |
|---|---|
| Session-based auth with CSRF token injection | Login sets `sessionid` + `csrftoken` cookies; every subsequent request must inject `X-CSRFToken` header matching cookie value |
| Dynamic computed parameters | Batch metrics POST body assembles per-cycle with UUIDs discovered at runtime; controller metrics UUID resolved from `GET /api/cluster` at startup |
| Per-instance long-lived state | ApplicationProfile type cache (`uuid → type`) must survive across cycles to classify VSes without re-fetching the catalog every cycle |
| Programmatic conditional logic | VS must be pre-classified by `ApplicationProfile.type` before metrics requests are issued; `is_null` is never set so post-collection filtering is impossible |
| Nested-array iteration | Batch metrics response: `series.<combined-ids>.<entity-uuid>[]` — three-level key navigation |

Target repo: `vcf-content-factory-sdk-aviloadbalancer`

---

## Interview Answers

| Question | Answer |
|---|---|
| Adapter kind key | `AviLoadBalancer` (new, not extending AviAdapter or NSXAdvancedLBAdapter) |
| Auth scheme | Session cookie (`sessionid` + `csrftoken`); inject `X-CSRFToken` header on every request |
| Tenant scope | `X-Avi-Tenant: *` on all discovery and metrics calls |
| L4/L7 discriminator | `ApplicationProfile.type` field (NOT `VS.type`); cache at startup |
| L4 profile types | `APPLICATION_PROFILE_TYPE_L4`, `APPLICATION_PROFILE_TYPE_SSL`, `APPLICATION_PROFILE_TYPE_SYSLOG` |
| L7 profile types | `APPLICATION_PROFILE_TYPE_HTTP` |
| DNS profile types | `APPLICATION_PROFILE_TYPE_DNS` |
| `is_null` behavior | Never set in live responses — adapter must pre-classify and only request valid categories |
| Batch API | `POST /api/analytics/metrics/collection/` — one batch per entity type per cycle |
| Controller metrics UUID | Cluster UUID from `GET /api/cluster` (format: `cluster-<uuid>`) |
| Health score API | `GET /api/analytics/healthscore/<type>/<uuid>?step=300&limit=1` |
| Collection interval | 5-minute step (`step=300`, `limit=1`) for all analytics; `step=5` NOT used (only available with real-time enabled per-object) |
| ARIA_OPS stitching | None (see Stitching Decision section) |
| Dashboards required | 4: VS Health L4, VS Health L7, Service Engine Health, Controller Health |
| SE VM stitching | No — SE objects are INTERNAL; VMWARE stitching requires cross-adapter relationship toolset gap |

---

## Stitching Decision: No ARIA_OPS Stitching

SE VMs are vCenter-managed, which raises the question of stitching SE objects onto `VMWARE:VirtualMachine`.
Decision: **no stitching, all INTERNAL kinds.**

Rationale:
1. Cross-adapter VMWARE parent relationships are a known TOOLSET GAP in the factory
   (`context/mpb/mpb_relationships.md` §9). The Tier 2 SDK can theoretically emit VMWARE-parent
   relationships, but this requires design and validation effort beyond the immediate scope.
2. The SE already carries `ManagementIP` and VM UUID from the discovery response — operators can
   cross-reference manually. The Avi controller's view of the SE (analytics metrics, health score,
   SE group membership) is the primary operational concern; the vSphere view of the backing VM is
   secondary.
3. Keeping all objects INTERNAL produces a cleaner adapter-contained inventory tree with no
   dependency on the vSphere adapter being present or co-located.

If a future release wants VMWARE stitching, the SE `vm_uuid` field from `GET /api/cluster nodes[].vm_uuid`
(controller nodes) and SE discovery provides the join key to `VMWARE:VirtualMachine` `Summary|Instance UUID`.
File a TOOLSET GAP against the factory loader when ready to pursue that.

---

## Object Hierarchy

```
AviLoadBalancer Adapter Instance (type=7, synthetic)
│
├── ControllerCluster (type=1, is_world, sidecar)
│     Properties: cluster UUID, version, node count, VIP
│     Metrics: (none — metrics live on ControllerNode)
│
├── ControllerNode (type=4)
│     Properties: name, IP, role, state, version
│     Metrics: controller_stats.* (CPU, mem, disk)
│     Parent: ControllerCluster (field_match: cluster_uuid)
│
├── Tenant (type=4)
│     Properties: name, UUID, description
│     Metrics: none (classification object)
│
├── Cloud (type=4)
│     Properties: name, UUID, vtype, tenant name
│     Metrics: none (classification object)
│     Parent: Tenant (field_match: tenant_name)
│
├── ServiceEngineGroup (type=4)
│     Properties: name, UUID, HA mode, max SEs, max VS per SE
│     Metrics: none (configuration object)
│     Parent: Cloud (field_match: cloud_name)
│
├── ServiceEngine (type=4)
│     Properties: name, UUID, mgmt IP, SE group, cloud, tenant, VM UUID, enabled, HA role
│     Metrics: se_stats.*, se_if.*, vm_stats.* (all P0)
│     Health: HealthScore (total, performance, resource, security)
│     Parent: ServiceEngineGroup (field_match: se_group_name)
│
├── Pool (type=4)
│     Properties: name, UUID, cloud, tenant, LB algorithm, server count, enabled
│     Metrics: HealthScore (total, performance, resource, security)
│     Parent: Cloud (field_match: cloud_name)
│
└── VirtualService (type=4)
      Properties: name, UUID, VIP, port, cloud, tenant, SE group, enabled,
                  ApplicationProfileType (L4/L7/DNS/OTHER), PoolName, SNI type
      Metrics: l4_client.*, l4_server.*, dos.* (all VSes)
               + l7_client.*, l7_server.*, http2_client.*, icap_stats.*, nsxt_stats.* (L7 only)
               + dns_client.*, dns_server.* (DNS only)
               + service_insights.*, source_insights.* (all VSes)
               HealthScore (total, performance, resource, security)
      Parent: Cloud (field_match: cloud_name)
```

**Tree depth:** 3 levels (Cluster→Node, Tenant→Cloud→SEGroup/Pool/VS). Flat under adapter instance.

---

## Relationships

1. **ControllerCluster → ControllerNode** (field_match)
   - `parent_expression`: `ControllerCluster.Summary|ClusterUUID`
   - `child_expression`: `ControllerNode.Summary|ClusterUUID`
   - Rationale: Each node carries the cluster UUID it belongs to; stamped at discovery time.

2. **Tenant → Cloud** (field_match)
   - `parent_expression`: `Tenant.Summary|Name`
   - `child_expression`: `Cloud.Summary|TenantName`
   - Rationale: Cloud objects carry `tenant_ref` URL; extract name from `#<name>` fragment.

3. **Cloud → ServiceEngineGroup** (field_match)
   - `parent_expression`: `Cloud.Summary|Name`
   - `child_expression`: `ServiceEngineGroup.Summary|CloudName`

4. **Cloud → Pool** (field_match)
   - `parent_expression`: `Cloud.Summary|Name`
   - `child_expression`: `Pool.Summary|CloudName`

5. **Cloud → VirtualService** (field_match)
   - `parent_expression`: `Cloud.Summary|Name`
   - `child_expression`: `VirtualService.Summary|CloudName`

6. **ServiceEngineGroup → ServiceEngine** (field_match)
   - `parent_expression`: `ServiceEngineGroup.Summary|Name`
   - `child_expression`: `ServiceEngine.Summary|SEGroupName`

Note: ControllerCluster is `is_world: true` (sidecar pattern). No explicit edges from
ControllerCluster to its siblings — implicit adapter-instance parentage covers all peer objects.
ControllerNode's relationship to ControllerCluster is expressed via field_match only.

---

## Object Type Details

### ControllerCluster

- **Key:** `ControllerCluster`
- **type:** 1 (world / sidecar)
- **Identifier:** `ClusterUUID` — the `uuid` field from `GET /api/cluster` (e.g. `cluster-<uuid>`)
- **Name expression:** `"Avi Controller Cluster"` (literal, distinct from adapter instance name)
- **Source request:** `GET /api/cluster` (singleton, no pagination)
- **Icon hint:** `host_system` — controller cluster is the management plane equivalent of a server
- **Relationships:** None (sidecar — implicit parentage only)

| ResourceGroup | Key | Label | isProperty | dataType | unit | Notes |
|---|---|---|---|---|---|---|
| Summary | ClusterUUID | Cluster UUID | true | string | | identifier |
| Summary | Name | Name | true | string | | cluster name field |
| Summary | NodeCount | Node Count | false | integer | | computed from nodes[] length |
| Summary | Version | Version | true | string | | from nodes[0].version if available |

**describe.xml fragment:**
```xml
<ResourceKind key="ControllerCluster" nameKey="30" showTag="true" type="1">
  <ResourceIdentifier key="ClusterUUID" nameKey="31" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="ClusterUUID"   nameKey="31" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"          nameKey="15" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="NodeCount"     nameKey="32" dataType="integer" isProperty="false" defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="Version"       nameKey="33" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="4"/>
  </ResourceGroup>
</ResourceKind>
```

---

### ControllerNode

- **Key:** `ControllerNode`
- **type:** 4
- **Identifiers:**
  - `ClusterUUID` (identType=1) — cluster UUID, stable across reboots
  - `NodeIP` (identType=2) — management IP of node (stable; nodes[] keyed by IP)
- **Name expression:** `NodeIP` property value (or `name` field from nodes[])
- **Source request:** `GET /api/cluster` nodes[] array + analytics batch for metrics
- **Metrics source:** `POST /api/analytics/metrics/collection/` with `metric_entity: CONTROLLER_METRICS_ENTITY`, entity UUID = cluster UUID
- **Icon hint:** `host_system`

| ResourceGroup | Key | Label | isProperty | dataType | unit | isRate | Notes |
|---|---|---|---|---|---|---|---|
| Summary | ClusterUUID | Cluster UUID | true | string | | | join key to cluster |
| Summary | NodeIP | Node IP | true | string | | | node management IP |
| Summary | NodeName | Node Name | true | string | | | nodes[].name |
| Summary | Role | Role | true | string | | | CLUSTER_LEADER / CLUSTER_FOLLOWER |
| Summary | State | State | true | string | | | nodes[].state if available |
| ControllerStats | AvgCpuUsage | CPU Usage | false | double | percent | false | controller_stats.avg_cpu_usage |
| ControllerStats | AvgMemUsage | Memory Usage | false | double | percent | false | controller_stats.avg_mem_usage |
| ControllerStats | AvgDiskUsage | Disk Usage | false | double | percent | false | controller_stats.avg_disk_usage |

**describe.xml fragment:**
```xml
<ResourceKind key="ControllerNode" nameKey="40" showTag="true" type="4">
  <ResourceIdentifier key="ClusterUUID" nameKey="31" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceIdentifier key="NodeIP" nameKey="41" type="string"
                      required="true" dispOrder="2" identType="2"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="ClusterUUID" nameKey="31" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="NodeIP"      nameKey="41" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="NodeName"    nameKey="42" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="Role"        nameKey="43" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="4"/>
    <ResourceAttribute key="State"       nameKey="44" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="5"/>
  </ResourceGroup>
  <ResourceGroup key="ControllerStats" nameKey="50" instanced="false">
    <ResourceAttribute key="AvgCpuUsage"  nameKey="51" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="1"/>
    <ResourceAttribute key="AvgMemUsage"  nameKey="52" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="2"/>
    <ResourceAttribute key="AvgDiskUsage" nameKey="53" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="3"/>
  </ResourceGroup>
</ResourceKind>
```

**Implementation note:** The controller analytics API uses the cluster UUID as the entity UUID
(not per-node). In a single-node lab this is unambiguous. In a multi-node cluster all nodes share
the same analytics entity, so the adapter should stamp the same metric values on all ControllerNode
objects belonging to that cluster. This matches the NSXAdvancedLBAdapter pattern. If per-node
metrics become available in a future Avi release, the entity UUID path would change to a per-node
format.

---

### Tenant

- **Key:** `Tenant`
- **type:** 4
- **Identifier:** `TenantUUID` (identType=1) — `uuid` field from `GET /api/tenant`
- **Name expression:** `Name` property
- **Source request:** `GET /api/tenant?page_size=200&fields=uuid,name`
- **Icon hint:** `network` — tenant is an administrative domain/grouping
- **Metrics:** None (classification/grouping object)

| ResourceGroup | Key | Label | isProperty | dataType | Notes |
|---|---|---|---|---|---|
| Summary | TenantUUID | UUID | true | string | identifier |
| Summary | Name | Name | true | string | tenant name |

**describe.xml fragment:**
```xml
<ResourceKind key="Tenant" nameKey="60" showTag="true" type="4">
  <ResourceIdentifier key="TenantUUID" nameKey="61" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="TenantUUID" nameKey="61" dataType="string" isProperty="true" defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"       nameKey="15" dataType="string" isProperty="true" defaultMonitored="true" dashboardOrder="2"/>
  </ResourceGroup>
</ResourceKind>
```

---

### Cloud

- **Key:** `Cloud`
- **type:** 4
- **Identifier:** `CloudUUID` (identType=1) — `uuid` from `GET /api/cloud`
- **Name expression:** `Name` property
- **Source request:** `GET /api/cloud?page_size=200&fields=uuid,name,vtype&X-Avi-Tenant:*`
- **Icon hint:** `world` — cloud is the infrastructure container
- **Metrics:** None

| ResourceGroup | Key | Label | isProperty | dataType | Notes |
|---|---|---|---|---|---|
| Summary | CloudUUID | UUID | true | string | identifier |
| Summary | Name | Name | true | string | |
| Summary | VType | Cloud Type | true | string | CLOUD_VCENTER / CLOUD_NSXT / CLOUD_NONE etc. |
| Summary | TenantName | Tenant | true | string | extracted from tenant_ref #fragment; join key to Tenant |

**describe.xml fragment:**
```xml
<ResourceKind key="Cloud" nameKey="70" showTag="true" type="4">
  <ResourceIdentifier key="CloudUUID" nameKey="71" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="CloudUUID"  nameKey="71" dataType="string" isProperty="true" defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"       nameKey="15" dataType="string" isProperty="true" defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="VType"      nameKey="72" dataType="string" isProperty="true" defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="TenantName" nameKey="73" dataType="string" isProperty="true" defaultMonitored="true" dashboardOrder="4"/>
  </ResourceGroup>
</ResourceKind>
```

---

### ServiceEngineGroup

- **Key:** `ServiceEngineGroup`
- **type:** 4
- **Identifier:** `SEGroupUUID` (identType=1) — `uuid` from `GET /api/serviceenginegroup`
- **Name expression:** `Name` property
- **Source request:** `GET /api/serviceenginegroup?page_size=200&fields=uuid,name,cloud_ref,tenant_ref,ha_mode,max_se,max_vs_per_se`
- **Icon hint:** `gateway` — SE group is a logical HA/placement domain for load balancers
- **Metrics:** None (configuration object; capacity properties are sufficient)

| ResourceGroup | Key | Label | isProperty | dataType | Notes |
|---|---|---|---|---|---|
| Summary | SEGroupUUID | UUID | true | string | identifier |
| Summary | Name | Name | true | string | |
| Summary | CloudName | Cloud | true | string | extracted from cloud_ref #fragment; join key |
| Summary | TenantName | Tenant | true | string | extracted from tenant_ref #fragment |
| Summary | HAMode | HA Mode | true | string | LEGACY_ACTIVE_STANDBY / ELASTIC_N_PLUS_M_BUFFER / etc. |
| Summary | MaxSE | Max SEs | true | integer | max_se field |
| Summary | MaxVSPerSE | Max VS per SE | true | integer | max_vs_per_se field |

**describe.xml fragment:**
```xml
<ResourceKind key="ServiceEngineGroup" nameKey="80" showTag="true" type="4">
  <ResourceIdentifier key="SEGroupUUID" nameKey="81" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="SEGroupUUID"  nameKey="81" dataType="string"  isProperty="true" defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"         nameKey="15" dataType="string"  isProperty="true" defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="CloudName"    nameKey="73" dataType="string"  isProperty="true" defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="TenantName"   nameKey="73" dataType="string"  isProperty="true" defaultMonitored="true" dashboardOrder="4"/>
    <ResourceAttribute key="HAMode"       nameKey="82" dataType="string"  isProperty="true" defaultMonitored="true" dashboardOrder="5"/>
    <ResourceAttribute key="MaxSE"        nameKey="83" dataType="integer" isProperty="true" defaultMonitored="true" dashboardOrder="6"/>
    <ResourceAttribute key="MaxVSPerSE"   nameKey="84" dataType="integer" isProperty="true" defaultMonitored="true" dashboardOrder="7"/>
  </ResourceGroup>
</ResourceKind>
```

---

### ServiceEngine

- **Key:** `ServiceEngine`
- **type:** 4
- **Identifier:** `SEUUID` (identType=1) — `uuid` field from SE discovery (format: `se-<vmac>`)
- **Name expression:** `Name` property
- **Source request(s):**
  - Discovery: `GET /api/serviceengine?page_size=200&fields=uuid,name,tenant_ref,se_group_ref,mgmt_ip_address,cloud_ref`
  - Metrics: `POST /api/analytics/metrics/collection/` with `metric_entity: SE_METRICS_ENTITY`
  - Health score: `GET /api/analytics/healthscore/serviceengine/<uuid>?step=300&limit=1`
- **Icon hint:** `host_system` — service engine is a virtual appliance running the data plane

| ResourceGroup | Key | Label | isProperty | dataType | unit | isRate | Avi metric |
|---|---|---|---|---|---|---|---|
| Summary | SEUUID | UUID | true | string | | | discovery |
| Summary | Name | Name | true | string | | | discovery |
| Summary | ManagementIP | Mgmt IP | true | string | | | mgmt_ip_address.addr |
| Summary | SEGroupName | SE Group | true | string | | | se_group_ref #fragment; join key |
| Summary | CloudName | Cloud | true | string | | | cloud_ref #fragment |
| Summary | TenantName | Tenant | true | string | | | tenant_ref #fragment |
| Summary | Enabled | Enabled | true | string | | | enabled field |
| HealthScore | TotalScore | Health Score | false | double | | | healthscore value |
| HealthScore | PerformanceScore | Performance Score | false | double | | | healthscore performance_value |
| HealthScore | HealthReason | Health Reason | true | string | | | healthscore reason |
| SEStats | AvgCpuUsage | CPU Usage | false | double | percent | false | se_stats.avg_cpu_usage |
| SEStats | AvgMemUsage | Memory Usage | false | double | percent | false | se_stats.avg_mem_usage |
| SEStats | AvgPacketBufferUsage | Packet Buffer Usage | false | double | percent | false | se_stats.avg_packet_buffer_usage |
| SEStats | AvgConnectionMemUsage | Connection Mem Usage | false | double | percent | false | se_stats.avg_connection_mem_usage |
| SEStats | AvgRxBytesDropped | RX Bytes Dropped | false | double | | true | se_stats.avg_rx_bytes_dropped |
| SEStats | AvgRxPktsDropped | RX Pkts Dropped | false | double | | true | se_stats.avg_rx_pkts_dropped |
| SEStats | PctConnectionsDropped | Connections Dropped % | false | double | percent | false | se_stats.pct_connections_dropped |
| SEStats | PctRxBytesDropped | RX Bytes Dropped % | false | double | percent | false | se_stats.pct_rx_bytes_dropped |
| SEStats | PctRxPktsDropped | RX Pkts Dropped % | false | double | percent | false | se_stats.pct_rx_pkts_dropped |
| SEStats | PctSynCacheUsage | SYN Cache Usage | false | double | percent | false | se_stats.pct_syn_cache_usage |
| SEStats | AvgConnectionsDropped | Connections Dropped | false | double | | true | se_stats.avg_connections_dropped |
| SEStats | AvgDosBandwidth | DoS Bandwidth | false | double | | true | se_stats.avg_dos_bandwidth |
| SEStats | SumConnectionDroppedMemLimit | Conn Drop Mem Limit | false | double | | false | se_stats.sum_connection_dropped_memory_limit |
| SEStats | SumConnectionDroppedPktBufferStressed | Conn Drop Pkt Buffer | false | double | | false | se_stats.sum_connection_dropped_packet_buffer_stressed |
| SEStats | SumPacketDroppedPktBufferStressed | Pkt Drop Pkt Buffer | false | double | | false | se_stats.sum_packet_dropped_packet_buffer_stressed |
| SEStats | SumMbstatsPktbufAllocFailures | Pkt Buf Alloc Fail | false | double | | false | se_stats.sum_mbstats_pktbuf_allocation_failures |
| SEStats | SumPacketBufferAllocFailure | Pkt Buf Alloc Fail 2 | false | double | | false | se_stats.sum_packet_buffer_allocation_failure |
| SEIf | AvgConnectionTableUsage | Connection Table Usage | false | double | percent | false | se_if.avg_connection_table_usage |
| SEIf | AvgRxBytesDroppedNonVs | Non-VS RX Bytes Dropped | false | double | | true | se_if.avg_rx_bytes_dropped_non_vs |
| SEIf | AvgRxPktsDroppedNonVs | Non-VS RX Pkts Dropped | false | double | | true | se_if.avg_rx_pkts_dropped_non_vs |
| SEIf | SumConnectionDroppedSynSeenLimit | SYN Seen Limit Drops | false | double | | false | se_if.sum_connection_dropped_syn_seen_limit |
| SEIf | SumConnectionDroppedTableLimit | Table Limit Drops | false | double | | false | se_if.sum_connection_dropped_table_limit |
| SEIf | SumFlowConnThrottled | Flow Conn Throttled | false | double | | false | se_if.sum_flow_conn_throttled |
| VMStats | VmAvgCpuUsage | VM CPU Usage | false | double | percent | false | vm_stats.avg_cpu_usage |
| VMStats | VmAvgMemUsage | VM Memory Usage | false | double | percent | false | vm_stats.avg_mem_usage |
| VMStats | VmAvgUptime | VM Uptime | false | double | percent | false | vm_stats.avg_uptime |
| VMStats | VmAvgNetDropped | VM Net Dropped | false | double | | true | vm_stats.avg_net_dropped |
| VMStats | VmAvgNetDroppedRx | VM Net Drop RX | false | double | | true | vm_stats.avg_net_dropped_rx |
| VMStats | VmAvgNetDroppedTx | VM Net Drop TX | false | double | | true | vm_stats.avg_net_dropped_tx |
| VMStats | VmAvgNetErrorsRx | VM Net Errors RX | false | double | | true | vm_stats.avg_net_errors_rx |
| VMStats | VmAvgNetErrorsTx | VM Net Errors TX | false | double | | true | vm_stats.avg_net_errors_tx |

**describe.xml fragment:**
```xml
<ResourceKind key="ServiceEngine" nameKey="90" showTag="true" type="4">
  <ResourceIdentifier key="SEUUID" nameKey="91" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="SEUUID"      nameKey="91" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"        nameKey="15" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="ManagementIP" nameKey="92" dataType="string" isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="SEGroupName" nameKey="93" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="4"/>
    <ResourceAttribute key="CloudName"   nameKey="73" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="5"/>
    <ResourceAttribute key="TenantName"  nameKey="73" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="6"/>
    <ResourceAttribute key="Enabled"     nameKey="94" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="7"/>
  </ResourceGroup>
  <ResourceGroup key="HealthScore" nameKey="100" instanced="false">
    <ResourceAttribute key="TotalScore"       nameKey="101" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="PerformanceScore" nameKey="102" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="HealthReason"     nameKey="103" dataType="string" isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
  </ResourceGroup>
  <ResourceGroup key="SEStats" nameKey="110" instanced="false">
    <ResourceAttribute key="AvgCpuUsage"                        nameKey="111" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="1"/>
    <ResourceAttribute key="AvgMemUsage"                        nameKey="112" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="2"/>
    <ResourceAttribute key="AvgPacketBufferUsage"               nameKey="113" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="3"/>
    <ResourceAttribute key="AvgConnectionMemUsage"              nameKey="114" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="4"/>
    <ResourceAttribute key="AvgRxBytesDropped"                  nameKey="115" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"           dashboardOrder="5"/>
    <ResourceAttribute key="AvgRxPktsDropped"                   nameKey="116" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"           dashboardOrder="6"/>
    <ResourceAttribute key="AvgConnectionsDropped"              nameKey="117" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"           dashboardOrder="7"/>
    <ResourceAttribute key="AvgDosBandwidth"                    nameKey="118" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" unit="bps" dashboardOrder="8"/>
    <ResourceAttribute key="PctConnectionsDropped"              nameKey="119" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="9"/>
    <ResourceAttribute key="PctRxBytesDropped"                  nameKey="120" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="10"/>
    <ResourceAttribute key="PctRxPktsDropped"                   nameKey="121" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="11"/>
    <ResourceAttribute key="PctSynCacheUsage"                   nameKey="122" dataType="double" isProperty="false" defaultMonitored="true" unit="percent"          dashboardOrder="12"/>
    <ResourceAttribute key="SumConnectionDroppedMemLimit"       nameKey="123" dataType="double" isProperty="false" defaultMonitored="true"                         dashboardOrder="13"/>
    <ResourceAttribute key="SumConnectionDroppedPktBufferStressed" nameKey="124" dataType="double" isProperty="false" defaultMonitored="true"                     dashboardOrder="14"/>
    <ResourceAttribute key="SumPacketDroppedPktBufferStressed"  nameKey="125" dataType="double" isProperty="false" defaultMonitored="true"                         dashboardOrder="15"/>
    <ResourceAttribute key="SumMbstatsPktbufAllocFailures"      nameKey="126" dataType="double" isProperty="false" defaultMonitored="true"                         dashboardOrder="16"/>
    <ResourceAttribute key="SumPacketBufferAllocFailure"        nameKey="127" dataType="double" isProperty="false" defaultMonitored="true"                         dashboardOrder="17"/>
  </ResourceGroup>
  <ResourceGroup key="SEIf" nameKey="130" instanced="false">
    <ResourceAttribute key="AvgConnectionTableUsage"          nameKey="131" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="1"/>
    <ResourceAttribute key="AvgRxBytesDroppedNonVs"          nameKey="132" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="2"/>
    <ResourceAttribute key="AvgRxPktsDroppedNonVs"           nameKey="133" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="3"/>
    <ResourceAttribute key="SumConnectionDroppedSynSeenLimit" nameKey="134" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="4"/>
    <ResourceAttribute key="SumConnectionDroppedTableLimit"   nameKey="135" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="5"/>
    <ResourceAttribute key="SumFlowConnThrottled"             nameKey="136" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="6"/>
  </ResourceGroup>
  <ResourceGroup key="VMStats" nameKey="140" instanced="false">
    <ResourceAttribute key="VmAvgCpuUsage"    nameKey="141" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="1"/>
    <ResourceAttribute key="VmAvgMemUsage"    nameKey="142" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="2"/>
    <ResourceAttribute key="VmAvgUptime"      nameKey="143" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="3"/>
    <ResourceAttribute key="VmAvgNetDropped"  nameKey="144" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="4"/>
    <ResourceAttribute key="VmAvgNetDroppedRx" nameKey="145" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="5"/>
    <ResourceAttribute key="VmAvgNetDroppedTx" nameKey="146" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="6"/>
    <ResourceAttribute key="VmAvgNetErrorsRx" nameKey="147" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="7"/>
    <ResourceAttribute key="VmAvgNetErrorsTx" nameKey="148" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="8"/>
  </ResourceGroup>
</ResourceKind>
```

---

### Pool

- **Key:** `Pool`
- **type:** 4
- **Identifier:** `PoolUUID` (identType=1) — `uuid` from `GET /api/pool`
- **Name expression:** `Name` property
- **Source request(s):**
  - Discovery: `GET /api/pool?page_size=200&fields=uuid,name,tenant_ref,cloud_ref,servers,lb_algorithm`
  - Health score: `GET /api/analytics/healthscore/pool/<uuid>?step=300&limit=1`
- **Icon hint:** `gateway` — pool represents a server group behind the load balancer
- **Metrics note:** The Pool analytics entity type is NOT in the batch API's supported
  `metric_entity` values (`VSERVER_METRICS_ENTITY`, `SE_METRICS_ENTITY`, `CONTROLLER_METRICS_ENTITY`).
  Pool health is collected via health score API only. Pool-level L4/L7 metrics (`l4_server.*`,
  `l7_server.*`) are collected at the VS level and reflect the VS's associated pool(s).

| ResourceGroup | Key | Label | isProperty | dataType | Notes |
|---|---|---|---|---|---|
| Summary | PoolUUID | UUID | true | string | identifier |
| Summary | Name | Name | true | string | |
| Summary | CloudName | Cloud | true | string | cloud_ref #fragment; join key |
| Summary | TenantName | Tenant | true | string | tenant_ref #fragment |
| Summary | LbAlgorithm | LB Algorithm | true | string | lb_algorithm field |
| Summary | ServerCount | Server Count | false | integer | length of servers[] |
| HealthScore | TotalScore | Health Score | false | double | healthscore value |
| HealthScore | PerformanceScore | Performance Score | false | double | healthscore performance_value |
| HealthScore | HealthReason | Health Reason | true | string | healthscore reason |

**describe.xml fragment:**
```xml
<ResourceKind key="Pool" nameKey="150" showTag="true" type="4">
  <ResourceIdentifier key="PoolUUID" nameKey="151" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="PoolUUID"    nameKey="151" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"        nameKey="15"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="CloudName"   nameKey="73"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="TenantName"  nameKey="73"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="4"/>
    <ResourceAttribute key="LbAlgorithm" nameKey="152" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="5"/>
    <ResourceAttribute key="ServerCount" nameKey="153" dataType="integer" isProperty="false" defaultMonitored="true" dashboardOrder="6"/>
  </ResourceGroup>
  <ResourceGroup key="HealthScore" nameKey="100" instanced="false">
    <ResourceAttribute key="TotalScore"       nameKey="101" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="PerformanceScore" nameKey="102" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="HealthReason"     nameKey="103" dataType="string" isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
  </ResourceGroup>
</ResourceKind>
```

---

### VirtualService

- **Key:** `VirtualService`
- **type:** 4
- **Identifier:** `VSUUID` (identType=1) — `uuid` from `GET /api/virtualservice`
- **Name expression:** `Name` property
- **Source request(s):**
  - Discovery: `GET /api/virtualservice?page_size=200&fields=uuid,name,tenant_ref,cloud_ref,application_profile_ref,vip,services,type,enabled`
  - Application profile cache: `GET /api/applicationprofile?page_size=200&fields=uuid,name,type`
    (fetched at startup, cached for the session lifetime; refreshed every N cycles or on miss)
  - Metrics (L4 VSes): `POST /api/analytics/metrics/collection/` with `metric_entity: VSERVER_METRICS_ENTITY`, L4 metric IDs
  - Metrics (L7 VSes): `POST /api/analytics/metrics/collection/` with `metric_entity: VSERVER_METRICS_ENTITY`, L4 + L7 metric IDs
  - Metrics (DNS VSes): `POST /api/analytics/metrics/collection/` with DNS metric IDs
  - Health score: `GET /api/analytics/healthscore/virtualservice/<uuid>?step=300&limit=1`
- **Icon hint:** `switch` — virtual service is the logical load-balancing endpoint (closest fit: network forwarding device)

**Classification logic (CRITICAL):**

```
At discovery time, for each VS:
  1. Extract profile_uuid from application_profile_ref URL (last path segment before '#')
  2. Look up profile_uuid in ApplicationProfile cache → get type string
  3. Stamp ApplicationProfileType property on VS object:
     - APPLICATION_PROFILE_TYPE_L4     → "L4"
     - APPLICATION_PROFILE_TYPE_SSL    → "L4"  (SSL passthrough is L4-class)
     - APPLICATION_PROFILE_TYPE_SYSLOG → "L4"
     - APPLICATION_PROFILE_TYPE_HTTP   → "L7"
     - APPLICATION_PROFILE_TYPE_DNS    → "DNS"
     - anything else                   → "OTHER" (collect L4 metrics only)
  4. At metrics time, split VS UUID list by ApplicationProfileType:
     - L4 batch:  all "L4" and "OTHER" UUIDs → L4_CLIENT + L4_SERVER + DOS metric IDs
     - L7 batch:  all "L7" UUIDs → L4_CLIENT + L4_SERVER + DOS + L7_CLIENT + L7_SERVER +
                                    HTTP2_CLIENT + ICAP_STATS + NSXT_STATS metric IDs
     - DNS batch: all "DNS" UUIDs → DNS_CLIENT + DNS_SERVER metric IDs
  5. Issue separate POST requests per batch (3 possible batches per cycle).
```

**Properties:**

| ResourceGroup | Key | Label | isProperty | dataType | Notes |
|---|---|---|---|---|---|
| Summary | VSUUID | UUID | true | string | identifier |
| Summary | Name | Name | true | string | |
| Summary | VIP | VIP Address | true | string | vip[0].ip.addr |
| Summary | Port | Port | true | string | services[0].port |
| Summary | CloudName | Cloud | true | string | cloud_ref #fragment; join key |
| Summary | TenantName | Tenant | true | string | tenant_ref #fragment |
| Summary | Enabled | Enabled | true | string | enabled field |
| Summary | ApplicationProfileType | Profile Type | true | string | L4 / L7 / DNS / OTHER; computed at discovery |
| Summary | SNIType | SNI Topology | true | string | VS.type field (VS_TYPE_NORMAL / VH_PARENT / VH_CHILD) |
| Summary | PoolName | Pool | true | string | pool_ref #fragment if present |

**Metrics — All VSes (L4 + L7 + DNS):**

| ResourceGroup | Key | Avi metric_id | dataType | unit | isRate |
|---|---|---|---|---|---|
| HealthScore | TotalScore | healthscore value | double | | false |
| HealthScore | PerformanceScore | healthscore performance_value | double | | false |
| HealthScore | HealthReason | healthscore reason | string (property) | | |
| L4Client | ApdexC | l4_client.apdexc | double | | false |
| L4Client | ApdexRtt | l4_client.apdexrtt | double | | false |
| L4Client | AvgBandwidth | l4_client.avg_bandwidth | double | bps | true |
| L4Client | AvgConnectionsDropped | l4_client.avg_connections_dropped | double | | true |
| L4Client | AvgErroredConnections | l4_client.avg_errored_connections | double | | true |
| L4Client | AvgDosAttacks | l4_client.avg_dos_attacks | double | | true |
| L4Client | AvgDosBandwidth | l4_client.avg_dos_bandwidth | double | bps | true |
| L4Client | AvgDosSynFlood | l4_client.avg_dos_syn_flood | double | | true |
| L4Client | AvgApplicationDosAttacks | l4_client.avg_application_dos_attacks | double | | true |
| L4Client | AvgNetworkDosAttacks | l4_client.avg_network_dos_attacks | double | | true |
| L4Client | AvgDosAppError | l4_client.avg_dos_app_error | double | | true |
| L4Client | AvgDosSslError | l4_client.avg_dos_ssl_error | double | | true |
| L4Client | AvgPolicyDrops | l4_client.avg_policy_drops | double | | true |
| L4Client | AvgRxBytesDropped | l4_client.avg_rx_bytes_dropped | double | | true |
| L4Client | AvgRxPktsDropped | l4_client.avg_rx_pkts_dropped | double | | true |
| L4Client | AvgLossyConnections | l4_client.avg_lossy_connections | double | | true |
| L4Client | AvgTotalRtt | l4_client.avg_total_rtt | double | msec | false |
| L4Client | MaxOpenConns | l4_client.max_open_conns | double | | false |
| L4Client | PctConnectionErrors | l4_client.pct_connection_errors | double | percent | false |
| L4Client | PctConnectionsDosAttacks | l4_client.pct_connections_dos_attacks | double | percent | false |
| L4Client | PctApplicationDosAttacks | l4_client.pct_application_dos_attacks | double | percent | false |
| L4Client | PctDosBandwidth | l4_client.pct_dos_bandwidth | double | percent | false |
| L4Client | PctDosRxBytes | l4_client.pct_dos_rx_bytes | double | percent | false |
| L4Client | PctPktsDosAttacks | l4_client.pct_pkts_dos_attacks | double | percent | false |
| L4Client | PctPolicyDrops | l4_client.pct_policy_drops | double | percent | false |
| L4Client | SumConnectionDroppedUserLimit | l4_client.sum_connection_dropped_user_limit | double | | false |
| L4Client | SumPacketDroppedUserBandwidthLimit | l4_client.sum_packet_dropped_user_bandwidth_limit | double | | false |
| L4Client | SumConnectionErrors | l4_client.sum_connection_errors | double | | false |
| L4Server | ApdexC | l4_server.apdexc | double | | false |
| L4Server | AvgConnectionsDropped | l4_server.avg_connections_dropped | double | | true |
| L4Server | AvgErroredConnections | l4_server.avg_errored_connections | double | | true |
| L4Server | AvgHealthStatus | l4_server.avg_health_status | double | | false |
| L4Server | AvgPoolErroredConnections | l4_server.avg_pool_errored_connections | double | | true |
| L4Server | AvgLossyConnections | l4_server.avg_lossy_connections | double | | true |
| L4Server | AvgTotalRtt | l4_server.avg_total_rtt | double | msec | false |
| L4Server | AvgUptime | l4_server.avg_uptime | double | percent | false |
| L4Server | AvgServerUptime | l4_server.avg_server_uptime | double | percent | false |
| L4Server | PctConnectionErrors | l4_server.pct_connection_errors | double | percent | false |
| L4Server | PctConnectionSaturation | l4_server.pct_connection_saturation | double | percent | false |
| L4Server | SumHealthCheckFailures | l4_server.sum_health_check_failures | double | | false |
| L4Server | SumConnectionErrors | l4_server.sum_connection_errors | double | | false |
| L4Server | SumConnectionsDropped | l4_server.sum_connections_dropped | double | | false |
| L4Server | SumLbFailCount | l4_server.sum_lb_fail_count | double | | false |
| Dos | AvgAttackCount | dos.avg_attack_count | double | | true |
| Dos | SumAttackDuration | dos.sum_attack_duration | double | sec | false |
| ServiceInsights | AvgDroppedConns | service_insights.avg_dropped_conns | double | | true |
| ServiceInsights | AvgErrorResponses | service_insights.avg_error_responses | double | | true |
| ServiceInsights | AvgHttpTimeout | service_insights.avg_http_timeout | double | | true |
| SourceInsights | AvgDroppedConns | source_insights.avg_dropped_conns | double | | true |
| SourceInsights | AvgErrorResponses | source_insights.avg_error_responses | double | | true |
| SourceInsights | AvgWafAttacks | source_insights.avg_waf_attacks | double | | true |
| SourceInsights | AvgWafRejected | source_insights.avg_waf_rejected | double | | true |
| SourceInsights | AvgHttpTimeout | source_insights.avg_http_timeout | double | | true |

**Metrics — L7 VSes only (ApplicationProfileType = "L7"):**

| ResourceGroup | Key | Avi metric_id | dataType | unit | isRate |
|---|---|---|---|---|---|
| L7Client | ApdexR | l7_client.apdexr | double | | false |
| L7Client | AvgApplicationResponseTime | l7_client.avg_application_response_time | double | msec | false |
| L7Client | AvgClientRtt | l7_client.avg_client_rtt | double | msec | false |
| L7Client | AvgClientTxnLatency | l7_client.avg_client_txn_latency | double | msec | false |
| L7Client | AvgServerRtt | l7_client.avg_server_rtt | double | msec | false |
| L7Client | AvgWaitingTime | l7_client.avg_waiting_time | double | msec | false |
| L7Client | AvgTotalRequests | l7_client.avg_total_requests | double | | true |
| L7Client | AvgErrorResponses | l7_client.avg_error_responses | double | | true |
| L7Client | AvgResp4xxAviErrors | l7_client.avg_resp_4xx_avi_errors | double | | true |
| L7Client | AvgResp5xxAviErrors | l7_client.avg_resp_5xx_avi_errors | double | | true |
| L7Client | AvgResp4xx | l7_client.avg_resp_4xx | double | | true |
| L7Client | AvgResp5xx | l7_client.avg_resp_5xx | double | | true |
| L7Client | AvgSslErrors | l7_client.avg_ssl_errors | double | | true |
| L7Client | AvgSslFailedConnections | l7_client.avg_ssl_failed_connections | double | | true |
| L7Client | AvgSslHandshakeNetworkErrors | l7_client.avg_ssl_handshake_network_errors | double | | true |
| L7Client | AvgSslHandshakeProtocolErrors | l7_client.avg_ssl_handshake_protocol_errors | double | | true |
| L7Client | AvgWafAttacks | l7_client.avg_waf_attacks | double | | true |
| L7Client | AvgWafRejected | l7_client.avg_waf_rejected | double | | true |
| L7Client | AvgFrustratedResponses | l7_client.avg_frustrated_responses | double | | true |
| L7Client | PctResponseErrors | l7_client.pct_response_errors | double | percent | false |
| L7Client | PctSslFailedConnections | l7_client.pct_ssl_failed_connections | double | percent | false |
| L7Client | PctWafAttacks | l7_client.pct_waf_attacks | double | percent | false |
| L7Client | PctWafRejected | l7_client.pct_waf_rejected | double | percent | false |
| L7Client | SumErrors | l7_client.sum_errors | double | | false |
| L7Server | ApdexR | l7_server.apdexr | double | | false |
| L7Server | AvgApplicationResponseTime | l7_server.avg_application_response_time | double | msec | false |
| L7Server | AvgErrorResponses | l7_server.avg_error_responses | double | | true |
| L7Server | AvgPoolErrorResponses | l7_server.avg_pool_error_responses | double | | true |
| L7Server | AvgResp4xxErrors | l7_server.avg_resp_4xx_errors | double | | true |
| L7Server | AvgResp5xxErrors | l7_server.avg_resp_5xx_errors | double | | true |
| L7Server | AvgRespLatency | l7_server.avg_resp_latency | double | msec | false |
| L7Server | AvgServerUptime | l7_server.avg_server_uptime | double | percent | false |
| L7Server | AvgTimeouts | l7_server.avg_timeouts | double | | true |
| L7Server | AvgFrustratedResponses | l7_server.avg_frustrated_responses | double | | true |
| L7Server | PctResponseErrors | l7_server.pct_response_errors | double | percent | false |
| L7Server | SumLbFailCount | l7_server.sum_lb_fail_count | double | | false |
| Http2Client | AvgErrorResponses | http2_client.avg_error_responses | double | | true |
| Http2Client | AvgResp4xxAviErrors | http2_client.avg_resp_4xx_avi_errors | double | | true |
| Http2Client | AvgResp5xxAviErrors | http2_client.avg_resp_5xx_avi_errors | double | | true |
| Http2Client | PctResponseErrors | http2_client.pct_response_errors | double | percent | false |
| IcapStats | AvgError | icap_stats.avg_error | double | | true |
| IcapStats | AvgInternalError | icap_stats.avg_internal_error | double | | true |
| IcapStats | AvgServerError | icap_stats.avg_server_error | double | | true |
| IcapStats | PctError | icap_stats.pct_error | double | percent | false |
| IcapStats | PctInternalError | icap_stats.pct_internal_error | double | percent | false |
| NsxtStats | AvgErrors | nsxt_stats.avg_errors | double | | false |

**Metrics — DNS VSes only (ApplicationProfileType = "DNS"):**

| ResourceGroup | Key | Avi metric_id | dataType | unit | isRate |
|---|---|---|---|---|---|
| DnsClient | AvgAviErrors | dns_client.avg_avi_errors | double | | true |
| DnsClient | AvgErroredQueries | dns_client.avg_errored_queries | double | | true |
| DnsClient | AvgTcpPassthroughErrors | dns_client.avg_tcp_passthrough_errors | double | | true |
| DnsClient | AvgUdpPassthroughErrors | dns_client.avg_udp_passthrough_errors | double | | true |
| DnsClient | PctErroredQueries | dns_client.pct_errored_queries | double | percent | false |
| DnsClient | AvgDomainLookupFailures | dns_client.avg_domain_lookup_failures | double | | true |
| DnsClient | AvgGslbpoolMemberNotAvailable | dns_client.avg_gslbpool_member_not_available | double | | true |
| DnsServer | AvgErroredQueries | dns_server.avg_errored_queries | double | | true |
| DnsServer | PctErroredQueries | dns_server.pct_errored_queries | double | percent | false |

**describe.xml fragment (all ResourceGroups):**
```xml
<ResourceKind key="VirtualService" nameKey="160" showTag="true" type="4">
  <ResourceIdentifier key="VSUUID" nameKey="161" type="string"
                      required="true" dispOrder="1" identType="1"/>
  <ResourceGroup key="Summary" nameKey="11" instanced="false">
    <ResourceAttribute key="VSUUID"                nameKey="161" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="Name"                  nameKey="15"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="VIP"                   nameKey="162" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
    <ResourceAttribute key="Port"                  nameKey="163" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="4"/>
    <ResourceAttribute key="CloudName"             nameKey="73"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="5"/>
    <ResourceAttribute key="TenantName"            nameKey="73"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="6"/>
    <ResourceAttribute key="Enabled"               nameKey="94"  dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="7"/>
    <ResourceAttribute key="ApplicationProfileType" nameKey="164" dataType="string" isProperty="true"  defaultMonitored="true" dashboardOrder="8"/>
    <ResourceAttribute key="SNIType"               nameKey="165" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="9"/>
    <ResourceAttribute key="PoolName"              nameKey="166" dataType="string"  isProperty="true"  defaultMonitored="true" dashboardOrder="10"/>
  </ResourceGroup>
  <ResourceGroup key="HealthScore" nameKey="100" instanced="false">
    <ResourceAttribute key="TotalScore"       nameKey="101" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="1"/>
    <ResourceAttribute key="PerformanceScore" nameKey="102" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="2"/>
    <ResourceAttribute key="HealthReason"     nameKey="103" dataType="string" isProperty="true"  defaultMonitored="true" dashboardOrder="3"/>
  </ResourceGroup>
  <!-- L4 metrics — collected for ALL VS types -->
  <ResourceGroup key="L4Client" nameKey="170" instanced="false">
    <ResourceAttribute key="ApdexC"                         nameKey="171" dataType="double" isProperty="false" defaultMonitored="true"                dashboardOrder="1"/>
    <ResourceAttribute key="ApdexRtt"                       nameKey="172" dataType="double" isProperty="false" defaultMonitored="true"                dashboardOrder="2"/>
    <ResourceAttribute key="AvgBandwidth"                   nameKey="173" dataType="double" isProperty="false" defaultMonitored="true" unit="bps" isRate="true" dashboardOrder="3"/>
    <ResourceAttribute key="AvgConnectionsDropped"          nameKey="174" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="4"/>
    <ResourceAttribute key="AvgErroredConnections"          nameKey="175" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="5"/>
    <ResourceAttribute key="AvgDosAttacks"                  nameKey="176" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="6"/>
    <ResourceAttribute key="AvgDosBandwidth"                nameKey="177" dataType="double" isProperty="false" defaultMonitored="true" unit="bps" isRate="true" dashboardOrder="7"/>
    <ResourceAttribute key="AvgDosSynFlood"                 nameKey="178" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="8"/>
    <ResourceAttribute key="AvgApplicationDosAttacks"       nameKey="179" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="9"/>
    <ResourceAttribute key="AvgNetworkDosAttacks"           nameKey="180" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="10"/>
    <ResourceAttribute key="AvgDosAppError"                 nameKey="181" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="11"/>
    <ResourceAttribute key="AvgDosSslError"                 nameKey="182" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="12"/>
    <ResourceAttribute key="AvgPolicyDrops"                 nameKey="183" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="13"/>
    <ResourceAttribute key="AvgRxBytesDropped"              nameKey="184" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="14"/>
    <ResourceAttribute key="AvgRxPktsDropped"               nameKey="185" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="15"/>
    <ResourceAttribute key="AvgLossyConnections"            nameKey="186" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="16"/>
    <ResourceAttribute key="AvgTotalRtt"                    nameKey="187" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="17"/>
    <ResourceAttribute key="MaxOpenConns"                   nameKey="188" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="18"/>
    <ResourceAttribute key="PctConnectionErrors"            nameKey="189" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="19"/>
    <ResourceAttribute key="PctConnectionsDosAttacks"       nameKey="190" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="20"/>
    <ResourceAttribute key="PctApplicationDosAttacks"       nameKey="191" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="21"/>
    <ResourceAttribute key="PctDosBandwidth"                nameKey="192" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="22"/>
    <ResourceAttribute key="PctDosRxBytes"                  nameKey="193" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="23"/>
    <ResourceAttribute key="PctPktsDosAttacks"              nameKey="194" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="24"/>
    <ResourceAttribute key="PctPolicyDrops"                 nameKey="195" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="25"/>
    <ResourceAttribute key="SumConnectionDroppedUserLimit"  nameKey="196" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="26"/>
    <ResourceAttribute key="SumPacketDroppedUserBandwidthLimit" nameKey="197" dataType="double" isProperty="false" defaultMonitored="true"           dashboardOrder="27"/>
    <ResourceAttribute key="SumConnectionErrors"            nameKey="198" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="28"/>
  </ResourceGroup>
  <ResourceGroup key="L4Server" nameKey="200" instanced="false">
    <ResourceAttribute key="ApdexC"                   nameKey="201" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="1"/>
    <ResourceAttribute key="AvgConnectionsDropped"    nameKey="202" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="2"/>
    <ResourceAttribute key="AvgErroredConnections"    nameKey="203" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="3"/>
    <ResourceAttribute key="AvgHealthStatus"          nameKey="204" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="4"/>
    <ResourceAttribute key="AvgPoolErroredConnections" nameKey="205" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="5"/>
    <ResourceAttribute key="AvgLossyConnections"      nameKey="206" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="6"/>
    <ResourceAttribute key="AvgTotalRtt"              nameKey="207" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="7"/>
    <ResourceAttribute key="AvgUptime"                nameKey="208" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="8"/>
    <ResourceAttribute key="AvgServerUptime"          nameKey="209" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="9"/>
    <ResourceAttribute key="PctConnectionErrors"      nameKey="210" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="10"/>
    <ResourceAttribute key="PctConnectionSaturation"  nameKey="211" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="11"/>
    <ResourceAttribute key="SumHealthCheckFailures"   nameKey="212" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="12"/>
    <ResourceAttribute key="SumConnectionErrors"      nameKey="213" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="13"/>
    <ResourceAttribute key="SumConnectionsDropped"    nameKey="214" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="14"/>
    <ResourceAttribute key="SumLbFailCount"           nameKey="215" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="15"/>
  </ResourceGroup>
  <ResourceGroup key="Dos" nameKey="220" instanced="false">
    <ResourceAttribute key="AvgAttackCount"   nameKey="221" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="1"/>
    <ResourceAttribute key="SumAttackDuration" nameKey="222" dataType="double" isProperty="false" defaultMonitored="true" unit="sec"  dashboardOrder="2"/>
  </ResourceGroup>
  <ResourceGroup key="ServiceInsights" nameKey="225" instanced="false">
    <ResourceAttribute key="AvgDroppedConns"   nameKey="226" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="1"/>
    <ResourceAttribute key="AvgErrorResponses" nameKey="227" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="2"/>
    <ResourceAttribute key="AvgHttpTimeout"    nameKey="228" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="3"/>
  </ResourceGroup>
  <ResourceGroup key="SourceInsights" nameKey="230" instanced="false">
    <ResourceAttribute key="AvgDroppedConns"   nameKey="231" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="1"/>
    <ResourceAttribute key="AvgErrorResponses" nameKey="232" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="2"/>
    <ResourceAttribute key="AvgWafAttacks"     nameKey="233" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="3"/>
    <ResourceAttribute key="AvgWafRejected"    nameKey="234" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="4"/>
    <ResourceAttribute key="AvgHttpTimeout"    nameKey="235" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="5"/>
  </ResourceGroup>
  <!-- L7 metrics — collected ONLY for ApplicationProfileType = "L7" -->
  <ResourceGroup key="L7Client" nameKey="240" instanced="false">
    <ResourceAttribute key="ApdexR"                       nameKey="241" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="1"/>
    <ResourceAttribute key="AvgApplicationResponseTime"   nameKey="242" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="2"/>
    <ResourceAttribute key="AvgClientRtt"                 nameKey="243" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="3"/>
    <ResourceAttribute key="AvgClientTxnLatency"          nameKey="244" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="4"/>
    <ResourceAttribute key="AvgServerRtt"                 nameKey="245" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="5"/>
    <ResourceAttribute key="AvgWaitingTime"               nameKey="246" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="6"/>
    <ResourceAttribute key="AvgTotalRequests"             nameKey="247" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="7"/>
    <ResourceAttribute key="AvgErrorResponses"            nameKey="248" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="8"/>
    <ResourceAttribute key="AvgResp4xxAviErrors"          nameKey="249" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="9"/>
    <ResourceAttribute key="AvgResp5xxAviErrors"          nameKey="250" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="10"/>
    <ResourceAttribute key="AvgResp4xx"                   nameKey="251" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="11"/>
    <ResourceAttribute key="AvgResp5xx"                   nameKey="252" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="12"/>
    <ResourceAttribute key="AvgSslErrors"                 nameKey="253" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="13"/>
    <ResourceAttribute key="AvgSslFailedConnections"      nameKey="254" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="14"/>
    <ResourceAttribute key="AvgSslHandshakeNetworkErrors" nameKey="255" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="15"/>
    <ResourceAttribute key="AvgSslHandshakeProtocolErrors" nameKey="256" dataType="double" isProperty="false" defaultMonitored="true" isRate="true" dashboardOrder="16"/>
    <ResourceAttribute key="AvgWafAttacks"                nameKey="257" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="17"/>
    <ResourceAttribute key="AvgWafRejected"               nameKey="258" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="18"/>
    <ResourceAttribute key="AvgFrustratedResponses"       nameKey="259" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="19"/>
    <ResourceAttribute key="PctResponseErrors"            nameKey="260" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="20"/>
    <ResourceAttribute key="PctSslFailedConnections"      nameKey="261" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="21"/>
    <ResourceAttribute key="PctWafAttacks"                nameKey="262" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="22"/>
    <ResourceAttribute key="PctWafRejected"               nameKey="263" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="23"/>
    <ResourceAttribute key="SumErrors"                    nameKey="264" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="24"/>
  </ResourceGroup>
  <ResourceGroup key="L7Server" nameKey="270" instanced="false">
    <ResourceAttribute key="ApdexR"                     nameKey="271" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="1"/>
    <ResourceAttribute key="AvgApplicationResponseTime" nameKey="272" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="2"/>
    <ResourceAttribute key="AvgErrorResponses"          nameKey="273" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="3"/>
    <ResourceAttribute key="AvgPoolErrorResponses"      nameKey="274" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="4"/>
    <ResourceAttribute key="AvgResp4xxErrors"           nameKey="275" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="5"/>
    <ResourceAttribute key="AvgResp5xxErrors"           nameKey="276" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="6"/>
    <ResourceAttribute key="AvgRespLatency"             nameKey="277" dataType="double" isProperty="false" defaultMonitored="true" unit="msec"   dashboardOrder="7"/>
    <ResourceAttribute key="AvgServerUptime"            nameKey="278" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="8"/>
    <ResourceAttribute key="AvgTimeouts"                nameKey="279" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="9"/>
    <ResourceAttribute key="AvgFrustratedResponses"     nameKey="280" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="10"/>
    <ResourceAttribute key="PctResponseErrors"          nameKey="281" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="11"/>
    <ResourceAttribute key="SumLbFailCount"             nameKey="282" dataType="double" isProperty="false" defaultMonitored="true"               dashboardOrder="12"/>
  </ResourceGroup>
  <ResourceGroup key="Http2Client" nameKey="285" instanced="false">
    <ResourceAttribute key="AvgErrorResponses"   nameKey="286" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="1"/>
    <ResourceAttribute key="AvgResp4xxAviErrors" nameKey="287" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="2"/>
    <ResourceAttribute key="AvgResp5xxAviErrors" nameKey="288" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="3"/>
    <ResourceAttribute key="PctResponseErrors"   nameKey="289" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="4"/>
  </ResourceGroup>
  <ResourceGroup key="IcapStats" nameKey="290" instanced="false">
    <ResourceAttribute key="AvgError"         nameKey="291" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="1"/>
    <ResourceAttribute key="AvgInternalError" nameKey="292" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="2"/>
    <ResourceAttribute key="AvgServerError"   nameKey="293" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="3"/>
    <ResourceAttribute key="PctError"         nameKey="294" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="4"/>
    <ResourceAttribute key="PctInternalError" nameKey="295" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="5"/>
  </ResourceGroup>
  <ResourceGroup key="NsxtStats" nameKey="296" instanced="false">
    <ResourceAttribute key="AvgErrors" nameKey="297" dataType="double" isProperty="false" defaultMonitored="true" dashboardOrder="1"/>
  </ResourceGroup>
  <!-- DNS metrics — collected ONLY for ApplicationProfileType = "DNS" -->
  <ResourceGroup key="DnsClient" nameKey="300" instanced="false">
    <ResourceAttribute key="AvgAviErrors"                    nameKey="301" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="1"/>
    <ResourceAttribute key="AvgErroredQueries"               nameKey="302" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="2"/>
    <ResourceAttribute key="AvgTcpPassthroughErrors"         nameKey="303" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="3"/>
    <ResourceAttribute key="AvgUdpPassthroughErrors"         nameKey="304" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="4"/>
    <ResourceAttribute key="PctErroredQueries"               nameKey="305" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="5"/>
    <ResourceAttribute key="AvgDomainLookupFailures"         nameKey="306" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="6"/>
    <ResourceAttribute key="AvgGslbpoolMemberNotAvailable"   nameKey="307" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="7"/>
  </ResourceGroup>
  <ResourceGroup key="DnsServer" nameKey="310" instanced="false">
    <ResourceAttribute key="AvgErroredQueries" nameKey="311" dataType="double" isProperty="false" defaultMonitored="true" isRate="true"  dashboardOrder="1"/>
    <ResourceAttribute key="PctErroredQueries" nameKey="312" dataType="double" isProperty="false" defaultMonitored="true" unit="percent" dashboardOrder="2"/>
  </ResourceGroup>
</ResourceKind>
```

---

## Adapter Instance (type=7)

The adapter instance is synthesized automatically by the SDK framework. It uses the controller
hostname as the primary identifier and holds connection credentials.

**describe.xml fragment:**
```xml
<ResourceKind key="AviLoadBalancer" nameKey="1" type="7"
              credentialKind="avi_credentials"
              monitoringInterval="300">
  <ResourceIdentifier key="controller_host" nameKey="10" type="string"
                      required="true" dispOrder="1"/>
  <ResourceIdentifier key="controller_port" nameKey="11" type="string"
                      required="false" dispOrder="2" default="443"/>
  <ResourceIdentifier key="allow_insecure_tls" nameKey="12" type="string"
                      required="false" dispOrder="3" default="false"/>
</ResourceKind>
```

**CredentialKind:**
```xml
<CredentialKind key="avi_credentials" nameKey="2">
  <CredentialField key="username" nameKey="3" type="string"
                   required="true" dispOrder="1"/>
  <CredentialField key="password" nameKey="4" type="string"
                   required="true" password="true" dispOrder="2"/>
</CredentialKind>
```

---

## Complete describe.xml

The adapter must declare `xmlns="http://schemas.vmware.com/vcops/schema"` (the compliance
adapter namespace), not the NSXAdvancedLBAdapter's `https://tap.broadcom.com` namespace.
nameKey integers are local to each ResourceKind scope — they reference entries in the
adapter's `en_US.properties` localization file. The author must maintain a `nameKey` registry
in the Java source (see REFERENCE.md in the compliance adapter for the pattern).

Full document structure:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<AdapterKind xmlns="http://schemas.vmware.com/vcops/schema"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             key="AviLoadBalancer"
             nameKey="1"
             version="1"
             xsi:schemaLocation="http://schemas.vmware.com/vcops/schema describeSchema.xsd">

  <CredentialKinds>
    <!-- avi_credentials fragment above -->
  </CredentialKinds>

  <ResourceKinds>
    <!-- AviLoadBalancer (type=7) adapter instance -->
    <!-- ControllerCluster (type=1) -->
    <!-- ControllerNode (type=4) -->
    <!-- Tenant (type=4) -->
    <!-- Cloud (type=4) -->
    <!-- ServiceEngineGroup (type=4) -->
    <!-- ServiceEngine (type=4) -->
    <!-- Pool (type=4) -->
    <!-- VirtualService (type=4) -->
  </ResourceKinds>

  <LicenseConfig enabled="false"/>

</AdapterKind>
```

---

## Request Mapping

| # | Phase | Request | Method | Entity type | Objects fed | Notes |
|---|---|---|---|---|---|---|
| 1 | Startup | `POST /login` | POST | — | Session cookies | Once per adapter init; re-authenticate on 401 |
| 2 | Startup | `GET /api/cluster` | GET | — | ControllerCluster, ControllerNode | Bare object, no pagination |
| 3 | Startup | `GET /api/applicationprofile?page_size=200&fields=uuid,name,type` | GET | — | Profile type cache | Paginated; cache uuid→type; refresh every 12 cycles (~1 hr) |
| 4 | Discovery | `GET /api/tenant?page_size=200&fields=uuid,name` | GET | Tenant | Tenant objects | Paginated; follow `next` |
| 5 | Discovery | `GET /api/cloud?page_size=200&fields=uuid,name,vtype` + `X-Avi-Tenant:*` | GET | Cloud | Cloud objects | Paginated |
| 6 | Discovery | `GET /api/serviceenginegroup?page_size=200&fields=uuid,name,cloud_ref,tenant_ref,ha_mode,max_se,max_vs_per_se` | GET | ServiceEngineGroup | SEGroup objects | Paginated |
| 7 | Discovery | `GET /api/serviceengine?page_size=200&fields=uuid,name,tenant_ref,se_group_ref,mgmt_ip_address,cloud_ref` + `X-Avi-Tenant:*` | GET | ServiceEngine | SE objects | Paginated |
| 8 | Discovery | `GET /api/pool?page_size=200&fields=uuid,name,tenant_ref,cloud_ref,servers,lb_algorithm` + `X-Avi-Tenant:*` | GET | Pool | Pool objects | Paginated |
| 9 | Discovery | `GET /api/virtualservice?page_size=200&fields=uuid,name,tenant_ref,cloud_ref,application_profile_ref,vip,services,type,enabled,pool_ref` + `X-Avi-Tenant:*` | GET | VirtualService | VS objects + profile type classification | Paginated; look up profile type from cache |
| 10 | Metrics | `POST /api/analytics/metrics/collection/` (`metric_entity: CONTROLLER_METRICS_ENTITY`) | POST | ControllerNode | ControllerStats metrics | 3 metrics, 1 entity |
| 11 | Metrics | `POST /api/analytics/metrics/collection/` (`metric_entity: SE_METRICS_ENTITY`) | POST | ServiceEngine | SEStats + SEIf + VMStats metrics | All SEs in one batch |
| 12 | Metrics | `POST /api/analytics/metrics/collection/` (`metric_entity: VSERVER_METRICS_ENTITY`, L4 UUIDs) | POST | VirtualService (L4) | L4Client + L4Server + Dos + ServiceInsights + SourceInsights | L4/SSL/Syslog VSes only |
| 13 | Metrics | `POST /api/analytics/metrics/collection/` (`metric_entity: VSERVER_METRICS_ENTITY`, L7 UUIDs) | POST | VirtualService (L7) | L4+L7+Http2+Icap+Nsxt metrics | HTTP VSes only |
| 14 | Metrics | `POST /api/analytics/metrics/collection/` (`metric_entity: VSERVER_METRICS_ENTITY`, DNS UUIDs) | POST | VirtualService (DNS) | DnsClient + DnsServer metrics | DNS VSes only; skip if count=0 |
| 15 | Health | `GET /api/analytics/healthscore/serviceengine/<uuid>?step=300&limit=1` | GET | ServiceEngine | HealthScore | One request per SE (parallel if SDK allows) |
| 16 | Health | `GET /api/analytics/healthscore/virtualservice/<uuid>?step=300&limit=1` | GET | VirtualService | HealthScore | One request per VS |
| 17 | Health | `GET /api/analytics/healthscore/pool/<uuid>?step=300&limit=1` | GET | Pool | HealthScore | One request per Pool |

**Collection order per cycle:**
1. Re-auth if session expired (detect via 401 or session age > 23 hrs)
2. Refresh ApplicationProfile cache if stale
3. Requests 2 (cluster/node re-check) + 4–9 (discovery, paginated)
4. Requests 10–14 (batch metrics, parallel batches permitted — different entity types)
5. Requests 15–17 (health scores — these are N sequential GETs; consider parallel thread pool bounded to 10)

**Health score optimization note:** With 29 VSes + 2 SEs + ~10 pools, requests 15–17 total ~41
individual GETs per cycle. For environments with hundreds of VSes this becomes a bottleneck.
The SDK author should implement a bounded parallel executor (thread pool size configurable,
default 10) for health score collection. This is a design-time decision; the adapter must
not issue hundreds of sequential GETs in the data plane thread.

---

## P0 Metric → ResourceKind Mapping (complete)

All 143 P0 metrics from CSV col 8 = "P0", mapped to their ResourceKind and describe.xml
`ResourceGroup|Key`.

### Controller (3 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| controller_stats.avg_cpu_usage | ControllerStats\|AvgCpuUsage |
| controller_stats.avg_mem_usage | ControllerStats\|AvgMemUsage |
| controller_stats.avg_disk_usage | ControllerStats\|AvgDiskUsage |

### ServiceEngine — SEStats (17 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| se_stats.avg_cpu_usage | SEStats\|AvgCpuUsage |
| se_stats.avg_mem_usage | SEStats\|AvgMemUsage |
| se_stats.avg_packet_buffer_usage | SEStats\|AvgPacketBufferUsage |
| se_stats.avg_connection_mem_usage | SEStats\|AvgConnectionMemUsage |
| se_stats.avg_rx_bytes_dropped | SEStats\|AvgRxBytesDropped |
| se_stats.avg_rx_pkts_dropped | SEStats\|AvgRxPktsDropped |
| se_stats.avg_connections_dropped | SEStats\|AvgConnectionsDropped |
| se_stats.avg_dos_bandwidth | SEStats\|AvgDosBandwidth |
| se_stats.pct_connections_dropped | SEStats\|PctConnectionsDropped |
| se_stats.pct_rx_bytes_dropped | SEStats\|PctRxBytesDropped |
| se_stats.pct_rx_pkts_dropped | SEStats\|PctRxPktsDropped |
| se_stats.pct_syn_cache_usage | SEStats\|PctSynCacheUsage |
| se_stats.sum_connection_dropped_memory_limit | SEStats\|SumConnectionDroppedMemLimit |
| se_stats.sum_connection_dropped_packet_buffer_stressed | SEStats\|SumConnectionDroppedPktBufferStressed |
| se_stats.sum_packet_dropped_packet_buffer_stressed | SEStats\|SumPacketDroppedPktBufferStressed |
| se_stats.sum_mbstats_pktbuf_allocation_failures | SEStats\|SumMbstatsPktbufAllocFailures |
| se_stats.sum_packet_buffer_allocation_failure | SEStats\|SumPacketBufferAllocFailure |

### ServiceEngine — SEIf (6 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| se_if.avg_connection_table_usage | SEIf\|AvgConnectionTableUsage |
| se_if.avg_rx_bytes_dropped_non_vs | SEIf\|AvgRxBytesDroppedNonVs |
| se_if.avg_rx_pkts_dropped_non_vs | SEIf\|AvgRxPktsDroppedNonVs |
| se_if.sum_connection_dropped_syn_seen_limit | SEIf\|SumConnectionDroppedSynSeenLimit |
| se_if.sum_connection_dropped_table_limit | SEIf\|SumConnectionDroppedTableLimit |
| se_if.sum_flow_conn_throttled | SEIf\|SumFlowConnThrottled |

### ServiceEngine — VMStats (8 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| vm_stats.avg_cpu_usage | VMStats\|VmAvgCpuUsage |
| vm_stats.avg_mem_usage | VMStats\|VmAvgMemUsage |
| vm_stats.avg_uptime | VMStats\|VmAvgUptime |
| vm_stats.avg_net_dropped | VMStats\|VmAvgNetDropped |
| vm_stats.avg_net_dropped_rx | VMStats\|VmAvgNetDroppedRx |
| vm_stats.avg_net_dropped_tx | VMStats\|VmAvgNetDroppedTx |
| vm_stats.avg_net_errors_rx | VMStats\|VmAvgNetErrorsRx |
| vm_stats.avg_net_errors_tx | VMStats\|VmAvgNetErrorsTx |

### VirtualService (all types) — L4Client (28 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| l4_client.apdexc | L4Client\|ApdexC |
| l4_client.apdexrtt | L4Client\|ApdexRtt |
| l4_client.avg_bandwidth | L4Client\|AvgBandwidth |
| l4_client.avg_connections_dropped | L4Client\|AvgConnectionsDropped |
| l4_client.avg_errored_connections | L4Client\|AvgErroredConnections |
| l4_client.avg_dos_attacks | L4Client\|AvgDosAttacks |
| l4_client.avg_dos_bandwidth | L4Client\|AvgDosBandwidth |
| l4_client.avg_dos_syn_flood | L4Client\|AvgDosSynFlood |
| l4_client.avg_application_dos_attacks | L4Client\|AvgApplicationDosAttacks |
| l4_client.avg_network_dos_attacks | L4Client\|AvgNetworkDosAttacks |
| l4_client.avg_dos_app_error | L4Client\|AvgDosAppError |
| l4_client.avg_dos_ssl_error | L4Client\|AvgDosSslError |
| l4_client.avg_policy_drops | L4Client\|AvgPolicyDrops |
| l4_client.avg_rx_bytes_dropped | L4Client\|AvgRxBytesDropped |
| l4_client.avg_rx_pkts_dropped | L4Client\|AvgRxPktsDropped |
| l4_client.avg_lossy_connections | L4Client\|AvgLossyConnections |
| l4_client.avg_total_rtt | L4Client\|AvgTotalRtt |
| l4_client.max_open_conns | L4Client\|MaxOpenConns |
| l4_client.pct_connection_errors | L4Client\|PctConnectionErrors |
| l4_client.pct_connections_dos_attacks | L4Client\|PctConnectionsDosAttacks |
| l4_client.pct_application_dos_attacks | L4Client\|PctApplicationDosAttacks |
| l4_client.pct_dos_bandwidth | L4Client\|PctDosBandwidth |
| l4_client.pct_dos_rx_bytes | L4Client\|PctDosRxBytes |
| l4_client.pct_pkts_dos_attacks | L4Client\|PctPktsDosAttacks |
| l4_client.pct_policy_drops | L4Client\|PctPolicyDrops |
| l4_client.sum_connection_dropped_user_limit | L4Client\|SumConnectionDroppedUserLimit |
| l4_client.sum_packet_dropped_user_bandwidth_limit | L4Client\|SumPacketDroppedUserBandwidthLimit |
| l4_client.sum_connection_errors | L4Client\|SumConnectionErrors |

### VirtualService (all types) — L4Server (15 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| l4_server.apdexc | L4Server\|ApdexC |
| l4_server.avg_connections_dropped | L4Server\|AvgConnectionsDropped |
| l4_server.avg_errored_connections | L4Server\|AvgErroredConnections |
| l4_server.avg_health_status | L4Server\|AvgHealthStatus |
| l4_server.avg_pool_errored_connections | L4Server\|AvgPoolErroredConnections |
| l4_server.avg_lossy_connections | L4Server\|AvgLossyConnections |
| l4_server.avg_total_rtt | L4Server\|AvgTotalRtt |
| l4_server.avg_uptime | L4Server\|AvgUptime |
| l4_server.avg_server_uptime | L4Server\|AvgServerUptime |
| l4_server.pct_connection_errors | L4Server\|PctConnectionErrors |
| l4_server.pct_connection_saturation | L4Server\|PctConnectionSaturation |
| l4_server.sum_health_check_failures | L4Server\|SumHealthCheckFailures |
| l4_server.sum_connection_errors | L4Server\|SumConnectionErrors |
| l4_server.sum_connections_dropped | L4Server\|SumConnectionsDropped |
| l4_server.sum_lb_fail_count | L4Server\|SumLbFailCount |

### VirtualService (all types) — Dos (2 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| dos.avg_attack_count | Dos\|AvgAttackCount |
| dos.sum_attack_duration | Dos\|SumAttackDuration |

### VirtualService (all types) — ServiceInsights (3 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| service_insights.avg_dropped_conns | ServiceInsights\|AvgDroppedConns |
| service_insights.avg_error_responses | ServiceInsights\|AvgErrorResponses |
| service_insights.avg_http_timeout | ServiceInsights\|AvgHttpTimeout |

### VirtualService (all types) — SourceInsights (5 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| source_insights.avg_dropped_conns | SourceInsights\|AvgDroppedConns |
| source_insights.avg_error_responses | SourceInsights\|AvgErrorResponses |
| source_insights.avg_waf_attacks | SourceInsights\|AvgWafAttacks |
| source_insights.avg_waf_rejected | SourceInsights\|AvgWafRejected |
| source_insights.avg_http_timeout | SourceInsights\|AvgHttpTimeout |

### VirtualService (L7 only) — L7Client (24 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| l7_client.apdexr | L7Client\|ApdexR |
| l7_client.avg_application_response_time | L7Client\|AvgApplicationResponseTime |
| l7_client.avg_client_rtt | L7Client\|AvgClientRtt |
| l7_client.avg_client_txn_latency | L7Client\|AvgClientTxnLatency |
| l7_client.avg_server_rtt | L7Client\|AvgServerRtt |
| l7_client.avg_waiting_time | L7Client\|AvgWaitingTime |
| l7_client.avg_total_requests | L7Client\|AvgTotalRequests |
| l7_client.avg_error_responses | L7Client\|AvgErrorResponses |
| l7_client.avg_resp_4xx_avi_errors | L7Client\|AvgResp4xxAviErrors |
| l7_client.avg_resp_5xx_avi_errors | L7Client\|AvgResp5xxAviErrors |
| l7_client.avg_resp_4xx | L7Client\|AvgResp4xx |
| l7_client.avg_resp_5xx | L7Client\|AvgResp5xx |
| l7_client.avg_ssl_errors | L7Client\|AvgSslErrors |
| l7_client.avg_ssl_failed_connections | L7Client\|AvgSslFailedConnections |
| l7_client.avg_ssl_handshake_network_errors | L7Client\|AvgSslHandshakeNetworkErrors |
| l7_client.avg_ssl_handshake_protocol_errors | L7Client\|AvgSslHandshakeProtocolErrors |
| l7_client.avg_waf_attacks | L7Client\|AvgWafAttacks |
| l7_client.avg_waf_rejected | L7Client\|AvgWafRejected |
| l7_client.avg_frustrated_responses | L7Client\|AvgFrustratedResponses |
| l7_client.pct_response_errors | L7Client\|PctResponseErrors |
| l7_client.pct_ssl_failed_connections | L7Client\|PctSslFailedConnections |
| l7_client.pct_waf_attacks | L7Client\|PctWafAttacks |
| l7_client.pct_waf_rejected | L7Client\|PctWafRejected |
| l7_client.sum_errors | L7Client\|SumErrors |

### VirtualService (L7 only) — L7Server (12 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| l7_server.apdexr | L7Server\|ApdexR |
| l7_server.avg_application_response_time | L7Server\|AvgApplicationResponseTime |
| l7_server.avg_error_responses | L7Server\|AvgErrorResponses |
| l7_server.avg_pool_error_responses | L7Server\|AvgPoolErrorResponses |
| l7_server.avg_resp_4xx_errors | L7Server\|AvgResp4xxErrors |
| l7_server.avg_resp_5xx_errors | L7Server\|AvgResp5xxErrors |
| l7_server.avg_resp_latency | L7Server\|AvgRespLatency |
| l7_server.avg_server_uptime | L7Server\|AvgServerUptime |
| l7_server.avg_timeouts | L7Server\|AvgTimeouts |
| l7_server.avg_frustrated_responses | L7Server\|AvgFrustratedResponses |
| l7_server.pct_response_errors | L7Server\|PctResponseErrors |
| l7_server.sum_lb_fail_count | L7Server\|SumLbFailCount |

### VirtualService (L7 only) — Http2Client (4 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| http2_client.avg_error_responses | Http2Client\|AvgErrorResponses |
| http2_client.avg_resp_4xx_avi_errors | Http2Client\|AvgResp4xxAviErrors |
| http2_client.avg_resp_5xx_avi_errors | Http2Client\|AvgResp5xxAviErrors |
| http2_client.pct_response_errors | Http2Client\|PctResponseErrors |

### VirtualService (L7 only) — IcapStats (5 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| icap_stats.avg_error | IcapStats\|AvgError |
| icap_stats.avg_internal_error | IcapStats\|AvgInternalError |
| icap_stats.avg_server_error | IcapStats\|AvgServerError |
| icap_stats.pct_error | IcapStats\|PctError |
| icap_stats.pct_internal_error | IcapStats\|PctInternalError |

### VirtualService (L7 only) — NsxtStats (1 metric)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| nsxt_stats.avg_errors | NsxtStats\|AvgErrors |

### VirtualService (DNS only) — DnsClient (7 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| dns_client.avg_avi_errors | DnsClient\|AvgAviErrors |
| dns_client.avg_errored_queries | DnsClient\|AvgErroredQueries |
| dns_client.avg_tcp_passthrough_errors | DnsClient\|AvgTcpPassthroughErrors |
| dns_client.avg_udp_passthrough_errors | DnsClient\|AvgUdpPassthroughErrors |
| dns_client.pct_errored_queries | DnsClient\|PctErroredQueries |
| dns_client.avg_domain_lookup_failures | DnsClient\|AvgDomainLookupFailures |
| dns_client.avg_gslbpool_member_not_available | DnsClient\|AvgGslbpoolMemberNotAvailable |

### VirtualService (DNS only) — DnsServer (2 metrics)

| Avi metric_id | ResourceGroup|Key |
|---|---|
| dns_server.avg_errored_queries | DnsServer\|AvgErroredQueries |
| dns_server.pct_errored_queries | DnsServer\|PctErroredQueries |

### GSLB (1 metric — scoping decision required)

| Avi metric_id | Category | Decision |
|---|---|---|
| gslb_stats.avg_errored_queue_size | GSLB_STATS | **Out of scope for v1.** GSLB is a separate Avi construct requiring `GET /api/gslb` discovery and `GSLB_METRICS_ENTITY` in the batch API. No GSLB objects are defined in this design. This metric maps to a future GslbSite or GslbService object type. Document as a v2 enhancement. |

**P0 metric count:** 142 metrics mapped across object types. 1 metric (gslb_stats) deferred to v2.

---

## Bundled Dashboards

Four dashboards are required. Dashboard content is co-located in the adapter repo under `views/`
and `dashboards/` (not in the factory repo).

### Dashboard 1: VS Health — L4

**Scope:** VirtualService objects where `ApplicationProfileType = "L4"`

```
+----------------------------------------------------------+
| HEADER: Avi VS Health — Layer 4                          |
| [Total L4 VSes] [VSes with HealthScore < 50]             |
+---------------------------+------------------------------+
| TOP WIDGET: L4 VS List    | CHART: l4_client.apdexc      |
| Name | Health | Bandwidth | (selected VS sparkline)      |
| VIP  | ApdexC | ConnDrops |                              |
+---------------------------+------------------------------+
| l4_client.pct_connection_errors (bar, top 10 VSes)       |
+---------------------------+------------------------------+
| l4_client.avg_dos_attacks | l4_server.pct_conn_saturation|
| (time series, all L4 VSes)| (time series, selected VS)   |
+---------------------------+------------------------------+
| l4_client.avg_bandwidth   | l4_server.avg_total_rtt      |
| (time series, top 5 by BW)| (time series, selected VS)   |
+----------------------------------------------------------+
```

Key metrics displayed: `l4_client.apdexc`, `l4_client.avg_bandwidth`, `l4_client.pct_connection_errors`,
`l4_client.avg_connections_dropped`, `l4_client.avg_dos_attacks`, `l4_server.apdexc`,
`l4_server.pct_connection_saturation`, `l4_server.avg_total_rtt`, `HealthScore|TotalScore`.

Filter: `Summary|ApplicationProfileType = "L4"` (use VCF Ops filter on list widget).

### Dashboard 2: VS Health — L7

**Scope:** VirtualService objects where `ApplicationProfileType = "L7"`

```
+----------------------------------------------------------+
| HEADER: Avi VS Health — Layer 7                          |
| [Total L7 VSes] [Apdex < 0.7] [5xx Rate > 1/s]          |
+-------------------------------+--------------------------+
| L7 VS List                    | l7_client.apdexr         |
| Name | Health | Apdex | 5xx % | (sparkline, selected VS) |
| VIP  | Score  | Reqs/s|       |                          |
+-------------------------------+--------------------------+
| l7_client.pct_response_errors (bar, top 10 VSes)         |
+-------------------------------+--------------------------+
| l7_client.avg_resp_4xx        | l7_client.avg_resp_5xx   |
| (time series)                 | (time series)            |
+-------------------------------+--------------------------+
| l7_client.avg_application_response_time (latency heatmap)|
+-------------------------------+--------------------------+
| l7_client.avg_waf_attacks     | l7_client.pct_waf_attacks|
| (time series)                 | (gauge, selected VS)     |
+-------------------------------+--------------------------+
| l7_client.avg_ssl_errors      | l7_client.pct_ssl_failed |
| (time series)                 | (time series)            |
+----------------------------------------------------------+
```

Key metrics: `l7_client.apdexr`, `l7_client.pct_response_errors`, `l7_client.avg_resp_4xx`,
`l7_client.avg_resp_5xx`, `l7_client.avg_application_response_time`, `l7_client.avg_waf_attacks`,
`l7_client.avg_ssl_failed_connections`, `HealthScore|TotalScore`.

Filter: `Summary|ApplicationProfileType = "L7"`.

### Dashboard 3: Service Engine Health

**Scope:** ServiceEngine objects

```
+----------------------------------------------------------+
| HEADER: Avi Service Engine Health                        |
| [Total SEs] [SEs with CPU > 80%] [SEs with drops > 0]   |
+----------------------------+-----------------------------+
| SE List                    | se_stats.avg_cpu_usage       |
| Name | Health | CPU | Mem  | se_stats.avg_mem_usage       |
| SEGrp | Drops  | BufUse|   | (dual-axis time series)     |
+----------------------------+-----------------------------+
| se_stats.pct_connections_dropped (bar, all SEs)          |
+----------------------------+-----------------------------+
| se_stats.avg_packet_buffer_usage | se_if.avg_connection_table_usage |
| (time series)              | (time series)               |
+----------------------------+-----------------------------+
| vm_stats.avg_cpu_usage     | vm_stats.avg_net_dropped     |
| (time series, VM-level CPU)| (time series)               |
+----------------------------+-----------------------------+
| se_stats.sum_mbstats_pktbuf_allocation_failures (bar)    |
+----------------------------------------------------------+
```

Key metrics: `se_stats.avg_cpu_usage`, `se_stats.avg_mem_usage`, `se_stats.avg_packet_buffer_usage`,
`se_stats.pct_connections_dropped`, `se_if.avg_connection_table_usage`, `vm_stats.avg_cpu_usage`,
`vm_stats.avg_net_dropped`, `HealthScore|TotalScore`.

### Dashboard 4: Controller Health

**Scope:** ControllerNode objects + ControllerCluster summary

```
+----------------------------------------------------------+
| HEADER: Avi Controller Health                            |
| [Cluster UUID] [Node Count] [Cluster Version]            |
+-------------------------------+--------------------------+
| Controller Node List          | controller_stats.avg_cpu |
| Name | IP | Role | CPU | Mem  | (time series, all nodes) |
| Disk |    |      |     |      |                          |
+-------------------------------+--------------------------+
| controller_stats.avg_mem_usage (time series)             |
+-------------------------------+--------------------------+
| controller_stats.avg_disk_usage (gauge + time series)    |
+----------------------------------------------------------+
```

Key metrics: `controller_stats.avg_cpu_usage`, `controller_stats.avg_mem_usage`,
`controller_stats.avg_disk_usage`.

---

## Icon Hints

| ResourceKind | Icon hint | Rationale |
|---|---|---|
| ControllerCluster | `host_system` | Management plane — server rack metaphor |
| ControllerNode | `host_system` | Individual controller node = virtual server |
| Tenant | `network` | Administrative domain / grouping |
| Cloud | `world` | Infrastructure cloud container |
| ServiceEngineGroup | `gateway` | HA/placement domain for data plane |
| ServiceEngine | `host_system` | Virtual appliance running data plane |
| Pool | `gateway` | Backend server group / forwarding target |
| VirtualService | `switch` | Network load-balancing endpoint |

No TOOLSET GAPs for icons — all 8 kinds have adequate existing hints.

---

## Key Risks

1. **Health score N+1 GETs.** With large VS counts (hundreds), sequential health score GETs
   become a significant per-cycle time sink. The SDK author must implement parallel health score
   collection with a bounded thread pool. Recommend configurable `healthscore.parallelism`
   adapter instance parameter (default: 10).

2. **ApplicationProfile cache staleness.** If an operator changes a VS's application profile
   mid-session, the cache will serve stale type data until the next refresh (every 12 cycles
   / ~1 hr). The adapter should detect cache miss (profile UUID not in map) and refresh immediately
   rather than defaulting to "L4". A cache-miss triggers a single synchronous `GET /api/applicationprofile`
   call before the metrics batch is issued for that cycle.

3. **Batch response key shape.** The batch metrics response key is a comma-joined string of all
   request `id` values — not individual IDs. The SDK author must NOT attempt to correlate by
   request ID. The inner dict keyed by entity UUID is the only reliable correlation mechanism.
   Unit-test this parsing against a captured lab response.

4. **Multi-node controller metrics.** All controller nodes in a cluster share a single analytics
   entity UUID (the cluster UUID). Per-node metrics are not available via the analytics API. The
   adapter stamps the same metric values on all ControllerNode objects. This is a known limitation
   of Avi's controller analytics — document it in the adapter README.

5. **Session expiry handling.** Avi sessions expire after 24 hours by default. The adapter must
   detect 401 responses and re-authenticate before retrying the failed request. Do not propagate
   the 401 as a collection error — transparent re-auth is the expected behavior.

6. **GSLB out of scope.** The 1 GSLB P0 metric (`gslb_stats.avg_errored_queue_size`) is deferred
   to v2. Users with GSLB deployments will not see this metric in v1. Document the gap in the
   adapter README.

7. **`page_size=200` pagination.** Large environments may have more than 200 VSes, SEs, or pools.
   The adapter must follow the `next` URL in paginated responses until it is absent. Test with
   `page_size=10` in a lab to validate pagination handling before declaring it production-ready.

8. **DNS VS in lab = 0.** No DNS VSes were observed in the lab environment. DNS metric collection
   code path (requests 14, DnsClient/DnsServer groups) is untested against live data. The adapter
   must handle an empty DNS UUID list gracefully (skip batch POST entirely). Consider a DNS
   integration test using a mock response.

9. **nameKey registry.** The describe.xml uses integer nameKey values that must match entries in
   `en_US.properties`. The compliance adapter uses a flat registry approach. The Avi adapter has
   ~300+ distinct attribute names — the SDK author must maintain a disciplined nameKey assignment
   table to prevent collisions. Recommend a CSV or enum-style registry in the adapter source.

---

## Repo Registration

Target repo: `vcf-content-factory-sdk-aviloadbalancer`

Entry for `context/managed_paks.md`:
```
| avi-load-balancer | vcf-content-factory-sdk-aviloadbalancer | content/sdk-adapters/avi-load-balancer/ |
```
