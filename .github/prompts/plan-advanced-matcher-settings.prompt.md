# Plan: Advanced Matcher Settings Design (Matcher Lab)

## Goal

Design and validate an advanced matcher configuration system that keeps candidate discovery separate from structural replacement matching, while allowing safe, testable customization.

## Core Principles

1. Candidate search terms are for discovery only.
2. Structural matcher settings are for replacement eligibility only.
3. Safe defaults must always exist and be selectable.
4. Advanced settings should be explicit, reviewable, and testable.

## Proposed Matcher Configuration Model

### Candidate Discovery Inputs

1. Candidate terms list (string/URL snippets).
2. Optional candidate match cap.
3. Optional exclusion list of previously matched it3. Optional exclusion list of previously matched it3. Optional exclusion list of previously matched it3. Optional exclusion list of previously matched it3. Optional exclusion list of previously matched it3. Optional exclusion list of prss mode with bounded distances per segment.
6. Optional cleanup rules applied after replacement.

## Profile Types

1. `safe_default_esri` (mirrors current production-safe behavior).
2. `strict_esri` (tighter distances and required links).
3. `custom_profile` (operator-defined anchors and bounds, with validation warnings).

## Validation Requirements

1. Unit-style tests for matcher profile compilation and execution.
2. Fixture set with known good/bad HTML blocks.
3. False-positive and false-negative tracking per profile.
4. Replacement diff previews for representative items.

## Prototype Steps

1. Extract matcher compilation into standalone helpers.
2. Implement profile schema and validator.
3. Run profile tests against curated fixtures.
4. Add dry-run-style preview output for profile comparison.
5. Document promotion criteria before any operational adoption.

## Promotion Criteria Back To Operational Repo

1. Demonstrated parity or better on baseline fixtures.
2. No regression in safety controls.
3. Clear operator-facing explanation of settings.
4. Validation and rollback expectations documented.
