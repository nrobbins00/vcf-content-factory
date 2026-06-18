# Design: [VCF Content Factory] Avi L7 Virtual Service Health

**Adapter:** avi_load_balancer
**Resource kind:** VirtualService (L7/HTTP only)
**File:** `content/sdk-adapters/avi-load-balancer/dashboards/avi-vs-health-l7.yaml`
**UUID:** 6634e621-3c35-4435-9cad-99f2e2166077

## Initial prompt

> I would like a sane set of dashboards for virtual service health, both layer 4 and layer 7.
> I prefer separate dashboards because I don't want to see a bunch of NaN'ed layer 7 metrics on a layer 4 virtual service.

## Vision

L7-only VS health dashboard. No L4 TCP metrics. Surfaces web application performance: Apdex, response time, error rate, and throughput. Backed by the L7 list view. Separate from L4 so HTTP-specific metrics never NaN on TCP-only services.

## Approved wireframe

```
+--------------------------------------------------+
| [L7 VS List View — 12×8]                        |
| Name | VIP | ApdexR | Response Time | Error Rate |
+--------------------------------------------------+
| [Response Time Timeseries — 6×6]  | [Error Rate Timeseries — 6×6]     |
| avg_application_response_time      | pct_response_errors, avg_errored  |
+--------------------------------------------------+
| [L7 Throughput — 12×4]                           |
| avg_bandwidth, avg_complete_responses             |
+--------------------------------------------------+
```

## Widget detail

| Widget | Type | Position | Metrics / View |
|---|---|---|---|
| L7 VS List | View embed | x:1 y:1 w:12 h:8 | "[VCF Content Factory] Avi Virtual Service L7 List" |
| Response Time | Timeseries | x:1 y:9 w:6 h:6 | L7Client\|AvgApplicationResponseTime |
| Error Rate | Timeseries | x:7 y:9 w:6 h:6 | L7Client\|PctResponseErrors, L7Client\|AvgErroredConnections |
| L7 Throughput | Timeseries | x:1 y:15 w:12 h:4 | L7Client\|AvgBandwidth, L7Client\|AvgCompleteResponses |
