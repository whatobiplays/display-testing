# Comparison Database and Compatibility Specification

**Document ID:** SPEC-ANALYSIS-004  
**Status:** Ready for Implementation  
**Owner:** Daniel  
**Last Updated:** 2026-11-09  
**Depends On:** SPEC-ANALYSIS-001, SPEC-X-001, REF-THRESHOLD-001, PHASE-004  
**Supersedes:** None  
**Superseded By:** None

## 1. Purpose

Store comparable result projections and prevent invalid cross-device or cross-methodology comparisons.

## 2. Responsibilities

- Index accepted metric-result projections with **explicit `SessionId`, `ModeRunId`, mode-run role, attempt/result ID, completeness, and metric identity**. Preset screening is distinct from a fully evaluated preset.
- Evaluate compatibility separately per requested metric or method family, including operating luminance, protocol, meter, correction, patch/reference, analysis, and pursuit-speed/website/browser presentation method
- Maintain LCD and OLED anchor identities and remeasurement due dates
- Preserve historical methodology

## 3. Non-Responsibilities

- Mutating source sessions
- Ranking incompatible devices
- Automatically choosing anchors

## 4. Platform Applicability

Host-side shared comparison store.

## 5. Public Interfaces

- `ComparisonCatalog::index(EligibleResultProjection)` (each projection has session ID, mode-run ID/role, **stable `AcceptedMetricResultId`** for its immutable result, metric ID, scope: `PresetScreening | CompleteModeRun`, acceptance/eligibility and per-metric qualification plus partial/full session status)
- `ComparisonCatalog::compare(ComparisonRequest { left: ComparisonOperand, right: ComparisonOperand, metrics: MetricSet }) -> ComparisonResult`
- `ComparisonOperand { session_id: SessionId, selection: ModeRunSelection, metric_results: MetricResultSelections }`; `ModeRunSelection = FactoryDefaultComplete | SelectedBestComplete | ExplicitModeRun(ModeRunId)`.
- `MetricResultSelections = Map<MetricId, AcceptedMetricResultId>` is a **per-operand** mapping from a requested metric to the exact immutable accepted result for that metric in the operand's resolved session/mode run. The map may be empty if each requested metric resolves uniquely; its keys must be unique and belong to `ComparisonRequest.metrics`. **No implicit latest, first, best-on-read, or automatic cross-pairing.**
- `CompatibilityKey { metric_id, protocol, meter_policy, correction, patch_set, reference_profile, analysis_profile, operating_point?, capture_method?, external_source_profile? }`. External pursuit profile records official URL, test settings, site version if visible, browser/version, scale, observed timing/VSYNC, and method qualification; it is not a local source-content hash.

## 6. Data and State Model

- Compatibility outcome: `Compatible, CompatibleWithCaveats, Incompatible` per metric, plus an aggregate list of eligible and withheld axes; session-level incompatibility does not automatically invalidate unrelated metrics
- Every projected metric remains attributed to a specific session ID, mode-run ID, metric ID, recognized role (`FactoryDefault`, `SelectedBest`, other full preset, or `Screening`), scope, acceptance/eligibility, and immutable `AcceptedMetricResultId`/attempt. A role selector must resolve to **exactly one** complete mode run within the requested session or return `MissingSelection`/`AmbiguousSelection`, not silently select a different role. Mode-run and result selections are **independent per operand**; manufacturer-specific preset labels need not match.
- For each requested metric on each operand, first filter results to the resolved session, selected mode run, **same metric**, eligible **accepted** results, and required `CompleteModeRun` scope. A single candidate is the unique result and needs no explicit map entry; **two or more** require that metric's exact `AcceptedMetricResultId` in that operand's `metric_results` map; zero candidates fail. An explicit result is accepted only if it belongs to the same session, selected mode run, requested metric, accepted/eligible state, and complete-run scope; an invalid ID fails instead of falling back to a different candidate. No screening evidence is promoted into a complete-run comparison.
- Anchor remeasurement due every six months or after material method change

## 7. Workflows and State Transitions

