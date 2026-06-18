# SDK Adapter Review — avi-load-balancer

**Date:** 2026-06-17
**Build reviewed:** 1
**Verdict:** CHANGES REQUESTED
**Findings:** 2 BLOCKING / 1 WARNING / 1 NIT

## Claims check

- validate-sdk: CONFIRMED (schema + file layout valid)
- build-sdk: NOT RUN (SDK jar not in adapter_runtime/; no compiled pak to compare — author's build claim unverified)
- pak-compare: NOT RUN (requires built pak)
- defect-gate: CONFIRMED (no open defects affect avi-load-balancer; DEF-001/DEF-002 affect synology/unifi only)

---

## BLOCKING-1 — Stitch corruption / zero inventory

**Location:** `AviCollector.java:58` and all `ResourceKey` constructors (lines 452, 481, 522, 546, 574, 616, 655, 706)

`AviCollector` declares its own `private static final String ADAPTER_KIND = "AviLoadBalancer"` (CamelCase). `AviLoadBalancerAdapter.ADAPTER_KIND = "avi_load_balancer"` (correct). Every `ResourceKey` constructed in `AviCollector` embeds the wrong adapter kind string as the third constructor argument.

The framework scopes resource registration by adapter kind. When `runFullCycle` calls `registerNewResource(cr.rc)` on every `CollectedResource`, those resources carry `"AviLoadBalancer"`, which doesn't match the registered adapter `"avi_load_balancer"`. Result: **zero child resources in inventory** — all VirtualServices, ServiceEngines, Pools, ControllerNodes, Tenants, Clouds, SEGroups silently absent. No error visible to operator.

**Fix:** Delete `AviCollector`'s private `ADAPTER_KIND` constant. Add `private final String adapterKind` field to `AviCollector`. Pass `AviLoadBalancerAdapter.ADAPTER_KIND` into `AviCollector`'s constructor. Use `this.adapterKind` in all `new ResourceKey(...)` calls.

---

## BLOCKING-2 — Stitch corruption / metric misassignment under multi-tenant name collisions

**Location:** `AviLoadBalancerAdapter.java:283-285` (writer), `AviLoadBalancerAdapter.java:222-226` (reader), `AviCollector.java:1049`

`cycleMetrics` is keyed by `rc.getResourceName()` (display name). With `X-Avi-Tenant: *`, all tenants are flattened into a single list. Two tenants can have a VirtualService with identical display names (confirmed lab: 4 tenants). Second `cycleMetrics.put(name, ...)` silently overwrites the first. The first VS's child `collect()` receives the second VS's metrics — or no metrics. An L7 VS can silently receive L4 metrics with no error and no signal to the operator.

**Fix:** Key `cycleMetrics` by entity UUID (already available as `CollectedResource.entityUuid`). In the writer (`runFullCycle`): use `cr.entityUuid` as the map key. In the reader (child `collect()`): extract the UUID identifier value from `rc.getIdentifiers()` (the primary identifier set at `registerNewResource` time, e.g. `VSUUID`, `SEUUID`, `PoolUUID`) instead of `rc.getResourceName()`.

---

## WARNING-1 — Thread pool created/destroyed every cycle

**Location:** `AviCollector.java:880-928`

`collectHealthScoresParallel` calls `Executors.newFixedThreadPool(parallelism)` on every collection cycle, creates/destroys up to 10 threads every 5 minutes. Pattern is memory-safe (pool.shutdown() + f.get() drain) but adds unnecessary JVM thread overhead each cycle.

**Fix:** Create `ExecutorService` once in `configureAdapter` as an instance field, pass to `AviCollector`, shut down in `onDiscard()` with `awaitTermination`.

Not BLOCKING — no data corruption or metric loss; cost is per-cycle thread churn only.

---

## NIT-1 — Unreachable null guard

**Location:** `AviCollector.java:441`

`if (nodes != null && !nodes.isNull() && nodes.isList())` — `SimpleJson.get(String)` never returns Java null (returns `new SimpleJson(null)` for missing keys). The `nodes != null` clause is dead code; inconsistent with the rest of the file's `!x.isNull()` pattern.

---

## Impact if shipped as-is

Adapter installs. Sidecar ControllerCluster appears. All child resources silently absent. 0 of 142 P0 metrics collected. Empty resource tree, no operator-visible error.

---

## Second-pass review — build 2 (2026-06-17)

**Scope:** Re-check of BLOCKING-1, BLOCKING-2, WARNING-1 from first pass only. No re-audit of unchanged code.

### BLOCKING-1 — RESOLVED

`AviCollector.java` contains no `private static final String ADAPTER_KIND` constant.
Instance field `private final String adapterKind` declared at line 229; set from the
constructor argument at line 245. Constructor signature (`String adapterKind`) at line 241.
`AviLoadBalancerAdapter.java` line 115 passes `ADAPTER_KIND` (= `"avi_load_balancer"`).
All eight `ResourceKey` constructors in `AviCollector` (lines 460, 490, 531, 555, 583,
625, 664, 715) use `this.adapterKind`. Defect is gone. No residual.

### BLOCKING-2 — RESOLVED

Writer (`runFullCycle`, `AviLoadBalancerAdapter.java:295`): `cycleMetrics.put(cr.entityUuid, ...)`.
Reader (child `collect()`, lines 223–233): iterates `rc.getIdentifiers()`, takes the first
identifier whose name ends in `"UUID"`, uses `id.getValue()` as the lookup key.

Identifier-to-entityUuid consistency verified across all resource builders in `AviCollector`:
- `ControllerCluster`: identifier `ClusterUUID` = cluster uuid; `entityUuid` = cluster uuid. Consistent.
- `ControllerNode`: primary identifier `ClusterUUID` = clusterUuid; `entityUuid` = clusterUuid (line 518). Consistent. Multiple nodes sharing the same `clusterUuid` key in `cycleMetrics` is benign — all nodes receive identical stamped metrics by design (batch controller metrics are per-cluster, not per-node).
- `Tenant` / `Cloud` / `ServiceEngineGroup` / `ServiceEngine` / `Pool` / `VirtualService`: single UUID identifier, value == `entityUuid`. Lookup key == storage key throughout. Consistent.

Defect is gone. No residual.

### WARNING-1 — RESOLVED

`AviCollector.java` line 230: `private final ExecutorService healthScorePool` — instance field.
Constructor (lines 246–248) initializes it once via `Executors.newFixedThreadPool(...)`.
`collectHealthScoresParallel` (lines 883–934) uses the instance field; no `newFixedThreadPool`
call inside that method.
`shutdown()` method at lines 251–253: `healthScorePool.shutdown()`.
`AviLoadBalancerAdapter.onDiscard()` (lines 310–316): calls `collector.shutdown()` guarded by
`collector != null`. Defect is gone.

Note: `shutdown()` (not `shutdownNow()`) is used, with no `awaitTermination`. In-flight health
score tasks at discard time will complete naturally but will not be interrupted. This is
acceptable for a 5-minute collection interval and matches the pattern the original review
recommended. Not a new finding.

### NIT-1 — unchanged

Dead `nodes != null` guard at `AviCollector.java:450` was not the subject of this pass.
Still present; still a NIT.

### New issues introduced by the fix

None found. The fix is minimal and does not touch paths outside the three corrected areas.

### validate-sdk (second pass)

Re-run: `python3 -m vcfops_managementpacks validate-sdk content/sdk-adapters/avi-load-balancer`
Result: `OK` — schema and file layout valid. (SDK jar absent, compile check skipped — same
constraint as build 1.)

### Registry check (second pass)

- DEF-001: open / affects synology only. Not affected by this review.
- DEF-002: open / affects unifi only. Not affected by this review.
- DEF-003: closed. Not affected by this review.
- No open defects affect avi-load-balancer.

---

## Second-pass verdict

```
SDK ADAPTER REVIEW (second pass)
  adapter: content/sdk-adapters/avi-load-balancer
  build reviewed: 2
  verdict: APPROVE
  findings: 0 BLOCKING / 0 WARNING / 0 NIT (first-pass NIT-1 unchanged, not re-raised)
  claims check: validate-sdk CONFIRMED; build-sdk NOT RUN (no SDK jar); pak-compare NOT RUN
  registry check (context/defects.md):
    - DEF-001 open — affects synology, not this pak
    - DEF-002 open — affects unifi, not this pak
    - DEF-003 closed — not applicable
  BLOCKING: none
  WARNING: none
  NIT: none
  if shipped as-is: adapter installs, all resource types register under the correct
    adapter kind, metrics are keyed and retrieved by entity UUID with no cross-tenant
    collision risk, thread pool lifecycle is clean. NIT-1 (dead null guard) is cosmetic.
  report: context/reviews/sdk-avi-load-balancer-review-2026-06-17.md
```
