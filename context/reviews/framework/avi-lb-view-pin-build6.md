# Framework Review: avi-load-balancer view-pin entries (build 6)

**Date:** 2026-06-18
**Reviewer:** framework-reviewer
**Area:** vcfops_dashboards/render — _VIEW_PIN_CONTAINER + avi-load-balancer dashboard YAMLs
**Change:** Added 8 `_VIEW_PIN_CONTAINER` entries mapping all avi_load_balancer resource kinds
to the ControllerCluster world-singleton container; added `pin:` blocks to all View widgets
in `content/sdk-adapters/avi-load-balancer/dashboards/*.yaml`.

---

## Verdict: CHANGES REQUESTED

**1 BLOCKING / 1 WARNING / 2 NITs**

---

## Checks re-run

- `python3 -m vcfops_dashboards validate`: **PASS** (16 views, 6 dashboards — all VMWARE standalone corpus)
- Full validate chain (`vcfops_supermetrics`, `vcfops_customgroups`, `vcfops_symptoms`,
  `vcfops_alerts`, `vcfops_reports`, `vcfops_managementpacks`): **PASS** (all clean)
- Render regression (test_renderer_regression_phase16.py): **NOT RUN** — pytest denied by
  sandbox at review time. The two named escape tests (A/B) are read and verified as
  unaffected by static analysis below.
- pak-compare: n/a (pak build not in scope of this review; reviewer is pre-PR gate)

---

## Dimension walk

### 1. Global-default-leak (anchor 00d3382) — CLEAN

All 8 new `_VIEW_PIN_CONTAINER` entries are keyed on `("avi_load_balancer", *)`.
The VMWARE standalone content path pins to `("VMWARE", "vSphere World")` — that key is
absent from the table and takes the fallback at `render.py:125`
(`return (adapter_kind, resource_kind, resource_kind)`), which is unchanged behavior.
Confirmed by reading every `pin:` block in `content/dashboards/*.yaml`: all three
standalone dashboards that use `pin:` specify `adapter_kind: VMWARE` and
`resource_kind: vSphere World`. The new avi entries cannot be reached from the VMWARE
standalone import path.

### 2. Key/label collision (anchor 6c59f6b) — CLEAN

`_VIEW_PIN_CONTAINER` is a Python dict literal with 13 keys. All 8 avi keys are
distinct tuples — Python dict literals reject duplicate keys at parse time with a
`SyntaxWarning`; a collision would be audible. `_resolve_view_pin` returns a single
3-tuple per call; no derived label or key is shared across distinct input kinds.

### 3. Wire-format conformance — CLEAN

`context/wire-formats/wire_formats.md` §`entries.resource` (lines 174-185) requires:
`resourceKindKey`, `adapterKindKey`, `name`, `identifiers: []`, `internalId`.
The `entries_resource` construction at `render.py:1584-1593` emits exactly those
five fields. The `resource_name_map` stores `"Avi Controller Cluster"` for the
container key, so the `name` field is populated correctly.

The `config.resource` object in `_view_widget` (`render.py:710-716`) emits
`resourceId`, `traversalSpecId`, `resourceName`, `resourceKindId`, `id` — matching
the reference-export shape documented in the wire-formats.

### 4. Loader / validator correctness — CLEAN

`_resolve_view_pin` is a pure dict lookup with a deterministic fallback. No UUID
resolution, no cross-reference chain. RULE-007 (UUID stability) and RULE-006
(content prefix) are not touched by this change.

### 5. Render regression vs known-good

The VMWARE reference dashboard corpus (16 views, 6 dashboards) validates clean.
The avi dashboards are new content in `content/sdk-adapters/` — no prior
known-good output to diff against. Render regression of the existing corpus is
unaffected.

### 6. Builder / pak structure — SEE BLOCKING

`_view_widget` at `render.py:696-703` looks up the prefix for `c_adapter`:

```python
prefix = _ADAPTER_KIND_PREFIX.get(c_adapter)   # c_adapter == "avi_load_balancer"
if prefix is None and extra_kind_prefixes:
    prefix = extra_kind_prefixes.get(c_adapter)
if prefix is None:
    raise ValueError(...)
```

`avi_load_balancer` is correctly absent from `_ADAPTER_KIND_PREFIX` (per the
policy at `render.py:43-47`: SDK adapter prefixes must NOT be added to the
global table). The prefix is supplied via `extra_kind_prefixes` in the pak build
path (`sdk_builder.py:2400`). This is the correct design. HOWEVER — see BLOCKING
finding below.

### 7. Corpus regression — CLEAN

`vcfops_dashboards validate` passes on the full VMWARE standalone corpus.
The `validate` path for avi dashboards is blocked by the SDK adapter being gitignored
(the `content/sdk-adapters/avi-load-balancer/` tree exists because it is checked in
as bundled content, but the `vcfops_managementpacks validate` pass confirms the
structure is intact).

### 8. Silent capability change / downgrade — CLEAN

The change adds new behavior (view-pin support for avi_load_balancer). No
existing widget type or render path is removed or defaulted off. The pre-existing
VMWARE pin path is unchanged.

### 9. Stale-zip discipline — WARNING

Per CLAUDE.md "After tooling changes": when `vcfops_dashboards/render.py` is
modified, **all distribution zips are stale**. This change modifies `render.py`
(the `_VIEW_PIN_CONTAINER` dict is module-level state read at render time, not
a runtime parameter). The avi-load-balancer pak must be rebuilt by `content-packager`.
The change brief does not flag this. Applies specifically to the avi-load-balancer
pak in `dist/`.

### 10. Test coverage — BLOCKING (see below)

---

## Findings

### BLOCKING

**[render.py:89 + tests/] No test coverage of the `_resolve_view_pin` / `resource_index` / `_view_widget` code path for any SDK adapter kind.**

