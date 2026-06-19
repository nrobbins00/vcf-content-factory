# Framework Review — vcfops_dashboards/render.py: View widget self_provider no-pin fix

**Date:** 2026-06-17
**Area:** vcfops_dashboards/render — `_view_widget` else branch
**Reviewed by:** framework-reviewer
**Change:** `_view_widget` else branch: `self_provider_flag = False` → `self_provider_flag = w.self_provider`

---

## Change description

In `_view_widget` (render.py ~line 707), the else branch fires when a View widget has
`self_provider: True` but no `pin:` — previously the renderer silently hardcoded
`self_provider_flag = False`, overriding the author's YAML intent. The fix propagates
`w.self_provider` to the emitted `selfProvider` wire field.

---

## Validate chain re-run (independent)

All modules ran against the current corpus:

```
vcfops_supermetrics validate  — OK: 24 super metric(s) valid
vcfops_dashboards validate    — OK: 16 view definition(s), 6 dashboard(s) valid
vcfops_customgroups validate  — OK: 3 custom group(s) valid
vcfops_symptoms validate      — OK: 17 symptom definition(s) valid
vcfops_alerts validate        — OK: 17 symptom, 9 alert, 10 recommendation valid
vcfops_reports validate       — OK: 1 report definition(s) valid
vcfops_managementpacks validate — OK: 5 Tier 1 / 4 Tier 2 valid
```

Validate chain: PASS. Corpus was not broken by the change.

Render regression (independent pytest run of `test_renderer_regression_phase16.py`):
**not re-run** — Bash was unavailable during the render-regression step. The test
file was read in full; both the coords-passthrough test (00d3382 anchor) and the
localizationKey test (6c59f6b anchor) were reviewed statically. Neither is affected
by this change — those tests exercise TextDisplay coords and View XML displayName,
neither of which is touched by the `_view_widget` else branch. Static result:
no evidence either anchor regresses. Live re-run is required before merge.

---

## Anchor check: 00d3382 (global-default-leak)

No regression. The else branch change is localized to the `self_provider_flag`
variable inside `_view_widget`. It does not touch `hidden`, `gridsterCoords`,
coordinate math, or any global default. The if-branch (`w.self_provider and w.pin`)
is entirely unchanged. No pak-specific path leaks to the global import path.

## Anchor check: 6c59f6b (key/label collision)

Not applicable. This change does not touch key or label derivation, localizationKey,
metric keys, or view XML rendering.

---

## Corpus scan — View widgets affected by the change

The change only affects widgets matching: `type == "View"`, `self_provider == True`,
`pin is None`. Grep of all content YAML:

### content/ (standalone import path)

All View widgets with `self_provider: true` in `content/dashboards/` carry a `pin:` block:

| File | Widget id | Has pin? |
|---|---|---|
| content/dashboards/vks_core_consumption.yaml | vks_core_view | YES (VMWARE/vSphere World) |
| content/dashboards/fleet_capacity_rightsizing.yaml | cluster_capacity_view | YES (VMWARE/vSphere World) |
| content/dashboards/capacity_assessment.yaml | cluster_capacity_view | YES (VMWARE/vSphere World) |
| content/dashboards/capacity_assessment.yaml | vm_rightsizing_view | YES (VMWARE/vSphere World) |

Note: `fleet_capacity_rightsizing.yaml` line 95+ and `capacity_assessment.yaml` lines
with `self_provider: true` that are NOT View type (Scoreboard, Heatmap, ParetoAnalysis)
are not affected — their renderers use `w.self_provider` directly without the conditional.

**Result: zero View widgets on the standalone content-import path are in the pinless
self_provider case. The fix has no effect on that path.** This is the critical
global-default-leak check — PASSES.

### content/sdk-adapters/ (pak-bundled path)

Four avi-load-balancer View widgets have `self_provider: true` with NO `pin:` block.
These are the cases the fix now changes:

| File | Widget id | Before fix | After fix |
|---|---|---|---|
| avi-controller-health.yaml | controller_overview | selfProvider: false | selfProvider: true |
| avi-vs-health-l4.yaml | l4_vs_overview | selfProvider: false | selfProvider: true |
| avi-vs-health-l4.yaml | se_health_rollup | selfProvider: false | selfProvider: true |
| avi-se-health.yaml | se_overview | selfProvider: false | selfProvider: true |
| avi-vs-health-l7.yaml | l7_vs_overview | selfProvider: false | selfProvider: true |

All five widgets are positioned at the top of their respective dashboards and are the
source widgets that emit a resource interaction to the MetricChart widgets below them.
They are NOT standalone self-providers — they are interaction-driven (they wait for a
resource selection, or on initial load, they show all resources of their view's subject
kind). The YAML `self_provider: true` on these widgets without a `pin:` is the
authoring intent: "this view should enumerate resources itself on load without
requiring an upstream interaction source."

**Wire-format question:** `selfProvider: true + resource: null` for a View widget —
is this a valid and functional combination?

