# Design: [VCF Content Factory] Avi Service Engine Health

**Adapter:** avi_load_balancer
**Resource kind:** ServiceEngine
**File:** `content/sdk-adapters/avi-load-balancer/dashboards/avi-se-health.yaml`
**UUID:** f1dfdb66-882f-4b6b-adfa-671d142cb4ea

## Initial prompt

> I would like a sane set of dashboards for virtual service health, both layer 4 and layer 7, some service engine health dashboards, and a controller health dashboard.

## Vision

SE resource utilization dashboard. CPU, memory, and network throughput per SE. Health score in list view. The SE is the data-plane workhorse; this dashboard surfaces saturation before it impacts VS health.

## Approved wireframe

```
+--------------------------------------------------+
| [SE List View — 12×8]                           |
| Name | Mgmt IP | CPU% | Mem% | Score             |
+--------------------------------------------------+
| [CPU Timeseries — 6×6]    | [Memory Timeseries — 6×6]         |
| avg_cpu_usage              | avg_mem_usage, avg_mem_free_pct   |
+--------------------------------------------------+
| [SE Bandwidth — 6×4]      | [SE Connections — 6×4]            |
| avg_bandwidth              | avg_rx_pkts, avg_tx_pkts          |
+--------------------------------------------------+
```

## Widget detail

| Widget | Type | Position | Metrics / View |
|---|---|---|---|
| SE List | View embed | x:1 y:1 w:12 h:8 | "[VCF Content Factory] Avi Service Engine List" |
| CPU | Timeseries | x:1 y:9 w:6 h:6 | SEStats\|AvgCpuUsage |
| Memory | Timeseries | x:7 y:9 w:6 h:6 | SEStats\|AvgMemUsage, SEStats\|AvgMemFreePct |
| Bandwidth | Timeseries | x:1 y:15 w:6 h:4 | SEStats\|AvgBandwidth |
| Packets | Timeseries | x:7 y:15 w:6 h:4 | SEStats\|AvgRxPkts, SEStats\|AvgTxPkts |