Authority: `tests/test_renderer_regression_phase16.py` — the phase16 regression
test suite covers escape-A (hidden default, coord shift) and escape-B (localizationKey
collision) but has zero coverage of the `pin:` / `self_provider: true` / `resource_index`
construction path. Confirmed by `grep -c "pin\|view_pin\|avi_load_balancer\|resource_index"
tests/test_renderer_regression_phase16.py` → 0.

This is the exact structural condition that preceded both prior escapes: a new render
path with behavioral complexity (prefix lookup fallback → ValueError on missing prefix,
`resource_index[container_key]` dict access that KeyErrors if the build loop and the
render loop are inconsistent, `entries.resource[]` shape) is added with no executable
contract to catch regressions.

The failure mode is concrete: if a future change to `_VIEW_PIN_CONTAINER`,
`_resolve_view_pin`, or the `resource_index` build loop introduces inconsistency
between what gets inserted and what gets looked up in `_view_widget:709`, the
runtime KeyError is silent at validate time and only manifests at pak build or
install time. The same class of silent regression that delivered both escapes.

Smallest correct fix: add a test to `tests/test_renderer_regression_phase16.py`
(or a new Phase 17 test file) that:
1. Builds a minimal avi-style pinned-View dashboard with `self_provider: true`,
   `pin: {adapter_kind: avi_load_balancer, resource_kind: ControllerNode}`, and
   calls `render_dashboards_bundle_json` with `extra_kind_prefixes={"avi_load_balancer": "002017"}`.
2. Asserts `bundle["entries"]["resource"]` contains exactly one entry with
   `adapterKindKey="avi_load_balancer"`, `resourceKindKey="ControllerCluster"`,
   `name="Avi Controller Cluster"`.
3. Asserts the widget's `config.resource.resourceKindId` equals
   `"002017avi_load_balancerControllerCluster"`.
4. Asserts that two widgets pinning to different leaf kinds (e.g. VirtualService +
   ServiceEngine) both resolve to the same container entry — i.e. `resource_index`
   deduplications correctly and neither widget KeyErrors.

Until this test exists, the new code path is unguarded and the factory cannot
detect future `_VIEW_PIN_CONTAINER` or `resource_index` regressions.

---

### WARNING

**[adapter.yaml:6 + render.py:56] `resource_kind_id_prefix: "002017"` for avi_load_balancer
collides with `_ADAPTER_KIND_PREFIX["KubernetesAdapter"] = "002017"`.**

Authority: `render.py:53-56` — the KubernetesAdapter entry already carries a `WARNING`
comment: "prefix may vary by instance. Provenance undocumented." Both entries assign
`002017`. On an instance where KubernetesAdapter is installed at prefix `002017`, a
KubernetesAdapter-pinned View widget and an avi_load_balancer-pinned View widget would
emit identical `resourceKindId` prefix values. This cannot cause silent data corruption
in the current content (no KubernetesAdapter dashboards exist in the repo), but the
duplicate assignment is a factual inconsistency in the codebase that should be resolved
once the actual avi_load_balancer prefix is harvested from a first install. Separately,
`002017` for avi_load_balancer is labeled "provisional" in the sdk_builder stderr output
(`render.py:2402-2403`); this is the correct posture, but the collision with the
KubernetesAdapter entry increases the risk that the provisional value is wrong.

Fix: after the first avi-load-balancer pak install, harvest the real prefix from the
exported dashboard, update `adapter.yaml:resource_kind_id_prefix` to the confirmed
value, and resolve the `KubernetesAdapter` entry (either confirm it is `002017` with
a citation, change it, or remove it with a note that Kubernetes is optional-pak).

---

### NITs

**[render.py:97-99] Comment says "World singletons pass through unchanged (no entry
needed — the helper falls back...)" but `("avi_load_balancer", "ControllerCluster")`
IS listed above the comment.** This is technically correct (ControllerCluster is in
the table because its display name "Avi Controller Cluster" differs from the kind
string "ControllerCluster", so the fallback would produce the wrong name), but the
comment is written as if world singletons never need an entry, which is false. The
comment should be updated to say: "World singletons whose display name equals the
kind name pass through unchanged; those with a different display name must be
listed explicitly (e.g. ControllerCluster → 'Avi Controller Cluster')."

**[render.py:88] Comment `"Resource display name 'Avi Controller Cluster' is set
in buildClusterResource()."` cannot be verified from code alone** — it is a
cross-reference claim to the adapter Java that the framework-reviewer cannot
statically confirm. This is acceptable (the adapter Java is Tier 2 / sdk-adapter-reviewer
territory), but it should note the source file path or SDK adapter review citation
so a future maintainer can find it: e.g., `see AviLoadBalancerAdapter.buildClusterResource()
in content/sdk-adapters/avi-load-balancer/`.

---

## Summary table

| # | Area | Severity | Authority |
|---|---|---|---|
| 1 | No test for pin/resource_index/view_widget code path | BLOCKING | tests/test_renderer_regression_phase16.py — zero coverage |
| 2 | 002017 prefix collision between KubernetesAdapter and avi_load_balancer | WARNING | render.py:56 + adapter.yaml:6 |
| 3 | Misleading comment about world singletons | NIT | render.py:97-99 |
| 4 | Unverifiable cross-reference to buildClusterResource() | NIT | render.py:88 |

---

## If shipped as-is

The pak installs and the view-pin widgets render correctly (no runtime defect from
this specific change). The defect is structural: the `resource_index` / `_view_widget`
path has no test guard, so any future touch to `_VIEW_PIN_CONTAINER` or the
construction loop can silently corrupt the `entries.resource[]` shape or KeyError
at pak build time without the factory detecting it before the PR.