- Index accepted metric projections from complete or expressly partial sessions, retaining explicit session/mode-run/scope/metric/result attribution. For **each operand independently**, resolve the requested mode-run role or ID, then resolve **each requested metric**: choose its sole eligible accepted complete-run result automatically, or require `metric_results[metric_id]` if several eligible accepted results remain. Reject zero results, ambiguous results without selection, map entries for unrequested metrics, duplicate map keys, and selected result IDs outside the resolved session, mode run, metric, eligible accepted status, or complete-run scope. Missing or invalid explicit selections never trigger a fallback. Only after resolving both operands and their metric results should per-metric compatibility be evaluated. Default-vs-default, selected-best-vs-selected-best, and intentional mixed-role comparisons are explicit distinct requests. `PresetScreening` cannot satisfy a complete-mode metric; screening-to-screening is a distinct, separately qualified future analysis scope, not an implicit fallback. Expose compatible axes and exclusions without hiding valid unrelated axes.

Illustrative request (identifiers are examples, not canonical metric or result IDs):

```text
ComparisonRequest {
  metrics: { average_delta_e2000 },
  left: ComparisonOperand {
    session_id: session_A,
    selection: FactoryDefaultComplete,
    metric_results: {} // exactly one eligible accepted result for this metric
  },
  right: ComparisonOperand {
    session_id: session_B,
    selection: SelectedBestComplete,
    metric_results: { average_delta_e2000: result_B_2 } // two eligible accepted results exist; select one explicitly
  }
}
```

The example requests a deliberate mixed-role comparison. If `session_A` instead has two eligible accepted `average_delta_e2000` results, its empty `metric_results` causes `AmbiguousMetricResult`; the right-hand selection does not resolve the left-hand ambiguity. If `result_B_2` belongs to another session, another mode run, another metric, a screening run, or an unaccepted/ineligible result, reject it as `ResultSelectionMismatch` rather than silently substituting a result.

## 8. Persistence

Separate derived catalog rebuildable from canonical sessions.

## 9. Concurrency and Cancellation

Indexing is idempotent by result projection hash and executes serially with other lab jobs.

## 10. Failure and Recovery

- Stale or missing source projection removes comparison eligibility
- Missing/ambiguous mode-run selection fails closed. Per operand and requested metric: no eligible accepted result returns `MissingMetricResult`; multiple candidates without an explicit map entry return `AmbiguousMetricResult`; a selected ID with mismatched session, mode run, metric, eligibility/acceptance or complete-run scope returns `ResultSelectionMismatch`; unrequested/duplicate metric-selection keys return `InvalidMetricResultSelections`. No last-indexed-wins, implicit fallback, cross-session selection, or screening-to-full conversion.
- Method mismatch is explicit
- External TestUFO page updates and unknown site versions cannot silently be considered identical. If browser timing/configuration evidence or methodology equivalence is unproven for a pursuit metric, withhold that comparison; unrelated valid metrics remain eligible.

## 11. Events and Observability

- Session indexed, comparison allowed/blocked, anchor due

## 12. Security and Privacy

Catalog excludes private evidence paths from public exports.

## 13. Performance Requirements

- Common two-device comparison under 100 ms for 1,000 sessions

## 14. Testing Requirements

- Per-metric compatibility matrix covering factory-default versus selected-best roles, explicit mixed-role comparisons, ambiguous or missing selected runs, screening-only versus full runs, multiple accepted results under one metric, manufacturer-specific preset names, mixed color/camera-method histories, alternative pursuit speeds, unknown/changed live-site configuration or browser timing, and out-of-tolerance luminance.
- **Result-selection contract tests:** one eligible accepted complete-run result auto-resolves when the operand's map is empty; two eligible results require an explicit `MetricId -> AcceptedMetricResultId` entry **on that operand**; independently ambiguous left/right operands fail even if the other side is fully specified. A valid explicit result wins only after validating its exact requested session, resolved mode-run ID, requested metric ID, accepted/eligible status and `CompleteModeRun` scope. Reject cross-session, wrong-mode-run, wrong-metric, rejected/unqualified, screening-only, unknown-result, duplicate-key and unrequested-metric entries without substitution; missing results and role ambiguity return distinct typed errors. Reversing operand order and changing index order must not change the selected accepted result.
- Anchor due-date tests with injected clock
- Catalog rebuild equivalence

## 15. Out of Scope

- Online database
- Community benchmarks

## 16. References

- [SPEC-X-001](../cross-cutting/spec-x-001-versioning-and-compatibility.md)
