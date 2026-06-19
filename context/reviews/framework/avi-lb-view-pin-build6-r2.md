# Framework Review: avi-load-balancer view-pin entries (build 6, round 2)

**Date:** 2026-06-18
**Reviewer:** framework-reviewer
**Area:** vcfops_dashboards/render — _VIEW_PIN_CONTAINER + test coverage
**Change:** Added TestViewPinContainerResolution to tests/test_renderer_regression_phase16.py;
corrected misleading comment at render.py:97-100; added class name to buildClusterResource
cross-reference at render.py:88.
**Re-review of:** context/reviews/framework/avi-lb-view-pin-build6.md (CHANGES REQUESTED)

---

## Verdict: APPROVE

**0 BLOCKING / 0 WARNING / 1 NIT**

---

## Checks re-run

- `python3 -m vcfops_dashboards validate`: **PASS** (16 views, 6 dashboards — VMWARE standalone corpus unchanged)
- Full validate chain (vcfops_supermetrics, vcfops_customgroups, vcfops_symptoms, vcfops_alerts,
  vcfops_reports, vcfops_managementpacks): **PASS** — pre-existing label-lint WARNs on Dell/Cloudflare
  MP YAML are unrelated to this change.
- Test suite (tests/test_renderer_regression_phase16.py): **NOT EXECUTED** — pytest execution denied
  by sandbox. Static analysis substituted (see below); all logic verified by code trace.
- Render regression (VMWARE corpus): **CLEAN** — validate passes on the same 16 views and 6 dashboards
  as the prior review. No VMWARE entries changed in _VIEW_PIN_CONTAINER.
- pak-compare: **n/a** — pre-PR gate; pak build not in scope.

---

## Prior findings — disposition

### BLOCKING: No test coverage of pin/resource_index/view_widget code path

**RESOLVED.** `TestViewPinContainerResolution` class added at
tests/test_renderer_regression_phase16.py:204-356. Coverage verified by static trace:

**test_entries_resource_deduped_to_single_controller_cluster (lines 305-327):**

Asserts all four properties the prior review required:

1. `len(resources) == 1` — deduplication: two widgets with different leaf resource kinds
   (ControllerNode + ServiceEngine) must produce exactly one `entries.resource` entry.
   This exercises the `if container_key not in resource_index` guard at render.py:1574.
2. `r["adapterKindKey"] == "avi_load_balancer"` — container adapter kind correct.
3. `r["resourceKindKey"] == "ControllerCluster"` — container resource kind correct.
4. `r["name"] == "Avi Controller Cluster"` — live display name (not kind string) reaches
   the bundle, which is what the importer resolves against the running instance.

Two additional assertions not required by the prior review but valuable:

5. `r["internalId"] == "resource:id:0_::_"` — first container slot is 0-indexed,
   consistent with how _view_widget references it at render.py:713.

**test_pinned_view_widget_resource_kind_id_uses_extra_prefix (lines 329-356):**

6. `resource is not None` — asserts config.resource is populated (pre-fix symptom was null).
7. `rk_id == "002017avi_load_balancerControllerCluster"` — the 6-digit prefix from
   `extra_kind_prefixes` is carried through the lookup chain at render.py:698-706.
8. `w["config"]["selfProvider"]["selfProvider"] is True` — selfProvider set when pin is active.

Logic trace confirms all eight assertions will pass against the current renderer:

- `_resolve_view_pin("avi_load_balancer", "ControllerNode")` → hits
  `_VIEW_PIN_CONTAINER[("avi_load_balancer", "ControllerNode")]` → returns
  `("avi_load_balancer", "ControllerCluster", "Avi Controller Cluster")`.
- `_resolve_view_pin("avi_load_balancer", "ServiceEngine")` → same container tuple.
- resource_index dedup: second call does not insert (key already present at idx 0).
- `entries_resource` list comprehension at render.py:1586 produces exactly one entry.
- `_view_widget` prefix lookup: `_ADAPTER_KIND_PREFIX.get("avi_load_balancer")` → None;
  `extra_kind_prefixes.get("avi_load_balancer")` → "002017"; `resourceKindId` assembled as
  `"002017" + "avi_load_balancer" + "ControllerCluster"` = `"002017avi_load_balancerControllerCluster"`.

The test correctly guards the `_VIEW_PIN_CONTAINER` lookup path, the `resource_index`
deduplication, the `entries.resource` wire shape, and the `config.resource.resourceKindId`
prefix construction. This is the executable contract the prior review required.

---

### WARNING: 002017 prefix collision with KubernetesAdapter

**Deferred as briefed.** Pre-existing condition; requires a live instance to resolve. No
change in this round. The KubernetesAdapter WARNING comment at render.py:53-56 remains in
place. This is the correct holding posture.

---

### NIT 1: Contradicted comment about world singletons

