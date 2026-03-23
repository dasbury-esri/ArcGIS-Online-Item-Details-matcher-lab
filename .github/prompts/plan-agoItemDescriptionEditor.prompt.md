# Plan

1. Implement Step 9 embedded report rendering in notebook output (iframe/HTML display) as the primary UX path.
2. Add large-report safeguards (height control, optional pagination/filtering, fallback download).
3. Prioritize removing dependence on external /files launch for the user review path.
4. Patch Step 9/report display logic to render the report inline in notebook output and validate behavior with realistic large dry-run report sizes.

## Deferred Naming Refactor

Do not start the renaming work until the entire local workflow has been exercised end-to-end once on the local network. The current naming is brittle, but the safer order is: verify behavior first, then rename with confidence.

### Goal

Replace positional widget/context names such as `input6`, `output9`, and `btn11` with stable semantic names that describe purpose rather than notebook position. The refactor should update both notebook-local widget variables and any `context[...]` keys consumed by `helper_functions.py`.

### Naming Principles

1. Prefer semantic, feature-based names over step-number names.
2. Use consistent suffixes such as `_input`, `_button`, `_status`, `_output`, `_checkbox`, and `_container`.
3. Keep notebook variable names and shared `context[...]` keys aligned.
4. Treat `context[...]` keys as internal API contracts between notebook cells and helper functions.
5. Rename producer and consumer code together to avoid transient breakage.
6. Avoid embedding step numbers in names unless they are part of the actual domain meaning.

### Approved Target Naming Scheme

Setup/auth

- `setup_output`
- `setup_button`
- `setup_status`
- `auth_container`

Primary scan

- `scan_terms_input`
- `scan_button`
- `scan_status`
- `scan_output`

Save primary scan

- `scan_matches_path_input`
- `scan_errors_path_input`
- `scan_all_items_path_input`
- `save_scan_button`
- `save_scan_status`
- `save_scan_output`

Reload scan

- `reload_matches_path_input`
- `reload_errors_path_input`
- `reload_all_items_path_input`
- `reload_scan_button`
- `reload_scan_status`
- `reload_scan_output`

Secondary scan

- `secondary_scan_enabled_checkbox`
- `secondary_scan_terms_input`
- `secondary_scan_button`
- `secondary_scan_status`
- `secondary_scan_output`

Save secondary scan

- `secondary_matches_path_input`
- `secondary_errors_path_input`
- `secondary_all_items_path_input`
- `save_secondary_scan_button`
- `save_secondary_scan_status`
- `save_secondary_scan_output`

Exact filter

- `exact_match_input`
- `exact_match_button`
- `exact_match_status`
- `exact_match_output`

Dry run

- `dry_run_template_path_input`
- `dry_run_button`
- `dry_run_status`
- `dry_run_output`

Dry run export

- `dry_run_export_path_input`
- `dry_run_export_button`
- `dry_run_export_status`
- `dry_run_export_output`

Report

- `report_path_input`
- `selection_json_name_input`
- `create_report_button`
- `create_report_status`
- `create_report_output`

Apply edits

- `selected_ids_to_edit_path_input`
- `apply_edits_confirmation_input`
- `apply_edits_button`
- `apply_edits_status`
- `apply_edits_output`

Final export

- `edit_successes_path_input`
- `edit_errors_path_input`
- `export_final_results_button`
- `export_final_results_status`
- `export_final_results_output`

### Suggested Execution Order For The Refactor

1. Finish one full local end-to-end pass of the current workflow without additional renaming.
2. Freeze any notebook step-order changes before starting the rename.
3. Rename one workflow section at a time in the notebook cells.
4. Update matching `context[...]` keys in the same section immediately.
5. Update the corresponding helper lookups and status/output references in `helper_functions.py` in the same patch set.
6. Validate after each section rather than doing the entire notebook in one large rename.
7. Run a final sweep for stale positional names such as `input\d+`, `output\d+`, `btn\d+`, and `status\d+`.

### Suggested Refactor Batches

1. Setup/auth and primary scan.
2. Save/reload scan.
3. Secondary scan and secondary save.
4. Exact filter and dry run.
5. Dry run export and report.
6. Apply edits and final export.

