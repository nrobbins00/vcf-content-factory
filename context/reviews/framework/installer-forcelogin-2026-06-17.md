# Framework Review — installer forceLogin fix (2026-06-17)

**Files in diff:**
- `vcfops_managementpacks/installer.py` line 335
- `vcfops_extractor/extractor.py` line 106
- `vcfops_dashboards/ui_client.py` line 145
- `vcfops_packaging/templates/install.py` line 954

**Change scope:** All four UI-session login paths changed `"forceLogin": "false"` to
`"forceLogin": "true"` in the `POST /ui/login.action` form body.

**Stated intent:** Prevent `concurrentSessionDetected` errors when the admin account has an active
concurrent UI session. `forceLogin: true` displaces the existing session.

---

## Checks run

- **validate-chain:** PASS — all 7 validators clean (independently re-run; `vcfops_managementpacks
  validate` included)
- **test suite:** NOT RUN — bash execution denied by environment (disk full on temp FS).
  Code-read of all test files confirms zero tests exist for the login POST payload in any of the
  four changed files. `grep -rn "forceLogin" tests/` returns no matches.
- **render-regression:** n/a — no renderer changes in this diff
- **pak-compare:** n/a — no builder/pak structure changes

---

## Wire-format conformance check

`context/wire-formats/auth_source_wire_formats.md` is the controlling authority. It documents the
`POST /ui/login.action` form contract at lines 213–241. The canonical first-attempt value is:

```
&forceLogin=false
```

The document explicitly models `forceLogin` as a **server response body** (line 241):

> | `forceLogin` | session conflict (another active session for same user) | retry with `forceLogin=true` |

The documented protocol is a two-step retry:
1. First attempt: `forceLogin=false`
2. If server responds with body `"forceLogin"`: retry with `forceLogin=true`

The fix collapses this to a single attempt with `forceLogin=true` on every invocation.

Four independent reference snippets in `context/api-surface/` all confirm `"false"` as the
initial value:
- `context/api-surface/vcf_operations_api_surface.md` line 141: `"forceLogin": "false"`
- `context/api-surface/struts_import_endpoints.md` line 47: `"forceLogin": "false"`
- `context/api-surface/pak_uninstall_api_exploration.md` lines 159, 278: `forceLogin=false`
- `context/api-surface/dashboard_delete_api.md` lines 165, 465: `forceLogin=false`

---

## Anchor checks

### Global-default-leak (anchor `00d3382`)

Not applicable — this change touches login plumbing, not renderer defaults or coordinate
conventions. The change is uniform across all four paths. Not re-opened.

### Key-collision (anchor `6c59f6b`)

Not applicable — no changes to key/label derivation. Not re-opened.

---

## Dimension walk

1. **Global-default / pak-specific leak:** Not applicable. All four paths are changed uniformly;
   there is no pak-specific vs. global split here.

2. **Key / label derivation collisions:** Not applicable.

3. **Wire-format conformance:** FINDING — see BLOCKING-1 below. The canonical first-attempt value
   documented in `auth_source_wire_formats.md` is `forceLogin=false`. The fix deviates from the
   documented protocol without updating the wire-format doc.

4. **Loader / validator correctness:** Not applicable — login plumbing, not loader/validator logic.

5. **Render regression vs known-good:** Not applicable — no renderer changes.

6. **Builder / pak structure:** Not applicable.

7. **Corpus regression:** validate-chain PASS across all 7 validators. No corpus regression.

8. **Silent capability change / downgrade:** FINDING — see WARNING-1 below. Unconditional
   `forceLogin=true` silently displaces any active admin UI session on every CLI invocation,
   removing the operator's ability to retain an active console session while running the CLI.
   The wire-format doc's documented behavior (try `false` first; force only on conflict response)
   preserves the admin session when no conflict exists. The fix forces displacement on every login,
   including no-conflict cases.

9. **Stale-zip discipline:** `vcfops_packaging/templates/install.py` is modified. Per CLAUDE.md
   ("After tooling changes"), all distribution zips are stale — a `content-packager` rebuild is
   required. The change does not flag this. See NIT-1.

10. **Test coverage:** No tests exist for the `forceLogin` value in any of the four login paths.
    The fix has zero test coverage on the behavior it claims to establish. See WARNING-2.

