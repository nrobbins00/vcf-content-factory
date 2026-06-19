# Always use the VCF Ops UI to create adapter instances

## Rule

**Never create an adapter instance via `POST /suite-api/api/adapters`.**
Always ask the user to do it through the VCF Ops UI.

Every API-created adapter instance on VCF Ops 9.x has ended in a stuck
STOPPED state that required another delete+UI-recreate cycle to fix.
The wasted wall-clock has been significant each time.

## What goes wrong with API creation

`POST /suite-api/api/adapters` can return HTTP 201 (for Tier 1/MPB adapters)
or HTTP 500 (for Tier 2 SDK adapters — see `pak-uninstall-cascades-credentials.md`).
Even when it returns 201, analytics enters a "Skipping start" race condition:

1. Analytics creates the adapter instance resource.
2. Analytics runs test-connection (visible in collector.log as
   `Test-connection OK: ...`).
3. Analytics internally finds a cache inconsistency and logs
   "Skipping start" — the adapter is left in STOPPED state.
4. The collector receives no `Configure` task. `configureAdapter()` is
   never called. `collect()` never fires.

Symptom: only `Test-connection OK` appears in collector.log; no
`AviLoadBalancerAdapter configured: host=...` line ever follows.

## What goes wrong after a collector restart

If the adapter was working (created via UI, `configureAdapter()` called)
and the collector is then restarted:

1. The new collector process loads its internal adapter cache from disk.
2. The collector tells analytics "I already have adapter `<id>` loaded."
3. Analytics skips the `Configure` task and sends only `Start monitoring`.
4. `configureAdapter()` is never called in the new process — `aviConfig`,
   `httpClient`, and `collector` remain null.
5. `collect()` is scheduled but silently does nothing (adapter is
   uninitialized).

Symptom: `Start monitoring` tasks appear in collector.log for the adapter,
but zero `(2385)` (or whatever the adapter instance ID is) entries ever
follow. The adapter sends Auto Discover with 86 resources (from its
persisted cache) but no actual collection happens.

**Do not restart the collector** after a fresh UI-created adapter instance
starts collecting. The restart breaks the initialized state.

## Recovery when an adapter instance is stuck

1. **Delete** the stuck adapter instance via Suite API:
   ```
   DELETE /suite-api/api/adapters/<uuid>   → HTTP 204
   ```
2. **Confirm** the collector processed the removal — watch for
   `Remove Resource from cache {AIR=<id>}` in collector.log before
   proceeding.
3. **Ask the user** to create a new adapter instance in the VCF Ops UI:
   - Administration → Solutions → `<adapter kind>` → Add Adapter Instance
   - Fill in the same connection identifiers and credentials.
4. **Watch** for the three-line confirmation in collector.log:
   ```
   AviLoadBalancerAdapter configured: host=...
   AviLoadBalancerAdapter enumerateResources: host=...
   AviLoadBalancerAdapter enumerateResources: ClusterUUID=...
   ```
5. **Do not restart the collector** after this point.
6. First `collect()` fires ~300 seconds after `enumerateResources()`.

## Why the UI works

The VCF Ops UI uses an internal path (`/vcops-web-ux` or similar) that
correctly initializes the resource cache in analytics before dispatching
the `Configure` + `Start monitoring` task sequence to the collector.
The Suite API `POST /api/adapters` skips that initialization step.

## Related

- `lessons/pak-uninstall-cascades-credentials.md` — Tier 2 SDK adapter
  instances return HTTP 500 from `POST /api/adapters` entirely; UI is
  also the only option there.
- `context/investigations/` — Avi LB adapter debugging session
  (2026-06-18/19): GemFire dedup cache, orphaned resource identifiers,
  `enumerateResources()` skipped by analytics backoff.