### Validation Checklist After Renaming

1. Every button still binds to the intended callback.
2. Each callback finds the expected `context[...]` keys.
3. Notebook outputs still appear in the intended output widget rather than the cell body.
4. Dry run, report creation, edit application, and final export still work end-to-end.
5. No stale positional widget names remain in the notebook or helpers unless intentionally deferred.

## Mechanical Rename Map

Use this as the authoritative current-to-target mapping when the rename starts. Apply notebook-local variable renames and matching `context[...]` key renames in the same patch set for each section.

### Step 1: Setup/auth

Notebook variables and context keys

- `output1` -> `setup_output`
- `context["output1"]` -> `context["setup_output"]`
- `btn1` -> `setup_button`
- `status1` -> `setup_status`
- `context["status1"]` -> `context["setup_status"]`
- `auth_container` -> `auth_container` (no change)
- `context["auth_container"]` -> `context["auth_container"]` (no change)

Helper touchpoints

- `setup_notebook_btn`: `context.get("output1")` -> `context.get("setup_output")`
- Notebook binding: status key `"status1"` -> `"setup_status"`
- Notebook binding: output key `"output1"` -> `"setup_output"`

### Step 2: Primary scan

Notebook variables and context keys

- `output2` -> `scan_output`
- `context["output2"]` -> `context["scan_output"]`
- `input2` -> `scan_terms_input`
- `context["input2"]` -> `context["scan_terms_input"]`
- `btn2` -> `scan_button`
- `status2` -> `scan_status`
- `context["status2"]` -> `context["scan_status"]`
- `help2` -> optional rename to `scan_help_html`

Helper touchpoints

- `bind_primary_scan_with_cancel` default args:
	- `status_key="status2"` -> `status_key="scan_status"`
	- `output_key="output2"` -> `output_key="scan_output"`
	- `input_key="input2"` -> `input_key="scan_terms_input"`
- `run_primary_scan_btn`:
	- `context.get("output2")` -> `context.get("scan_output")`
	- `context.get("input2")` -> `context.get("scan_terms_input")`

### Step 3: Save primary scan

Notebook variables and context keys

- `output3` -> `save_scan_output`
- `context["output3"]` -> `context["save_scan_output"]`
- `input3_matches` -> `scan_matches_path_input`
- `context["input3_matches"]` -> `context["scan_matches_path_input"]`
- `input3_errors` -> `scan_errors_path_input`
- `context["input3_errors"]` -> `context["scan_errors_path_input"]`
- `input3_all_items` -> `scan_all_items_path_input`
- `context["input3_all_items"]` -> `context["scan_all_items_path_input"]`
- `btn3` -> `save_scan_button`
- `status3` -> `save_scan_status`
- `context["status3"]` -> `context["save_scan_status"]`

Helper touchpoints

- `save_scan_outputs_btn`:
	- `context.get("output3")` -> `context.get("save_scan_output")`
	- `context.get("input3_matches")` -> `context.get("scan_matches_path_input")`
	- `context.get("input3_errors")` -> `context.get("scan_errors_path_input")`
	- `context.get("input3_all_items")` -> `context.get("scan_all_items_path_input")`
- Notebook binding:
	- status key `"status3"` -> `"save_scan_status"`
	- output key `"output3"` -> `"save_scan_output"`

### Step 4: Reload scan

Notebook variables and context keys

- `output4` -> `reload_scan_output`
- `context["output4"]` -> `context["reload_scan_output"]`
- `input4_matches` -> `reload_matches_path_input`
- `context["input4_matches"]` -> `context["reload_matches_path_input"]`
- `input4_errors` -> `reload_errors_path_input`
- `context["input4_errors"]` -> `context["reload_errors_path_input"]`
- `input4_all_items` -> `reload_all_items_path_input`
- `context["input4_all_items"]` -> `context["reload_all_items_path_input"]`
- `btn4` -> `reload_scan_button`
- `status4` -> `reload_scan_status`
- `context["status4"]` -> `context["reload_scan_status"]`

Helper touchpoints

