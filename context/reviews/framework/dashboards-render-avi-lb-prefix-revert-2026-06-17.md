# Framework Review — dashboards-render avi-lb prefix revert (2026-06-17)

**Files in diff (working tree vs HEAD):**
- `vcfops_dashboards/render.py` (primary; behavioral + doc changes)
- `vcfops_managementpacks/sdk_project.py` (feature carry-over from prior approved review)
- `vcfops_managementpacks/sdk_builder.py` (feature carry-over from prior approved review)
- `vcfops_packaging/templates/install.py` (incidental — forceLogin; out of primary scope)
- `vcfops_dashboards/ui_client.py` (incidental — forceLogin; out of primary scope)

**Scope of this review:** The `render.py` changes (block comment + KubernetesAdapter WARNING on
`_ADAPTER_KIND_PREFIX`; `extra_kind_prefixes` parameter threading). The `sdk_project.py` /
`sdk_builder.py` changes were already APPROVED in the prior framework review
(`context/reviews/framework-avi-lb-tooling-2026-06-17.md`) and are not re-audited here; they
are referenced to confirm the end-to-end path.

---

## Change summary

This pass makes three changes to `render.py`:

1. **Block comment on `_ADAPTER_KIND_PREFIX`** (lines 42–47 of working tree): Explains that
   only built-in adapter kinds belong here, that prefix IDs are assigned sequentially at
   install time (stable for built-ins, instance-variable for optional third-party paks), and
   that factory SDK adapters must use `resource_kind_id_prefix` in `adapter.yaml` instead.

2. **KubernetesAdapter WARNING comment** (lines 52–55): Flags that `KubernetesAdapter` is an
   optional pak whose `"002017"` prefix may vary by instance and has no reference-bundle or
   harvest citation.

3. **`extra_kind_prefixes` parameter threading** (behavioral): New `Optional[dict]` parameter
   added to `_view_widget`, `_heatmap_widget`, `_build_dashboard_obj`, and
   `render_dashboards_bundle_json`, all with `None` default. Fallback prefix lookup when
   the adapter kind is absent from `_ADAPTER_KIND_PREFIX`. Sourced from
   `resource_kind_id_prefix` in `adapter.yaml` via `build_sdk_pak` in `sdk_builder.py`.

The prior BLOCKING concern (an `avi_load_balancer: "002017"` entry colliding with the existing
`KubernetesAdapter: "002017"` in `_ADAPTER_KIND_PREFIX`) is absent from both HEAD and the
working tree. The avi-lb adapter's prefix is correctly routed through `extra_kind_prefixes`
keyed by `"avi_load_balancer"` — a separate lookup path from `KubernetesAdapter`'s
`_ADAPTER_KIND_PREFIX` entry.

---

## Checks run

- **validate-chain:** PASS — all 7 validators clean (confirmed independently by re-run)
- **test suite:** NOT RUN — bash execution denied by environment (same constraint as prior review)
  Code-read of `tests/test_renderer_regression_phase16.py` confirms both anchor regression
  tests (TestRendererDefaultsLeak, TestLocalizationKeyCollision) are structurally unaffected.
- **render-regression:** Clean (code analysis) — `extra_kind_prefixes=None` default leaves all
  existing render paths unchanged; no existing caller passes the parameter.
- **pak-compare:** n/a

---

## Anchor checks

### Global-default-leak (anchor `00d3382`)

Three standalone content-import call sites confirmed:

- `vcfops_packaging/builder.py:682` — `render_dashboards_bundle_json(bundle.dashboards, views_by_name, PLACEHOLDER_USER_ID)` — 3 positional args; `extra_kind_prefixes` is not passed, defaults `None`.
- `vcfops_packaging/discrete_builder.py:675` — same pattern, 3 positional args.
- `vcfops_dashboards/packager.py:106` — same pattern, 3 positional args.

All three use the positional calling convention with exactly 3 args. The new 4th keyword
parameter (`owning_adapter_kind`) and 5th keyword parameter (`extra_kind_prefixes`) are both
absent on these paths; both default to `None`. The harvested `_ADAPTER_KIND_PREFIX` lookup is
unchanged. Pattern not re-opened.

### Key-collision (anchor `6c59f6b`)

No changes to `_xml_attribute_item`, `_attribute_to_localization_key`, or the `displayName`
property emission logic. The fix from `6c59f6b` (plain `displayName` with no `localizationKey`)
is intact at render.py line 362. Pattern not re-opened.

### Collision between `avi_load_balancer` and `KubernetesAdapter` at `"002017"`

**Resolved.** The `_ADAPTER_KIND_PREFIX` table contains no `avi_load_balancer` entry. The
avi-lb adapter uses `resource_kind_id_prefix: "002017"` in `adapter.yaml`, which is loaded into
`extra_kind_prefixes = {"avi_load_balancer": "002017"}` in `build_sdk_pak` only when building
the avi-lb pak. This dict is keyed by `"avi_load_balancer"` and is consulted as a fallback only
when `c_adapter == "avi_load_balancer"` is absent from `_ADAPTER_KIND_PREFIX`. The
`KubernetesAdapter: "002017"` entry is in `_ADAPTER_KIND_PREFIX` and is only consulted when
`c_adapter == "KubernetesAdapter"`. The two lookup paths are fully orthogonal — no code path
can cause `"avi_load_balancer"`'s prefix to be misused for `KubernetesAdapter` widgets or vice
versa.

### Precedence rule

`_ADAPTER_KIND_PREFIX` wins unconditionally: `prefix = _ADAPTER_KIND_PREFIX.get(c_adapter)` is
always attempted first; `extra_kind_prefixes` fallback is guarded by `if prefix is None`. An
author could not accidentally override a built-in entry by setting `resource_kind_id_prefix`
for an adapter kind that already has a harvested entry.

