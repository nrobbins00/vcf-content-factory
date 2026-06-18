# Design: [VCF Content Factory] Avi Controller Health

**Adapter:** avi_load_balancer
**Resource kind:** ControllerNode
**File:** `content/sdk-adapters/avi-load-balancer/dashboards/avi-controller-health.yaml`
**UUID:** 15878f39-bf4a-4490-9ed3-0d615c918334

## Initial prompt

> I would like a sane set of dashboards for virtual service health, both layer 4 and layer 7, some service engine health dashboards, and a controller health dashboard.

## Vision

Controller node system health dashboard. CPU, memory, and disk utilization per node. API connection tracking. Surfaces controller plane saturation and disk pressure (common in lab/small deployments). The node list view shows role (leader vs follower) at a glance.

## Approved wireframe

```
+--------------------------------------------------+
| [Controller Node List View — 12×8]              |
| Node IP | Role | CPU% | Mem% | Disk%             |
+--------------------------------------------------+
| [CPU Timeseries — 4×5]  | [Mem Timeseries — 4×5] | [Disk Timeseries — 4×5] |
| avg_cpu_usage            | avg_mem_usage          | avg_disk_usage          |
+--------------------------------------------------+
| [Controller Events / Alerts — 12×4]              |
| alert count, connections to Controller API        |
+--------------------------------------------------+
```

## Widget detail

| Widget | Type | Position | Metrics / View |
|---|---|---|---|
| Controller Node List | View embed | x:1 y:1 w:12 h:8 | "[VCF Content Factory] Avi Controller Node List" |
| CPU | Timeseries | x:1 y:9 w:4 h:5 | ControllerStats\|AvgCpuUsage |
| Memory | Timeseries | x:5 y:9 w:4 h:5 | ControllerStats\|AvgMemUsage |
| Disk | Timeseries | x:9 y:9 w:4 h:5 | ControllerStats\|AvgDiskUsage |
| API Connections | Timeseries | x:1 y:14 w:12 h:4 | ControllerStats\|AvgConnections |