- `load_previous_scan_btn`:
	- `context.get("output4")` -> `context.get("reload_scan_output")`
	- `context.get("input4_matches")` -> `context.get("reload_matches_path_input")`
	- `context.get("input4_errors")` -> `context.get("reload_errors_path_input")`
	- `context.get("input4_all_items")` -> `context.get("reload_all_items_path_input")`
- Notebook binding:
	- status key `"status4"` -> `"reload_scan_status"`
	- output key `"output4"` -> `"reload_scan_output"`

### Step 5: Secondary scan

Notebook variables and context keys

- `output5` -> `secondary_scan_output`
- `context["output5"]` -> `context["secondary_scan_output"]`
- `checkbox5` -> `secondary_scan_enabled_checkbox`
- `context["checkbox5"]` -> `context["secondary_scan_enabled_checkbox"]`
- `input5` -> `secondary_scan_terms_input`
- `context["input5"]` -> `context["secondary_scan_terms_input"]`
- `btn5` -> `secondary_scan_button`
- `status5` -> `secondary_scan_status`
- `context["status5"]` -> `context["secondary_scan_status"]`
- `help5` -> optional rename to `secondary_scan_help_html`

Helper touchpoints

- `run_secondary_scan_btn`:
	- `context.get("output5")` -> `context.get("secondary_scan_output")`
	- `context.get("checkbox5")` -> `context.get("secondary_scan_enabled_checkbox")`
	- `context.get("input5")` -> `context.get("secondary_scan_terms_input")`
- Notebook binding:
	- status key `"status5"` -> `"secondary_scan_status"`
	- output key `"output5"` -> `"secondary_scan_output"`

### Step 6: Save secondary scan

Notebook variables and context keys

- `output6` -> `save_secondary_scan_output`
- `context["output6"]` -> `context["save_secondary_scan_output"]`
- `input6_secondary_matches` -> `secondary_matches_path_input`
- `context["input6_secondary_matches"]` -> `context["secondary_matches_path_input"]`
- `input6_secondary_errors` -> `secondary_errors_path_input`
- `context["input6_secondary_errors"]` -> `context["secondary_errors_path_input"]`
- `input6_secondary_all_items` -> `secondary_all_items_path_input`
- `context["input6_secondary_all_items"]` -> `context["secondary_all_items_path_input"]`
- `btn6` -> `save_secondary_scan_button`
- `status6` -> `save_secondary_scan_status`
- `context["status6"]` -> `context["save_secondary_scan_status"]`

Helper touchpoints

- `save_secondary_scan_outputs_btn`:
	- `context.get("output6")` -> `context.get("save_secondary_scan_output")`
	- `context.get("input6_secondary_matches")` -> `context.get("secondary_matches_path_input")`
	- `context.get("input6_secondary_errors")` -> `context.get("secondary_errors_path_input")`
	- `context.get("input6_secondary_all_items")` -> `context.get("secondary_all_items_path_input")`
- Notebook binding:
	- status key `"status6"` -> `"save_secondary_scan_status"`
	- output key `"output6"` -> `"save_secondary_scan_output"`

### Step 7: Exact filter

Notebook variables and context keys

- `output7` -> `exact_match_output`
- `context["output7"]` -> `context["exact_match_output"]`
- `input7` -> `exact_match_input`
- `context["input7"]` -> `context["exact_match_input"]`
- `btn7` -> `exact_match_button`
- `status7` -> `exact_match_status`
- `context["status7"]` -> `context["exact_match_status"]`

Helper touchpoints

- `run_strict_match_filter_btn`:
	- `context.get("output7")` -> `context.get("exact_match_output")`
	- `context.get("input7")` -> `context.get("exact_match_input")`
- Notebook binding:
	- status key `"status7"` -> `"exact_match_status"`
	- output key `"output7"` -> `"exact_match_output"`

### Step 8: Dry run

Notebook variables and context keys

- `output8` -> `dry_run_output`
- `context["output8"]` -> `context["dry_run_output"]`
- `input8` -> `dry_run_template_path_input`
- `context["input8"]` -> `context["dry_run_template_path_input"]`
- `btn8` -> `dry_run_button`
- `status8` -> `dry_run_status`
- `context["status8"]` -> `context["dry_run_status"]`

Helper touchpoints