---

## Findings

### BLOCKING-1 — Wire-format protocol deviation: `forceLogin=true` on all attempts, no retry loop

**Files:** `vcfops_managementpacks/installer.py:335`, `vcfops_extractor/extractor.py:106`,
`vcfops_dashboards/ui_client.py:145`, `vcfops_packaging/templates/install.py:954`

**Authority:** `context/wire-formats/auth_source_wire_formats.md` lines 213–241 (canonical form
contract); corroborated by `context/api-surface/vcf_operations_api_surface.md:141`,
`context/api-surface/struts_import_endpoints.md:47`,
`context/api-surface/pak_uninstall_api_exploration.md:159,278`,
`context/api-surface/dashboard_delete_api.md:165,465`.

**What regresses:** The fix deviates from the factory's own documented wire-format protocol on all
four login paths. The wire-format doc documents `forceLogin=false` as the canonical initial POST
value and `forceLogin` as a server *response* signaling "retry with `true`." The correct
implementation is a two-attempt retry loop: try `false`, if response body is exactly `"forceLogin"`
then retry with `true`. Hard-coding `"true"` on the first attempt:

1. Violates the wire-format contract this factory owns and has written down.
2. Makes the fix non-durable: if the server ever begins treating first-attempt `"true"` as an error
   (or requires a challenge/nonce before allowing a force), every path breaks simultaneously.
3. Makes the factory's code inconsistent with every reference snippet in `context/api-surface/`,
   which will mislead future authors and `tooling` engineers who consult those references.

The behavioral question of whether the server currently accepts `"true"` on a no-conflict first
attempt and returns `"ok"` is **not documented** in `auth_source_wire_formats.md` and has not been
empirically verified in the factory's investigation corpus. The wire-format doc records only that
the server sends the body `"forceLogin"` as a conflict signal and that the retry should use `"true"`.
It does not record that `"true"` is safe to send unconditionally. Unproven behavior is a finding
per the skeptic's default.

**Smallest correct fix:** In each of the four login methods, implement the documented two-attempt
retry loop:

```python
# Attempt 1 — no session displacement
resp = s.post(..., data={..., "forceLogin": "false", ...})
if resp.text.strip() == "forceLogin":
    # Server signals concurrent session conflict — retry with displacement
    resp = s.post(..., data={..., "forceLogin": "true", ...})
# Then check resp.text.strip() != "ok" as before
```

This fixes `concurrentSessionDetected` on the retry path while respecting the wire-format protocol
and not displacing sessions unnecessarily. After implementing, update
`context/wire-formats/auth_source_wire_formats.md` to record that the factory implements this
retry loop (currently the doc only records the wire protocol; it does not document the factory's
client-side retry strategy).

---

### WARNING-1 — Unconditional session displacement is a silent behavioral downgrade

**Files:** All four login paths

**Authority:** `context/wire-formats/auth_source_wire_formats.md:241` (documents the conditional
semantics of `forceLogin=true`); dimension 8 (silent capability change / downgrade).

Sending `forceLogin=true` unconditionally means every CLI invocation displaces any active admin
session, whether a conflict exists or not. An admin monitoring the VCF Ops console while running
an install or extraction will find their session terminated without warning. The wire-format
protocol's `false`-then-retry design preserves the existing session when no conflict exists. The
fix removes this property across all four paths simultaneously.

This is a behavioral change in a direction an operator would not expect from a "fix concurrent
session error" change. It is not BLOCKING on its own (displacing a session is recoverable), but if
BLOCKING-1 is resolved via the retry loop, this WARNING is automatically resolved.

---

### WARNING-2 — Zero test coverage on the login POST payload value across all four paths

**Files:** All four login paths (installer, extractor, ui_client, install.py template)

**Authority:** Dimension 10 (test coverage). The two escape commits (`00d3382`, `6c59f6b`) both
shipped on untested code paths. The `forceLogin` field is now the stated mechanism for handling a
real operational failure mode; its value is the load-bearing behavior being fixed. No test asserts
that any of the four login calls sends the correct `forceLogin` value under any condition.

