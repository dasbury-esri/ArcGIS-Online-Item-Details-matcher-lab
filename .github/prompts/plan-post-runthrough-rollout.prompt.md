# Plan: Post-Runthrough Rollout After Variable Renaming

This plan starts only after both prerequisites are complete:

1. A full end-to-end notebook runthrough succeeds locally.
2. Semantic variable/context-key renaming is complete and validated.

## Strategy

Ship in controlled phases with explicit gates, measurable success criteria, and a documented rollback path. Do not combine large functional changes with rollout steps in the same patch set.

## Scope

- Notebook UX and callback wiring stability after semantic renaming.
- Data integrity for scan, dry run, report generation, edit execution, and exports.
- Operational readiness for non-technical users.
- Optional undo/rollback capability planning and staged introduction.

## Non-Goals

- New feature expansion unrelated to stability and rollout confidence.
- Broad UI redesign during rollout window.
- Parallel refactors to unrelated helper modules.

## Entry Criteria (Must Be True Before Phase 1)

1. Full runthrough has been executed from setup through final export at least once without manual code intervention.
2. No stale positional variable names remain (for example `inputN`, `outputN`, `btnN`, `statusN`) unless explicitly documented as deferred.
3. Notebook-to-helper context contracts are validated in all steps.
4. Known issues list is triaged and either fixed or accepted with documented mitigations.
5. Baseline artifacts from a clean run are saved for comparison:
- `scan_matches.csv`
- `scan_errors.csv`
- `scan_all_items.csv`
- `dry_run_results.csv`
- `dry_run_report.html`
- `update_successes.csv`
- `update_errors.csv`

## Rollout Phases

### Phase 1: Stabilization Pass (Local)

Goal: confirm rename stability and operational parity.

Tasks:
1. Execute two consecutive full local runs without kernel restart in between.
2. Confirm button bindings, status updates, and output rendering for each step.
3. Verify generated files are written to expected output paths.
4. Compare key row counts and item IDs against baseline artifacts.
5. Record any regressions with reproduction notes.

Exit criteria:
1. Zero blocker regressions.
2. No missing output rendering in button callback flows.
3. Parity confirmed for scan/dry-run/update/export counts within expected tolerances.

### Phase 2: Controlled Pilot (Small Real Dataset)

Goal: validate behavior on real organizational data with limited blast radius.

Tasks:
1. Run scan and dry-run against a constrained term set and limited match volume.
2. Generate report and process a small reviewed selection file.
3. Apply edits to a pilot set of items only.
4. Export and inspect success/error outputs.
5. Capture operator feedback on clarity of Step 10 and Step 11 flows.

Exit criteria:
1. Pilot completes with no unexpected edits.
2. Error rate is understood and acceptable.
3. Operator can complete workflow without code-level intervention.

### Phase 3: Expanded Rollout (Production Procedure)

Goal: move to normal operational usage with safeguards.

Tasks:
1. Publish runbook notes for operators (inputs, expected outputs, failure handling).
2. Require dry run + report review before every apply step.
3. Require explicit confirmation phrase for edits.
4. Archive all output artifacts per run for audit trail.
5. Use a change log entry per run including date, operator, and target terms.

Exit criteria:
1. At least two full production-style runs complete successfully.
2. No unexplained count mismatch between dry run plan and update results.
3. Repeatability confirmed by different operators.

### Phase 4: Hardening and Optional Undo Introduction

Goal: add controlled rollback capability after stable rollout.

Tasks:
1. Capture pre-edit snapshot (`item_id`, old `licenseInfo`, planned new `licenseInfo`, timestamp).
2. Save applied-edits log (items actually changed).
3. Implement undo preview + confirm + execute flow with conflict checks.
4. Export undo successes/errors for audit.
5. Validate undo on a pilot subset before broad use.

Exit criteria:
1. Undo process restores expected content for successful pilot cases.
2. Conflict behavior is explicit and logged.
3. Documentation updated with undo limitations and procedure.

## Validation Matrix

Validate each phase across these dimensions:

1. Functional correctness:
- Scan counts, dry-run counts, selected IDs behavior, update/export outputs.

2. UI reliability:
- Status messages and output widgets render consistently for all button callbacks.

3. Data integrity:
- `item_id` set consistency across dry-run, selected IDs, and applied updates.

4. Safety controls:
- Confirmation phrase required, precheck summary visible, no silent broad update.

5. Performance:
- Acceptable runtime for full scan and update operations in expected org size.

## Rollback Plan (Operational)

If a rollout phase fails:

1. Stop progressing to next phase.
2. Revert to the last known-good notebook/helper pair.
3. Use archived artifacts to identify divergence point.
4. Re-run from dry run with pilot-sized selection before resuming rollout.

If undo capability is already implemented:

1. Use applied-edits log + pre-edit snapshot to target rollback set.
2. Run undo in pilot mode first.
3. Expand undo only after preview confirms expected item count.

## Ownership and Artifacts

Per run, archive:

1. Notebook revision identifier.
2. Helper revision identifier.
3. Input terms used.
4. Selected IDs file used.
5. Output CSV/HTML artifacts.
6. Brief run notes (successes, errors, mitigations).

## Suggested Execution Checklist

1. Confirm prerequisites complete.
2. Run Phase 1 stabilization and sign off.
3. Run Phase 2 pilot and sign off.
4. Run Phase 3 expanded rollout and sign off.
5. Start Phase 4 optional undo implementation only after stable rollout window.
