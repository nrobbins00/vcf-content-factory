# Design: [VCF Content Factory] Avi L4 Virtual Service Health

**Adapter:** avi_load_balancer
**Resource kind:** VirtualService (L4/SSL only)
**File:** `content/sdk-adapters/avi-load-balancer/dashboards/avi-vs-health-l4.yaml`
**UUID:** 8efb70a3-b658-43a7-8926-b267727bff0f

## Initial prompt

> I would like it to be combined with any adapter functions that are available in the vmware-vcfaviadapter-9.1.0.0-25407309.pak file. I would like a sane set of dashboards for virtual service health, both layer 4 and layer 7, some service engine health dashboards, and a controller health dashboard.
> I prefer separate dashboards because I don't want to see a bunch of NaN'ed layer 7 metrics on a layer 4 virtual service.

## Vision

L4-only VS health dashboard. No L7 metrics. Surfaces connection quality, throughput, and dropped connections — the things that matter for TCP/UDP load balancing. Backed by the L4 list view. SE health rollup at the bottom provides context for whether VS degradation is SE-caused.

## Approved wireframe

```
+--------------------------------------------------+
| [L4 VS List View — 12×8]                        |
| Name | VIP | ApdexC | Bandwidth | Dropped | Score|
+--------------------------------------------------+
| [L4 Throughput Timeseries — 6×6]  | [L4 Conn Timeseries — 6×6]        |
| avg_bandwidth, avg_rx_pkts         | avg_connections, avg_errors_dropped|
+--------------------------------------------------+
| [SE Health Rollup — 12×4]                        |
| cpu_usage | mem_usage | bandwidth per SE          |
+--------------------------------------------------+
```

## Widget detail

| Widget | Type | Position | Metrics / View |
|---|---|---|---|
| L4 VS List | View embed | x:1 y:1 w:12 h:8 | "[VCF Content Factory] Avi Virtual Service L4 List" |
| L4 Throughput | Timeseries | x:1 y:9 w:6 h:6 | L4Client\|AvgBandwidth, L4Client\|AvgRxPkts |
| L4 Connections | Timeseries | x:7 y:9 w:6 h:6 | L4Client\|AvgConnections, L4Client\|AvgConnectionsDropped |
| SE Health Rollup | View embed | x:1 y:15 w:12 h:4 | "[VCF Content Factory] Avi Service Engine List" |