- `run_dry_run_with_file_btn`:
	- `context.get("input8")` -> `context.get("dry_run_template_path_input")`
- `dry_run_btn`:
	- `context.get("output8")` -> `context.get("dry_run_output")`
- Notebook binding:
	- status key `"status8"` -> `"dry_run_status"`
	- output key `"output8"` -> `"dry_run_output"`

### Step 9: Dry run export

Notebook variables and context keys

- `output9` -> `dry_run_export_output`
- `context["output9"]` -> `context["dry_run_export_output"]`
- `input9_csv_name` -> `dry_run_export_path_input`
- `context["input9_csv_name"]` -> `context["dry_run_export_path_input"]`
- `btn9` -> `dry_run_export_button`
- `status9` -> `dry_run_export_status`
- `context["status9"]` -> `context["dry_run_export_status"]`

Helper touchpoints

- `export_dry_run_btn`:
	- `context.get("output9")` -> `context.get("dry_run_export_output")`
	- `context.get("input9_csv_name")` -> `context.get("dry_run_export_path_input")`
- Notebook binding:
	- status key `"status9"` -> `"dry_run_export_status"`
	- output key `"output9"` -> `"dry_run_export_output"`

### Step 10: Report

Notebook variables and context keys

- `output10` -> `create_report_output`
- `context["output10"]` -> `context["create_report_output"]`
- `input10_report_name` -> `report_path_input`
- `context["input10_report_name"]` -> `context["report_path_input"]`
- `input10_selection_json` -> `selection_json_name_input`
- `context["input10_selection_json"]` -> `context["selection_json_name_input"]`
- `btn10` -> `create_report_button`
- `status10` -> `create_report_status`
- `context["status10"]` -> `context["create_report_status"]`

Helper touchpoints

- `create_report_btn`:
	- `context.get("output10")` -> `context.get("create_report_output")`
	- `context.get("input10_report_name")` -> `context.get("report_path_input")`
	- `context.get("input10_selection_json")` -> `context.get("selection_json_name_input")`
- Notebook binding:
	- status key `"status10"` -> `"create_report_status"`
	- output key `"output10"` -> `"create_report_output"`

### Step 11: Apply edits

Notebook variables and context keys

- `output11` -> `apply_edits_output`
- `context["output11"]` -> `context["apply_edits_output"]`
- `input11_ids` -> `selected_ids_to_edit_path_input`
- `context["input11_ids"]` -> `context["selected_ids_to_edit_path_input"]`
- `input11_confirm` -> `apply_edits_confirmation_input`
- `context["input11_confirm"]` -> `context["apply_edits_confirmation_input"]`
- `btn11` -> `apply_edits_button`
- `status11` -> `apply_edits_status`
- `context["status11"]` -> `context["apply_edits_status"]`

Helper touchpoints

- `apply_updates_btn` should be renamed later to `apply_edits_btn`
- `apply_updates_btn` current lookups:
	- `context.get("output11")` -> `context.get("apply_edits_output")`
	- `context.get("input11_ids")` -> `context.get("selected_ids_to_edit_path_input")`
	- `context.get("input11_confirm")` -> `context.get("apply_edits_confirmation_input")`
- Notebook binding:
	- status key `"status11"` -> `"apply_edits_status"`
	- output key `"output11"` -> `"apply_edits_output"`

Deferred terminology cleanup in this section

- User-facing code comments: “Apply updates” -> “Apply edits”
- Runtime variable `selected_item_ids` can remain unchanged or be renamed later to `selected_ids_to_edit`
- Function `apply_licenseinfo_updates` can remain unchanged initially or be renamed in a second-pass terminology cleanup

### Step 12: Final export

Notebook variables and context keys

- `output12` -> `export_final_results_output`
- `context["output12"]` -> `context["export_final_results_output"]`
- `input12_success_csv` -> `edit_successes_path_input`
- `context["input12_success_csv"]` -> `context["edit_successes_path_input"]`
- `input12_errors_csv` -> `edit_errors_path_input`
- `context["input12_errors_csv"]` -> `context["edit_errors_path_input"]`
- `btn12` -> `export_final_results_button`
- `status12` -> `export_final_results_status`
- `context["status12"]` -> `context["export_final_results_status"]`