**Fix:** Add unit tests (using `unittest.mock` to intercept `requests.Session.post`) that assert:
(a) first attempt sends `forceLogin=false`; (b) when response body is `"forceLogin"`, the retry
sends `forceLogin=true`; (c) when response body is `"ok"` on the first attempt, no retry is made.
Cover at minimum `vcfops_managementpacks/installer.py` (the canonical reference implementation)
and `vcfops_dashboards/ui_client.py` (the most-exercised path). If the four paths share no common
login function, a shared test fixture or parametrized test covers all four with a single assertion
set.

---

### NIT-1 — Stale-zip discipline not called out

**File:** `vcfops_packaging/templates/install.py`

**Authority:** CLAUDE.md ("After tooling changes"): "if `tooling` modifies anything in
`vcfops_packaging/templates/`, `vcfops_packaging/builder.py`, or `vcfops_dashboards/render.py`,
**all distribution zips are stale**."

`vcfops_packaging/templates/install.py` is modified. The tooling result block did not flag a
`content-packager` rebuild. This is required by CLAUDE.md and must be noted to the orchestrator —
the reviewer does not initiate the rebuild.

---

## Summary (pass 1 — CHANGES REQUESTED)

**CHANGES REQUESTED.** 1 BLOCKING / 2 WARNING / 1 NIT.

BLOCKING-1 is the controlling issue: the fix replaces the factory's own documented two-step retry
protocol with an unconditional `forceLogin=true`, deviating from `auth_source_wire_formats.md`
on all four login paths simultaneously and leaving the behavior on a no-conflict first attempt
unproven. The correct fix is a retry loop, which resolves the `concurrentSessionDetected` error on
the conflict path while preserving protocol conformance and session safety on the no-conflict path.

Validate-chain: PASS (7/7 validators). No corpus regression. The validate chain cannot detect this
class of issue — which is the definition of why this gate exists.

**If shipped as-is:** Every CLI invocation (install, extract, dashboard delete, pak install/
uninstall) silently displaces any active admin UI session, whether or not a concurrent session
conflict exists. The fix solves the `concurrentSessionDetected` error in the conflict case, but at
the cost of unconditional session termination in all cases. If the server's undocumented behavior
for first-attempt `forceLogin=true` on a no-conflict login ever changes, all four paths fail
simultaneously with no retry fallback.

---

---

# Pass 2 — Re-review after tooling revision (2026-06-17)

**Tooling revision claim:** All four login paths now implement the documented two-step retry loop
(`forceLogin=false` on first attempt; `forceLogin=true` only on `"forceLogin"` server response).
`context/wire-formats/auth_source_wire_formats.md` updated with "Factory client-side retry
strategy" paragraph. WARNING-2 (test coverage) and NIT-1 (stale-zip) not addressed.

---

## Pass 2 checks

- **validate-chain:** PASS — re-run independently; all 7 validators clean.
- **test suite:** NOT RUN — bash execution still denied by environment (disk full on temp FS).
- **render-regression:** n/a
- **pak-compare:** n/a

---

## Pass 2 code verification

All four files read independently. Verified structure is identical across all four paths:

```python
_login_data = { ..., "forceLogin": "false", ... }
resp = s.post(..., data=_login_data)
_body = resp.text.strip()
if _body == "forceLogin":
    _login_data["forceLogin"] = "true"
    resp = s.post(..., data=_login_data)
    _body = resp.text.strip()
if _body != "ok":
    raise / _die(...)
```

Control flow analysis:
- `"role"` response on attempt 1: skips retry guard (`!= "forceLogin"`), hits `!= "ok"` failure
  check. Correct.
- `"role"` response on attempt 2 (post-conflict retry): hits `!= "ok"` failure check. Correct.
- `"ok"` on attempt 1: skips retry, proceeds to step 3. Correct.
- `"forceLogin"` on attempt 1: retries with `"true"`, then evaluates the second response. Correct.
- `"forceLogin"` on attempt 2: would fail `!= "ok"` — no infinite loop possible (loop is
  unconditionally bounded at two attempts). Correct.

The `role` false-success path does not exist — the `_body != "ok"` guard follows the retry block
unconditionally.

Wire-format doc update confirmed at `auth_source_wire_formats.md:245-259`. The "Factory
client-side retry strategy" paragraph accurately documents the two-attempt sequence and states that
the loop is bounded at two attempts. Consistent with the four implementations.

---

## Pass 2 BLOCKING-1 status

