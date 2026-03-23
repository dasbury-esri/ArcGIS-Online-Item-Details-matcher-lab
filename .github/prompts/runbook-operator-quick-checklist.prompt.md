# Quick Checklist: Daily Operator Go/No-Go

Use this one-page checklist for routine runs. If any no-go occurs, stop and resolve before continuing.

## 0) Pre-Run

- [ ] Correct notebook and helper versions selected.
- [ ] Correct ArcGIS account/environment confirmed.
- [ ] Output folder writable.
- [ ] Target terms approved.

Result: Go only if all four pass.

## 1) Setup and Authenticate

- [ ] Setup finishes without errors.
- [ ] Correct username/role displayed.
- [ ] Status indicates success.

Result: No-go on any auth/setup mismatch.

## 2) Scan

- [ ] Terms are correct.
- [ ] Optional cap is intentional.
- [ ] Scan completes with visible counts.
- [ ] Sample rows display.

Result: No-go if counts are missing, unexpected, or obviously incomplete.

## 3) Save Scan Outputs

- [ ] Paths are correct.
- [ ] Matches/errors/all-items files are created.

Result: No-go if any required file is missing.

## 4) Reload (If Used)

- [ ] Reload paths point to intended files.
- [ ] Reload completes and counts are plausible.

Result: No-go if parse fails or counts diverge unexpectedly.

## 5) Secondary Scan (If Used)

- [ ] Secondary scan is intentionally enabled.
- [ ] Secondary terms are approved.
- [ ] Run completes with clear counts.

Result: No-go if purpose or results are unclear.

## 6) Save Secondary Outputs (If Used)

- [ ] Secondary output paths are correct.
- [ ] Secondary files are created.

Result: No-go if expected files are missing.

## 7) Exact Filter (If Used)

- [ ] Filter value is approved.
- [ ] Filtered count matches intent.

Result: No-go if result set is unexpectedly broad or empty.

## 8) Dry Run

- [ ] Input HTML/template path is correct.
- [ ] Dry run completes.
- [ ] Planned update count is visible and plausible.

Result: No-go on unexplained mismatches.

## 9) Export Dry Run

- [ ] Export path is correct.
- [ ] File is created.
- [ ] Row count aligns with dry run.

Result: No-go if export is incomplete or inconsistent.

## 10) Create Review Report

- [ ] Report file is generated.
- [ ] Report opens and shows expected rows.
- [ ] Selected IDs filename is known.

Result: No-go if reviewer cannot confidently select items.

## 11) Commit Updates

Precheck:
- [ ] Load file summary is visible.
- [ ] Selected count matches reviewer intent.
- [ ] Confirmation phrase entered exactly.

Execute:
- [ ] Success/error summary appears.
- [ ] Result preview appears when successes exist.

Result: No-go if summaries are missing, ambiguous, or contradictory.

## 12) Export Final Results

- [ ] Success/error export paths are correct.
- [ ] Both exports complete.
- [ ] Counts reconcile with Step 11 summary.

Result: No-go if counts do not reconcile.

## Closeout (Required)

- [ ] Archive all run artifacts.
- [ ] Record operator, date/time, versions, terms, selected IDs source.
- [ ] Record final outcome and any remediation notes.

Result: Run is complete only after closeout evidence is captured.

## Immediate Stop Triggers

Stop immediately if any of these occur:

- [ ] Wrong account/environment.
- [ ] Unexpectedly large planned update volume.
- [ ] Selection file appears stale or from another run.
- [ ] Green status appears without supporting summary output.
- [ ] Any contradictory counts between steps.