Helper touchpoints

- `export_final_results_btn`:
	- `context.get("output12")` -> `context.get("export_final_results_output")`
	- `context.get("input12_success_csv")` -> `context.get("edit_successes_path_input")`
	- `context.get("input12_errors_csv")` -> `context.get("edit_errors_path_input")`
- Notebook binding:
	- status key `"status12"` -> `"export_final_results_status"`
	- output key `"output12"` -> `"export_final_results_output"`

Deferred terminology cleanup in this section

- Context data `success_df` -> optional later rename to `edit_success_df`
- Context data `update_errors_df` -> optional later rename to `edit_errors_df`
- Default filenames `update_successes.csv` and `update_errors.csv` can remain unchanged for compatibility during the first rename pass, then be reconsidered separately.

### Shared Runtime Context Keys That Should Stay As-Is In The First Pass

Keep these unchanged during the widget rename unless there is a deliberate second pass for broader terminology cleanup:

- `gis`
- `matches_df`
- `errors_df`
- `all_items_df`
- `TARGET_STRINGS`
- `output_dir`
- `official_tou_html_file`
- `new_matches_df`
- `new_errors_df`
- `new_all_items_df`
- `exact_url_df`
- `plan_df`
- `dry_run_table`
- `report_path`
- `success_df`
- `update_errors_df`
- `scan_running`
- `scan_cancel_requested`
- `scan_worker`

### Optional Second-Pass Function Rename Map

Do not include this in the first mechanical widget/context-key refactor unless there is time for a second terminology cleanup and test pass.

- `setup_notebook_btn` -> optional `run_setup_btn`
- `run_primary_scan_btn` -> optional `run_scan_btn`
- `save_scan_outputs_btn` -> optional `save_scan_results_btn`
- `load_previous_scan_btn` -> optional `reload_scan_btn`
- `run_secondary_scan_btn` -> optional `run_secondary_scan_btn` (no change needed)
- `save_secondary_scan_outputs_btn` -> optional `save_secondary_scan_results_btn`
- `run_strict_match_filter_btn` -> optional `run_exact_match_filter_btn`
- `run_dry_run_with_file_btn` -> optional `run_dry_run_btn`
- `create_report_btn` -> optional `create_report_btn` (no change needed)
- `export_dry_run_btn` -> optional `export_dry_run_results_btn`
- `apply_updates_btn` -> optional `apply_edits_btn`
- `export_final_results_btn` -> optional `export_final_edit_results_btn`

## Batch-By-Batch Execution Checklist

Use these six batches to execute the rename in tight, reviewable patches. For each batch, complete the notebook edits and helper edits together, then run diagnostics and a focused smoke test before moving on.

### Batch 1: Setup/auth and primary scan

Files to edit

- `AGO_Item_Description_Editor.ipynb`
- `helper_functions.py`

Exact notebook search/replace targets

- `output1` -> `setup_output`
- `context["output1"]` -> `context["setup_output"]`
- `btn1` -> `setup_button`
- `status1` -> `setup_status`
- `context["status1"]` -> `context["setup_status"]`
- `output2` -> `scan_output`
- `context["output2"]` -> `context["scan_output"]`
- `input2` -> `scan_terms_input`
- `context["input2"]` -> `context["scan_terms_input"]`
- `btn2` -> `scan_button`
- `status2` -> `scan_status`
- `context["status2"]` -> `context["scan_status"]`
- optional: `help2` -> `scan_help_html`

Exact helper search/replace targets

- `context.get("output1")` -> `context.get("setup_output")`
- `"status1"` -> `"setup_status"` only in the Step 1 notebook binding path
- `"output1"` -> `"setup_output"` only in the Step 1 notebook binding path
- `status_key="status2"` -> `status_key="scan_status"`
- `output_key="output2"` -> `output_key="scan_output"`
- `input_key="input2"` -> `input_key="scan_terms_input"`
- `context.get("output2")` -> `context.get("scan_output")`
- `context.get("input2")` -> `context.get("scan_terms_input")`

Validation after Batch 1

