# Framework Review — avi-lb tooling change (2026-06-17)

**Files reviewed:** `vcfops_managementpacks/sdk_project.py`, `vcfops_managementpacks/sdk_builder.py`, `vcfops_dashboards/render.py`
**Verdict:** APPROVE
**Findings:** 0 BLOCKING / 2 WARNING / 3 NIT

## Change summary

Added optional `resource_kind_id_prefix` field (6 decimal digits) to `adapter.yaml`/`SdkProjectDef`. Threaded as `extra_kind_prefixes: Optional[dict]` through `build_sdk_pak` → `_write_outer_pak` → `render_dashboards_bundle_json` → `_build_dashboard_obj` → `_view_widget` / `_heatmap_widget`. Fallback prefix lookup for brand-new adapter kinds absent from `_ADAPTER_KIND_PREFIX`. Use case: building a pak for `avi_load_balancer` (prefix `002025`) before first install.

## Checks

- **validate-chain:** PASS — all 7 validators clean, `avi-load-balancer` reported OK
- **test suite:** NOT RUN (bash execution denied by user for pytest); code-read of `test_renderer_regression_phase16.py` confirms both escape anchor tests structurally unaffected
- **render-regression:** clean (code analysis — no existing caller path changed; new parameter keyword-only with default None)
- **pak-compare:** n/a

## Anchor checks

**Global-default-leak (anchor `00d3382`):** Three standalone content-import call sites (`vcfops_packaging/builder.py:682`, `vcfops_packaging/discrete_builder.py:675`, `vcfops_dashboards/packager.py:106`) call `render_dashboards_bundle_json` without `extra_kind_prefixes`. All use keyword style; new parameter defaults to `None`; harvested `_ADAPTER_KIND_PREFIX` lookup unchanged. Pattern not re-opened.

**Key-collision (anchor `6c59f6b`):** Change does not touch `localizationKey` derivation or XML attribute item paths. Pattern not re-opened.

**Prefix precedence:** `_ADAPTER_KIND_PREFIX` wins unconditionally; fallback only fires when adapter kind is absent. Correct and documented.

**None handling:** No `None → {}` coercion needed; `if prefix is None and extra_kind_prefixes:` guards prevent AttributeError on a None dict.

**Positional displacement:** New parameter is last, with default. All existing callers pass ≤3 positional args; no displacement.

---

## WARNING-1 — No test coverage for the new fallback path

`vcfops_dashboards/render.py:675–676` (`_view_widget`) and `render.py:1221–1222` (`_heatmap_widget`)

The new conditional branches (`if prefix is None and extra_kind_prefixes: prefix = extra_kind_prefixes.get(c_adapter)`) have no test coverage. No test verifies: (a) fallback fires for an adapter kind absent from `_ADAPTER_KIND_PREFIX`, (b) harvested table takes priority on collision, (c) `extra_kind_prefixes=None` leaves existing behavior identical. The render surface is the same surface where anchors `00d3382` and `6c59f6b` both shipped without test coverage and later regressed.

**Recommendation:** Add a parameterized test to `tests/test_renderer_regression_phase16.py` or a new `tests/managementpacks/test_extra_kind_prefixes.py` covering all three cases above.

## WARNING-2 — `extra_kind_prefixes` doc gap for cross-adapter widget pins

`vcfops_managementpacks/sdk_builder.py:2399` builds `{owning_adapter_kind: prefix}`. This is correct for widgets that pin to the owning adapter's own kinds. If a bundled dashboard widget pins to a different adapter kind absent from `_ADAPTER_KIND_PREFIX`, the error message will mislead the author toward `resource_kind_id_prefix` when the real fix is extending `_ADAPTER_KIND_PREFIX`.

**Recommendation:** Extend the `resource_kind_id_prefix` doc string in `sdk_project.py` to note it covers only the owning adapter kind; cross-adapter pins to third-party kinds are covered by `_ADAPTER_KIND_PREFIX`.

---

## NIT-1 — No collision guard against `_ADAPTER_KIND_PREFIX`

Validation accepts any 6 decimal digits including values already in `_ADAPTER_KIND_PREFIX`. A typo to an existing kind's prefix (e.g., `"002006"` for VMWARE) would produce wrong `resourceKindId` silently. A build-time warning comparing against known entries would catch this.

## NIT-2 — Stale-zip discipline notice

`vcfops_dashboards/render.py` was modified. All distribution zips are technically stale per CLAUDE.md. Existing bundles are functionally unaffected (the new parameter defaults to `None` and no existing bundle uses it), so this is not a regression — but the tooling result block did not call out a `content-packager` rebuild.

## NIT-3 — `_extra_kind_prefixes` silently skipped when `bundled_content` is empty

`sdk_builder.py:2399`: `_owning_adapter_kind` is `None` when no bundled content exists, so `_extra_kind_prefixes` stays `None` even if `resource_kind_id_prefix` is set. Functionally correct (no dashboards to render), but could confuse an author who sets the field before adding bundled content.

---

## Verdict

APPROVE. No BLOCKINGs. Two WARNINGs (test coverage gap on render surface; doc gap on cross-adapter pin edge case) are advisories. Existing paks and standalone content-import path are unaffected.
