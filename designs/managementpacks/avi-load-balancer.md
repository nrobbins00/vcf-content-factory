# Design: Avi Load Balancer Management Pack

## Initial prompt

I want to build a management pack for Avi load balancer. It should have the metrics in the ./additional_content/avi-metrics-ranked.csv file that are labeled as P0. You can use the apispec.yaml as necessary. You can also log into a live Avi controller to perform any research, using the AVI_* variables in the .env file. I would like it to be combined with any adapter functions that are available in the vmware-vcfaviadapter-9.1.0.0-25407309.pak file. I would like a sane set of dashboards for virtual service health, both layer 4 and layer 7, some service engine health dashboards, and a controller health dashboard. You can use any existing content packs in the ops instance EXCEPT for the existing Avi content packs. I've included an existing management .pak file for Avi in the additional_content folder, but you should only use this as a last resort, as it's quite buggy. You might take some inspiration from the dashboards in that pack but we definitely need to improve on them. Let me know if you have any questions.

*Clarification turns:*
- New adapter kind (not extending existing AviAdapter or NSXAdvancedLBAdapter) — unified replacement for both paks
- Separate L4 and L7 dashboards — user doesn't want NaN'd L7 metrics on L4 VSes
- All tenants scope

## Vision

Build a single unified Tier 2 Java SDK management pack (`AviLoadBalancer` adapter kind) that replaces both the `vcf-avi` and `MPforNSXAdvancedLB` paks. The new pack collects the 143 P0 analytics metrics from the Avi controller REST API across all resource types (VirtualService, ServiceEngine, ControllerCluster/Node) and all tenants. Paired with 4 dashboards: VS Health - L4, VS Health - L7, Service Engine Health, Controller Health.

The VcfAviAdapter's controller collection (cert expiry, cluster state, node health) is absorbed and extended. The NSXAdvancedLBAdapter's broader object model (VS, SE, Pool, Cloud, Tenant) is reproduced with significantly more metrics.

## Confirmed API facts (from live lab + apispecs.yaml)

See `context/api-maps/avi-lb-api-map.md` for the full map. Key design constraints:

1. **`is_null` is never set** in analytics responses. The adapter MUST pre-classify VSes by ApplicationProfile type and only request metric categories valid for that profile type. Cannot use is_null to filter post-collection.

2. **L4/L7 discriminator** = `ApplicationProfile.type`, NOT `VS.type`. Types:
   - L4 VSes: `APPLICATION_PROFILE_TYPE_L4`, `APPLICATION_PROFILE_TYPE_SSL`
   - L7 VSes: `APPLICATION_PROFILE_TYPE_HTTP`
   - DNS VSes: `APPLICATION_PROFILE_TYPE_DNS`

3. **Multi-tenant**: `X-Avi-Tenant: *` header returns all objects from admin credential (confirmed: 29 VSes across 4 tenants vs 7 without header).

4. **Controller metrics**: Use cluster UUID from `GET /api/cluster` (format: `cluster-<uuid>`).

5. **Batch API** (`POST /api/analytics/metrics/collection/`): Works. Response key is comma-joined IDs per entity type; inner dict keyed by entity UUID. Use one batch call per entity type per cycle.

6. **Health score**: `GET /api/analytics/healthscore/<type>/<uuid>` returns composite score (0-100) + performance_value + reason.

## Lab environment

- 4 tenants, 13 L4 VSes, 16 L7 VSes, 2 SEs, 1 controller node
- Both old paks installed (to be replaced): AviAdapter + NSXAdvancedLBAdapter

## Reference files

- P0 metrics: `additional_content/avi-metrics-ranked.csv` (col 8 = "P0")
- API spec: `additional_content/apispecs.yaml`
- Old adapter reference (VcfAviAdapter describe.xml): `/tmp/avi-pak-inspect/adapter-inner/AviAdapter/conf/describe.xml`
- Old adapter reference (NSXAdvancedLBAdapter describe.xml): `/tmp/avi-pak-inspect/mp-adapter-inner/nsx-alb/conf/describe.xml`
- Compliance adapter (reference impl): `content/sdk-adapters/compliance/`
- API map: `context/api-maps/avi-lb-api-map.md`