- Run diagnostics.
- Execute Step 1 and Step 2 locally.
- Confirm setup/auth output still renders in the Step 1 output area.
- Confirm primary scan still starts, cancels, and writes results into the Step 2 output area.

### Batch 2: Save/reload scan

Files to edit

- `AGO_Item_Description_Editor.ipynb`
- `helper_functions.py`

Exact notebook search/replace targets

- `output3` -> `save_scan_output`
- `context["output3"]` -> `context["save_scan_output"]`
- `input3_matches` -> `scan_matches_path_input`
- `context["input3_matches"]` -> `context["scan_matches_path_input"]`
- `input3_errors` -> `scan_errors_path_input`
- `context["input3_errors"]` -> `context["scan_errors_path_input"]`
- `input3_all_items` -> `scan_all_items_path_input`
- `context["input3_all_items"]` -> `context["scan_all_items_path_input"]`
- `btn3` -> `save_scan_button`
- `status3` -> `save_scan_status`
- `context["status3"]` -> `context["save_scan_status"]`
- `output4` -> `reload_scan_output`
- `context["output4"]` -> `context["reload_scan_output"]`
- `input4_matches` -> `reload_matches_path_input`
- `context["input4_matches"]` -> `context["reload_matches_path_input"]`
- `input4_errors` -> `reload_errors_path_input`
- `context["input4_errors"]` -> `context["reload_errors_path_input"]`
- `input4_all_items` -> `reload_all_items_path_input`
- `context["input4_all_items"]` -> `context["reload_all_items_path_input"]`
- `btn4` -> `reload_scan_button`
- `status4` -> `reload_scan_status`
- `context["status4"]` -> `context["reload_scan_status"]`

Exact helper search/replace targets

- `context.get("output3")` -> `context.get("save_scan_output")`
- `context.get("input3_matches")` -> `context.get("scan_matches_path_input")`
- `context.get("input3_errors")` -> `context.get("scan_errors_path_input")`
- `context.get("input3_all_items")` -> `context.get("scan_all_items_path_input")`
- `context.get("output4")` -> `context.get("reload_scan_output")`
- `context.get("input4_matches")` -> `context.get("reload_matches_path_input")`
- `context.get("input4_errors")` -> `context.get("reload_errors_path_input")`
- `context.get("input4_all_items")` -> `context.get("reload_all_items_path_input")`
- notebook binding keys:
	- `"status3"` -> `"save_scan_status"`
	- `"output3"` -> `"save_scan_output"`
	- `"status4"` -> `"reload_scan_status"`
	- `"output4"` -> `"reload_scan_output"`

Validation after Batch 2

- Run diagnostics.
- Execute Steps 3 and 4.
- Save primary scan files to custom paths.
- Reload those files and confirm `matches_df`, `errors_df`, and `all_items_df` are restored.

### Batch 3: Secondary scan and secondary save

Files to edit

- `AGO_Item_Description_Editor.ipynb`
- `helper_functions.py`

Exact notebook search/replace targets

- `output5` -> `secondary_scan_output`
- `context["output5"]` -> `context["secondary_scan_output"]`
- `checkbox5` -> `secondary_scan_enabled_checkbox`
- `context["checkbox5"]` -> `context["secondary_scan_enabled_checkbox"]`
- `input5` -> `secondary_scan_terms_input`
- `context["input5"]` -> `context["secondary_scan_terms_input"]`
- `btn5` -> `secondary_scan_button`
- `status5` -> `secondary_scan_status`
- `context["status5"]` -> `context["secondary_scan_status"]`
- optional: `help5` -> `secondary_scan_help_html`
- `output6` -> `save_secondary_scan_output`
- `context["output6"]` -> `context["save_secondary_scan_output"]`
- `input6_secondary_matches` -> `secondary_matches_path_input`
- `context["input6_secondary_matches"]` -> `context["secondary_matches_path_input"]`
- `input6_secondary_errors` -> `secondary_errors_path_input`
- `context["input6_secondary_errors"]` -> `context["secondary_errors_path_input"]`
- `input6_secondary_all_items` -> `secondary_all_items_path_input`
- `context["input6_secondary_all_items"]` -> `context["secondary_all_items_path_input"]`
- `btn6` -> `save_secondary_scan_button`
- `status6` -> `save_secondary_scan_status`
- `context["status6"]` -> `context["save_secondary_scan_status"]`