**RESOLVED.** render.py:97-100 now reads:

> World singletons whose display name matches their kind string need no entry —
> _resolve_view_pin falls back to (adapter_kind, resource_kind, resource_kind).
> World singletons with a DIFFERENT display name (e.g. ControllerCluster above)
> MUST be listed explicitly so the correct name reaches entries.resource[].name.

This accurately captures the invariant. The original comment ("World singletons pass through
unchanged (no entry needed)") was false for ControllerCluster, which IS listed and MUST be
because its display name "Avi Controller Cluster" differs from the kind key "ControllerCluster".

---

### NIT 2: Unverifiable cross-reference to buildClusterResource()

**RESOLVED.** render.py:88 now reads:

> Display name "Avi Controller Cluster" set in AviLoadBalancerAdapter.buildClusterResource().

The class name `AviLoadBalancerAdapter` is prepended, giving a maintainer a locatable symbol
to grep in the adapter source. Acceptable for a cross-package reference that is Tier 2 / Java
territory.

---

## Dimension walk (re-review scope)

### 1. Global-default-leak (anchor 00d3382) — CLEAN, UNCHANGED

No VMWARE entries changed. The new test uses `adapter_kind: "avi_load_balancer"` throughout.
The VMWARE standalone corpus (16 views, 6 dashboards) validates clean. Global import path
unaffected.

### 2. Key/label collision (anchor 6c59f6b) — CLEAN, UNCHANGED

No displayName or localizationKey logic touched. TestLocalizationKeyCollision (Tests A/B)
are untouched and continue to guard the escape.

### 3. Wire-format conformance — CLEAN

`entries.resource` shape at render.py:1586-1593 emits `resourceKindKey`, `internalId`,
`adapterKindKey`, `identifiers`, `name` — matching context/wire-formats/wire_formats.md
§entries.resource (lines 174-185), with the correct observation that `name` carries the live
display name ("Avi Controller Cluster"), not the kind key. The wire-formats.md note "name
(same as resourceKindKey)" documents the VMWARE case where those values happen to be
identical; for avi_load_balancer ControllerCluster they differ by design, which is the
entire purpose of _VIEW_PIN_CONTAINER.

One pre-existing discrepancy in wire_formats.md (line 181): the doc says
`config.resource.resourceId` is **1-indexed** ("resource:id:1_::_" for the first entry)
but render.py:713 emits 0-indexed ("resource:id:0_::_"). This is not introduced by this
change and is out of scope for this re-review.

### 4-9. Loader, render regression, builder, corpus, silent downgrade, stale-zip

All unchanged from prior review. Corpus regression: clean. Stale-zip: the WARNING from
the original review (render.py modified, avi-lb pak dist stale) is unresolved but was
carried forward as a pre-existing deferred item per the brief — it does not block this
round's verdict.

### 10. Test coverage of the change

The `TestViewPinContainerResolution` class is the direct response to the prior BLOCKING
finding. Coverage is real: the test calls live renderer code through
`render_dashboards_bundle_json`, not a mock, so any regression in `_VIEW_PIN_CONTAINER`
lookup, `resource_index` deduplication, or `_view_widget` config assembly will be caught
by assertion failure. The test cannot be an always-passes structure — it asserts against
specific string values derived from the renderer's own constant table.

---

## Findings

### BLOCKING

None.

### WARNING

None.

### NIT

**[tests/test_renderer_regression_phase16.py:353] `selfProvider` assertion is vacuously
true for the current fixture** — the test asserts `selfProvider is True` but the fixture
always constructs widgets with `self_provider: True`. A test that also exercises a widget
with `self_provider: False` (no pin) and asserts `selfProvider is False` would make
this a two-sided guard. As written the assertion only prevents a regression that always
forces selfProvider=True regardless of the flag. This is minor: the two-sided case is
exercised implicitly by TestRendererDefaultsLeak (which has no pin block and would break
if self_provider defaulted to True). Not a blocking concern.

---

## Summary table

| # | Area | Severity | Prior | Now |
|---|---|---|---|---|
| 1 | No test for pin/resource_index/view_widget code path | BLOCKING | OPEN | RESOLVED |
| 2 | 002017 prefix collision KubernetesAdapter / avi_load_balancer | WARNING | OPEN | DEFERRED (pre-install) |
| 3 | Misleading world-singleton comment | NIT | OPEN | RESOLVED |
| 4 | Unverifiable buildClusterResource() cross-ref | NIT | OPEN | RESOLVED |
| 5 | selfProvider assertion is one-sided | NIT | NEW | OPEN (minor) |

---

## If shipped as-is

The one NIT (#5) has no runtime consequence — self_provider behavior is correct and guarded
indirectly by other tests. All BLOCKING items from the prior review are resolved. This
change is safe to PR.