---

## Dimension walk

1. **Global-default / pak-specific leak:** Clean. See anchor check above.

2. **Key / label derivation collisions:** Clean. No changes to key/label derivation paths.

3. **Wire-format conformance:** No changes to emitted JSON/XML structure. The `extra_kind_prefixes`
   fallback supplies the same 6-digit prefix string that `_ADAPTER_KIND_PREFIX` would supply for
   a built-in kind — the `resourceKindId` field format (`<prefix><adapterKind><resourceKind>`)
   is unchanged. Consistent with `context/wire-formats/` and the reference bundles.

4. **Loader / validator correctness:** No changes to loader paths. All 7 validators pass.

5. **Render regression vs known-good:** The `render_dashboards_bundle_json` signature gains a
   keyword parameter with `None` default; existing-content render output is byte-for-byte
   identical to prior behavior when the parameter is not supplied.

6. **Builder / pak structure:** `sdk_builder.py`'s `build_sdk_pak` now populates
   `extra_kind_prefixes` from `resource_kind_id_prefix` when a prefix is declared and
   `_owning_adapter_kind` is non-None. The outer pak structure and manifest emission are
   unchanged; the only effect is that the avi-lb pak's `dashboard.json` gets correct
   `resourceKindId` values instead of raising `ValueError`.

7. **Corpus regression:** All 7 validators pass (independent re-run). No previously-valid
   content is newly invalidated.

8. **Silent capability change / downgrade:** None. Existing paths unchanged; new path is
   additive (fails loud with `ValueError` if the adapter kind is absent from both tables).

9. **Stale-zip discipline:** `vcfops_dashboards/render.py` is modified (CLAUDE.md "After
   tooling changes"). Existing bundles are functionally unaffected (parameter defaults `None`;
   no existing bundle exercises `extra_kind_prefixes`). A `content-packager` rebuild is
   technically required per CLAUDE.md but is a formality here — stale zips would produce
   byte-for-byte identical output. Noted as NIT.

10. **Test coverage:** No tests for the `extra_kind_prefixes` fallback path. Carry-over from
    WARNING-1 of the prior review. No new test coverage was added in this pass.

---

## Findings

### WARNING-1 — No test coverage for `extra_kind_prefixes` fallback path (carry-over)

`vcfops_dashboards/render.py:682–683` (`_view_widget`) and `render.py:1228–1229` (`_heatmap_widget`)

The fallback branches (`if prefix is None and extra_kind_prefixes: prefix = extra_kind_prefixes.get(...)`) have no test coverage. This was raised as WARNING-1 in the prior approved review and remains unresolved. The three cases that need coverage: (a) fallback fires for an adapter kind absent from `_ADAPTER_KIND_PREFIX`; (b) `_ADAPTER_KIND_PREFIX` takes precedence on a collision; (c) `extra_kind_prefixes=None` is inert. The render surface is the same surface where anchors `00d3382` and `6c59f6b` both shipped untested.

Authority: The two escape anchors establish that untested render-surface branches are where regressions hide. A test suite that cannot detect a wrong `resourceKindId` being emitted for avi-lb widgets gives false confidence.

**Fix:** Add a parameterized test covering all three cases above, in
`tests/test_renderer_regression_phase16.py` or a new
`tests/managementpacks/test_extra_kind_prefixes.py`.

---

### NIT-1 — Stale-zip discipline (carry-over)

`vcfops_dashboards/render.py` is modified. CLAUDE.md requires `content-packager` rebuild after
any change to `render.py`. Functionally harmless (existing bundles render identically with the
new default-`None` parameter), but the tooling result block did not call out a rebuild. The
prior review raised this as NIT-2; still applicable.

### NIT-2 — KubernetesAdapter remains in `_ADAPTER_KIND_PREFIX` with undocumented provenance

`vcfops_dashboards/render.py:56`. The new WARNING comment accurately describes the risk, but the
entry remains in a table whose block comment says "built-in adapter kinds only." KubernetesAdapter
is explicitly identified in the WARNING as an optional pak, placing it in the "must NOT be added
here" category per the block comment's own definition. The comment and the entry are contradictory.
The correct resolution is removal (and a `resource_kind_id_prefix` in any pak YAML that needs it),
but this is a pre-existing state; the new WARNING is an improvement over the prior undocumented entry.
Not BLOCKING because no active content is known to use `KubernetesAdapter` widgets.

---

## Summary verdict

**APPROVE.** Zero BLOCKINGs. The BLOCKING from the prior iteration (avi_load_balancer:002017
entry colliding with KubernetesAdapter:002017 in `_ADAPTER_KIND_PREFIX`) is resolved by correct
architectural separation: built-in entries go in `_ADAPTER_KIND_PREFIX`; instance-variable
third-party pak entries go through `extra_kind_prefixes` from `adapter.yaml`. The global /
standalone content-import path is provably unaffected (three call sites, all 3-arg positional,
zero `extra_kind_prefixes` passage). Anchor `00d3382` and `6c59f6b` are not re-opened.
WARNING-1 (test coverage gap on the new fallback path) is a carry-over advisory and is not
BLOCKING but should be addressed before any further render-surface changes.

If shipped as-is: avi-lb pak builds emit correct `resourceKindId` values for avi_load_balancer
widgets using the instance-specific prefix from `adapter.yaml`; standalone content-import path
is unaffected; existing paks render identically; KubernetesAdapter's undocumented 002017 entry
remains with a warning comment but is otherwise inert for current content.
