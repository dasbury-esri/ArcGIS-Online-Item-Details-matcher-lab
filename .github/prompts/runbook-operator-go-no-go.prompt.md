# Runbook: Operator Go/No-Go Checks Per Notebook Run

Use this runbook during every production-style notebook execution. Stop at any no-go and resolve before continuing.

## Pre-Run Gate (Go/No-Go)

1. Confirm you are using the approved notebook and helper revisions for this run.
2. Confirm output directory is writable and has enough space.
3. Confirm target terms were reviewed and approved.
4. Confirm backup/audit location is available for exported artifacts.

Go if all checks pass.
No-go if any check fails.

## Step 1: Setup and Authenticate

Checks:
1. Setup completes without exception.
2. Authenticated username and role are displayed.
3. Status shows completion (not error).

Go if all checks pass.
No-go if auth fails, wrong account is shown, or setup output indicates missing dependencies.

## Step 2: Scan Your Content

Checks:
1. Input terms match approved request.
2. Optional cap is either blank (full run) or explicitly approved.
3. Scan completes and outputs match/error counts.
4. Sample results display in output.

Go if counts and sample output look expected.
No-go if scan fails, produces empty results unexpectedly, or appears to stop prematurely.

## Step 3: Save Scan Results

Checks:
1. Output paths are correct.
2. Save completes successfully.
3. Files exist for matches/errors/all-items.

Go if all files are created.
No-go if any required file is missing.

## Step 4: Optional Reload From Previous Scan

Checks:
1. Input file paths point to intended run artifacts.
2. Reload completes without parse errors.
3. Reloaded counts are plausible compared with source files.

Go if reload integrity is confirmed.
No-go if counts diverge unexpectedly or parse fails.

## Step 5: Secondary Scan (Optional)

Checks:
1. Secondary scan is intentionally enabled.
2. Secondary terms are approved and distinct from primary intent.
3. Run completes with clear counts.

Go if secondary intent is valid and results are expected.
No-go if operator cannot explain why secondary scan is needed.

## Step 6: Save Secondary Scan Results (Optional)

Checks:
1. Secondary output paths are correct.
2. Save completes and files exist.

Go if outputs are saved.
No-go if files are missing or overwritten unintentionally.

## Step 7: Exact Match Filter (Optional)

Checks:
1. Exact filter value is explicitly approved.
2. Filtered count aligns with intent.

Go if filtered set is correct.
No-go if filter appears over-broad or empty unexpectedly.

## Step 8: Dry Run

Checks:
1. Input HTML/template path is correct.
2. Dry run completes successfully.
3. Planned update count is visible and plausible.
4. No unexpected parse/transform errors are reported.

Go if dry run output is credible.
No-go if any unexplained mismatch appears.

## Step 9: Export Dry Run Results

Checks:
1. Dry-run export path is correct.
2. Export file is created.
3. Row count matches dry-run plan expectations.

Go if export validates.
No-go if exported data is incomplete or inconsistent.

## Step 10: Create Review Report

Checks:
1. Report file is generated successfully.
2. Report opens and shows expected rows.
3. Selection file name is known and communicated to reviewer.

Go if reviewer can complete selection flow.
No-go if report is unreadable or row set is wrong.

## Step 11: Commit Updates

Checks before execute:
1. Load file precheck completes and summary is visible.
2. Selected ID count matches reviewer expectation.
3. Operator verifies this is the intended run and selection set.
4. Confirmation phrase is typed exactly.

Checks after execute:
1. Success/error summary appears.
2. First rows preview appears for successes when available.

Go if precheck and execution summaries are both consistent.
No-go if precheck summary is missing, selection count is wrong, or execution output is ambiguous.

## Step 12: Export Final Results

Checks:
1. Success/error export paths are correct.
2. Final CSV exports complete.
3. Success and error counts reconcile with Step 11 summary.

Go if reconciliation passes.
No-go if counts do not reconcile.

## Post-Run Closeout Gate (Required)

1. Archive all run artifacts:
- scan outputs
- dry-run export
- review report
- final success/error exports
2. Record run metadata:
- date/time
- operator
- notebook/helper revision
- target terms
- selected IDs source file
3. Record outcome:
- completed successfully, or
- halted with no-go reason and remediation notes

Go if closeout evidence is complete.
No-go if artifacts or metadata are missing.

## Immediate Stop Conditions

Stop the run immediately if any of the following occurs:

1. Wrong account or environment is detected.
2. Planned update volume is materially larger than expected.
3. Selection file appears stale or from a different run.
4. Status is green but no supporting output/summary appears.
5. Any step reports ambiguous or contradictory counts.

When stopped, do not continue to the next step until the issue is explained and documented.