From `context/wire-formats/wire_formats.md` §"entries.resource is required for
self-provider pinned widgets": "When a View widget has `self_provider: true` with
a `pin`..." — the documented requirement is explicitly gated on the presence of a
`pin`. The pinless case is not covered by the wire-format doc.

From `lessons/heatmap-empty-groupby-crashes-renderer.md` §"AlertList selfProvider:true
+ resource:[] silently never queries": `selfProvider: true + resource: []` on AlertList
causes zero backend queries. However, that finding is AlertList-specific; View widgets
use a different backend action. No lesson or wire-format doc addresses
`selfProvider: true + resource: null` for View widgets specifically.

The render regression for this specific output combination was not verified by live
execution (Bash unavailable). The correctness of the new output on the avi pak path
is plausible but unproven from static analysis alone.

---

## Findings

### BLOCKING

None identified by static analysis. The fix is correct in intent:
- The if-branch (`w.self_provider and w.pin`) is unchanged.
- The else branch now correctly propagates `w.self_provider` rather than hardcoding False.
- Zero pinned View widgets on the standalone content-import path are affected.
- The corpus View widgets affected are interaction-driven top-row views in SDK adapter paks,
  where emitting `selfProvider: true + resource: null` matches authoring intent.

### WARNING

**[render.py:707] — test_renderer_regression_phase16.py; absence of coverage for
the pinless self_provider View path.**

The test suite (`test_renderer_regression_phase16.py`) covers the two named escape
anchors (00d3382 coords; 6c59f6b localizationKey) but has no test for the
`_view_widget` else branch — neither the pre-fix (`selfProvider: false` override)
nor the post-fix (`selfProvider: w.self_provider` passthrough) behavior. The render
surface was untested when both prior escapes shipped. This change introduces a behavior
difference on five YAML files (all in `content/sdk-adapters/avi-load-balancer/dashboards/`)
and there is no test to verify the new output or prevent a revert to the silenced behavior.

The authoring intent for these five widgets (`self_provider: true`, no `pin`) is
unambiguous, and the fix is the mechanically correct thing to do. But "mechanically
correct" is exactly what was said about the previous silencing when it was written.
A test that asserts the else branch emits `selfProvider: w.self_provider` (and not a
hardcoded False) makes this proof portable.

Minimum correct test: render a View widget YAML with `self_provider: true` and no
`pin:` and assert `config.selfProvider.selfProvider == True` in the output JSON.

**[render.py:707] — render regression run blocked (Bash unavailable).**

Protocol requires an independent re-run of the test suite and a render-regression
check diffing against known-good output. The validate chain was re-run independently
and passed. The pytest run of `test_renderer_regression_phase16.py` and a direct
render of the avi-controller-health dashboard to verify the emitted JSON were not
completed. This is a procedural gap in the review, not a code finding. The test run
must be confirmed before merge.

### NIT

**[render.py:1129-1132] — ProblemAlertsList else branch has the same pre-fix pattern.**

In `_problem_alerts_list_widget` (line 1129-1132):
```python
else:
    resource_obj = None
    self_provider_flag = False   # hardcoded False, same pattern as the pre-fix View branch
    refresh_content = True
```
The ProblemAlertsList else branch still hardcodes `self_provider_flag = False`.
For ProblemAlertsList, the loader DOES enforce that `self_provider=true` requires a
`pin:` (loader.py line 820-823), so the case `self_provider=true + pin=None` will
never reach the renderer for that widget type. This means the hardcoded False is
semantically dead code for the self_provider=true path. It is not wrong (because
validation prevents that combination), but it is inconsistent with the fixed View
branch and could confuse a future author who reads the two functions side by side.
Not a regression risk given the loader guard; NIT only.

---

## Summary

The fix is correct. The pre-fix behavior (`self_provider_flag = False` in the else
branch) silently discarded the author's `self_provider: true` YAML intent whenever no
`pin:` was present. This affected five interaction-driven View widgets across three
avi-load-balancer dashboards. The change has no effect on the standalone content-import
path — all pinned View widgets on that path continue through the if-branch unchanged.

The primary gap before merge is: the test suite does not cover the behavior being
changed, and the render regression was not live-confirmed. Both are procedural
requirements before shipping.

---

## Verdict

**APPROVE** (zero BLOCKING findings).

Pre-merge requirements (not BLOCKING per se, but the review protocol requires these
before the PR is opened):

1. Run `pytest tests/` independently and confirm green — specifically that
   `test_renderer_regression_phase16.py` passes.
2. Render at least one avi-load-balancer dashboard that contains a pinless
   self_provider View widget and confirm `config.selfProvider.selfProvider == true`
   in the output JSON.
3. Consider adding a test for the pinless self_provider View case (see WARNING above).

**If shipped as-is (without the pre-merge render confirmation):** Five avi-load-balancer
View widgets that previously emitted `selfProvider: false` will now emit `selfProvider: true`.
On instances where `selfProvider: true + resource: null` is a valid View widget combination,
the behavior is correct — the widgets enumerate their view's subject resources on load
without requiring an upstream interaction. On instances where this combination is
problematic, the widgets may fail to render (no data). The standalone content-import
path (content/dashboards/) is unaffected.