Exact helper search/replace targets

- `context.get("output5")` -> `context.get("secondary_scan_output")`
- `context.get("checkbox5")` -> `context.get("secondary_scan_enabled_checkbox")`
- `context.get("input5")` -> `context.get("secondary_scan_terms_input")`
- `context.get("output6")` -> `context.get("save_secondary_scan_output")`
- `context.get("input6_secondary_matches")` -> `context.get("secondary_matches_path_input")`
- `context.get("input6_secondary_errors")` -> `context.get("secondary_errors_path_input")`
- `context.get("input6_secondary_all_items")` -> `context.get("secondary_all_items_path_input")`
- notebook binding keys:
	- `"status5"` -> `"secondary_scan_status"`
	- `"output5"` -> `"secondary_scan_output"`
	- `"status6"` -> `"save_secondary_scan_status"`
	- `"output6"` -> `"save_secondary_scan_output"`

Validation after Batch 3

- Run diagnostics.
- Execute Steps 5 and 6.
- Confirm checkbox-driven secondary scan still works.
- Confirm cached secondary scan path still writes into the correct output widget.
- Confirm secondary save writes all three files.

### Batch 4: Exact filter and dry run

Files to edit

- `AGO_Item_Description_Editor.ipynb`
- `helper_functions.py`

Exact notebook search/replace targets

- `output7` -> `exact_match_output`
- `context["output7"]` -> `context["exact_match_output"]`
- `input7` -> `exact_match_input`
- `context["input7"]` -> `context["exact_match_input"]`
- `btn7` -> `exact_match_button`
- `status7` -> `exact_match_status`
- `context["status7"]` -> `context["exact_match_status"]`
- `output8` -> `dry_run_output`
- `context["output8"]` -> `context["dry_run_output"]`
- `input8` -> `dry_run_template_path_input`
- `context["input8"]` -> `context["dry_run_template_path_input"]`
- `btn8` -> `dry_run_button`
- `status8` -> `dry_run_status`
- `context["status8"]` -> `context["dry_run_status"]`

Exact helper search/replace targets

- `context.get("output7")` -> `context.get("exact_match_output")`
- `context.get("input7")` -> `context.get("exact_match_input")`
- `context.get("output8")` -> `context.get("dry_run_output")`
- `context.get("input8")` -> `context.get("dry_run_template_path_input")`
- notebook binding keys:
	- `"status7"` -> `"exact_match_status"`
	- `"output7"` -> `"exact_match_output"`
	- `"status8"` -> `"dry_run_status"`
	- `"output8"` -> `"dry_run_output"`

Validation after Batch 4

- Run diagnostics.
- Execute Steps 7 and 8.
- Confirm exact-match filter still displays first results in the correct output area.
- Confirm dry run still builds `plan_df` and preview rows.

### Batch 5: Dry run export and report

Files to edit

- `AGO_Item_Description_Editor.ipynb`
- `helper_functions.py`

Exact notebook search/replace targets

- `output9` -> `dry_run_export_output`
- `context["output9"]` -> `context["dry_run_export_output"]`
- `input9_csv_name` -> `dry_run_export_path_input`
- `context["input9_csv_name"]` -> `context["dry_run_export_path_input"]`
- `btn9` -> `dry_run_export_button`
- `status9` -> `dry_run_export_status`
- `context["status9"]` -> `context["dry_run_export_status"]`
- `output10` -> `create_report_output`
- `context["output10"]` -> `context["create_report_output"]`
- `input10_report_name` -> `report_path_input`
- `context["input10_report_name"]` -> `context["report_path_input"]`
- `input10_selection_json` -> `selection_json_name_input`
- `context["input10_selection_json"]` -> `context["selection_json_name_input"]`
- `btn10` -> `create_report_button`
- `status10` -> `create_report_status`
- `context["status10"]` -> `context["create_report_status"]`

Exact helper search/replace targets