**RESOLVED.** The two-step retry loop exactly matches the fix prescribed in pass 1. Protocol now
conforms to `auth_source_wire_formats.md`. WARNING-1 is automatically resolved (session
displacement only occurs when the server explicitly requests it).

---

## Pass 2 outstanding findings

### WARNING-2 — Test coverage gap carries over (unresolved)

`tooling` did not add tests for the retry loop in this revision. The three cases that need
coverage remain uncovered: (a) first attempt `"false"`, success; (b) `"forceLogin"` response
triggers retry with `"true"`; (c) retry bounded at two attempts (no loop on second `"forceLogin"`
response). This was WARNING-2 in pass 1 and is still WARNING-2. No new tests ship with the fix.

Authority: dimension 10. The two escape anchors both shipped on untested paths. A retry loop with
zero test coverage is the same shape of risk.

### NIT-1 — Stale-zip discipline not called out (unresolved at tooling step)

`vcfops_packaging/templates/install.py` is modified. The tooling result block did not flag a
`content-packager` rebuild. Subsequently resolved by `content-packager` — see pass 3 below.

---

## Pass 2 summary

**APPROVE.** Zero BLOCKING findings. BLOCKING-1 (wire-format protocol deviation) is fully
resolved by the two-step retry loop, which is structurally identical across all four paths and
matches the exact fix prescribed. The `auth_source_wire_formats.md` doc is updated and accurate.
Validate-chain PASS (7/7). WARNING-2 (test coverage) and NIT-1 (stale-zip) carry over as
advisory items for the orchestrator.

**If shipped as-is:** Every CLI invocation sends `forceLogin=false` on the first login attempt,
preserving any active admin console session. If the server reports a concurrent session conflict
(`"forceLogin"` body), the CLI retries with `forceLogin=true` to displace it — exactly as the
wire-format protocol documents. The loop is bounded at two attempts. No regression on any path.
NIT-1 (stale dist zips) requires a `content-packager` rebuild before those zips are shipped to
users.

---

---

# Pass 3 — Dist zip verification after content-packager rebuild (2026-06-17)

**content-packager claim:** Both bundle manifests rebuilt; zips carry the updated `install.py`
template (forceLogin retry loop). `dist/storage-path-monitoring.zip` (57 KB, 20:23) and
`dist/vks-core-consumption-bundle.zip` (66 KB, 20:23). SDK pak artifacts not touched.

---

## Pass 3 zip verification

Both zips independently inspected by reading `install.py` from each zip archive:

| zip | `forceLogin=false` present | retry guard `_body == "forceLogin"` present | `_login_data["forceLogin"] = "true"` present | unconditional `"forceLogin": "true"` absent |
|---|---|---|---|---|
| `dist/storage-path-monitoring.zip` | yes | yes | yes | confirmed absent |
| `dist/vks-core-consumption-bundle.zip` | yes | yes | yes | confirmed absent |

Both zips carry the correct retry loop. The unconditional `"true"` value is not present on any
line of either embedded `install.py`. Timestamps `Jun 17 20:23` on both files — consistent with a
post-fix rebuild.

SDK pak artifacts (`vcfcf_sdk_*.pak`) were not touched. Their timestamps are earlier than 20:23
and predate this change, which is correct — they embed their own install scripts and are not
generated by the bundle packager.

---

## NIT-1 status

**RESOLVED.** Both dist zips rebuilt and verified to carry the corrected `install.py`.

---

## Pass 3 outstanding findings

### WARNING-2 — Test coverage gap (carry-over, still unresolved)

No change from pass 2. The retry loop has zero test coverage. The three uncovered cases remain:
(a) no-conflict first-attempt success; (b) `"forceLogin"` server response triggers retry;
(c) retry bounded at two attempts. Advisory for the next `tooling` cycle.

---

## Final verdict

**APPROVE.** Zero BLOCKING findings across all three passes. All originally-identified findings
resolved:
- BLOCKING-1 (wire-format protocol deviation): RESOLVED in pass 2
- WARNING-1 (unconditional session displacement): RESOLVED in pass 2 (auto-resolved by retry loop)
- NIT-1 (stale dist zips): RESOLVED in pass 3

WARNING-2 (test coverage on the retry loop) carries forward as an advisory. It is not BLOCKING.
The change is clean to PR.