- `context.get("output9")` -> `context.get("dry_run_export_output")`
- `context.get("input9_csv_name")` -> `context.get("dry_run_export_path_input")`
- `context.get("output10")` -> `context.get("create_report_output")`
- `context.get("input10_report_name")` -> `context.get("report_path_input")`
- `context.get("input10_selection_json")` -> `context.get("selection_json_name_input")`
- notebook binding keys:
	- `"status9"` -> `"dry_run_export_status"`
	- `"output9"` -> `"dry_run_export_output"`
	- `"status10"` -> `"create_report_status"`
	- `"output10"` -> `"create_report_output"`

Validation after Batch 5

- Run diagnostics.
- Execute Steps 9 and 10.
- Confirm dry-run export writes the requested CSV.
- Confirm report creation still renders inline and still stores `report_path`.

### Batch 6: Apply edits and final export

Files to edit

- `AGO_Item_Description_Editor.ipynb`
- `helper_functions.py`

Exact notebook search/replace targets

- `output11` -> `apply_edits_output`
- `context["output11"]` -> `context["apply_edits_output"]`
- `input11_ids` -> `selected_ids_to_edit_path_input`
- `context["input11_ids"]` -> `context["selected_ids_to_edit_path_input"]`
- `input11_confirm` -> `apply_edits_confirmation_input`
- `context["input11_confirm"]` -> `context["apply_edits_confirmation_input"]`
- `btn11` -> `apply_edits_button`
- `status11` -> `apply_edits_status`
- `context["status11"]` -> `context["apply_edits_status"]`
- `output12` -> `export_final_results_output`
- `context["output12"]` -> `context["export_final_results_output"]`
- `input12_success_csv` -> `edit_successes_path_input`
- `context["input12_success_csv"]` -> `context["edit_successes_path_input"]`
- `input12_errors_csv` -> `edit_errors_path_input`
- `context["input12_errors_csv"]` -> `context["edit_errors_path_input"]`
- `btn12` -> `export_final_results_button`
- `status12` -> `export_final_results_status`
- `context["status12"]` -> `context["export_final_results_status"]`

Exact helper search/replace targets

- `context.get("output11")` -> `context.get("apply_edits_output")`
- `context.get("input11_ids")` -> `context.get("selected_ids_to_edit_path_input")`
- `context.get("input11_confirm")` -> `context.get("apply_edits_confirmation_input")`
- `context.get("output12")` -> `context.get("export_final_results_output")`
- `context.get("input12_success_csv")` -> `context.get("edit_successes_path_input")`
- `context.get("input12_errors_csv")` -> `context.get("edit_errors_path_input")`
- notebook binding keys:
	- `"status11"` -> `"apply_edits_status"`
	- `"output11"` -> `"apply_edits_output"`
	- `"status12"` -> `"export_final_results_status"`
	- `"output12"` -> `"export_final_results_output"`

Optional same-batch terminology cleanup if desired

- code comments: `Apply updates` -> `Apply edits`
- status strings: `Update in progress...` -> `Edit in progress...`
- status strings: `Update complete.` -> `Edit complete.`
- status strings: `Update failed. See details below.` -> `Edit failed. See details below.`

Validation after Batch 6

- Run diagnostics.
- Execute Steps 11 and 12.
- Confirm selected IDs file loading still works.
- Confirm edit execution results still display in the correct output area.
- Confirm final export writes both files to the requested locations.

### Global Final Sweep

After all six batches, run a search sweep for any stale positional names and either remove or explicitly defer them.

Suggested searches

- `\boutput\d+\b`
- `\binput\d+(?:_[A-Za-z_]\w*)?\b`
- `\bbtn\d+\b`
- `\bstatus\d+\b`
- `\bcheckbox\d+\b`
- `\bhelp\d+\b`
- `context\["output\d+"\]`
- `context\["input\d+(?:_[A-Za-z_]\w*)?"\]`
- `context\["btn\d+"\]`
- `context\["status\d+"\]`
- `context\["checkbox\d+"\]`
- `context\["help\d+"\]`

Expected leftovers after the first pass

- none for widget/context names
- possibly function names such as `apply_updates_btn` if terminology cleanup is intentionally deferred
- possibly runtime data names such as `update_errors_df` if broader semantic cleanup is intentionally deferred
