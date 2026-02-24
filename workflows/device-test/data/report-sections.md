# Report Section Population Guide

Instructions for populating each section of the test report template.

## Section 1: Test Environment

Fill the environment table with device and build info:
- Device: `{device_model}` (`{device_serial}`)
- Android: `{android_version}` (API `{api_level}`)
- APK: `{apk_version}` (built `{build_timestamp}`)
- Test Date: current date and time
- Feature: `{feature_name}`

## Section 2: Test Summary

Fill the summary table:
- Total Scenarios: `{total_scenarios}`
- Passed: `{passed_count}` with checkmark
- Failed: `{failed_count}` with cross
- Duration: `{test_duration}`s

## Section 3: Test Scenarios

For each scenario in `scenario_results[]`:

**IF passed:**
```markdown
### [pass] {scenario.name}
- **Status:** PASS
- **Duration:** {scenario.duration}s
- **Details:** {scenario.details}
```

**IF failed:**
```markdown
### [fail] {scenario.name}
- **Status:** FAIL
- **Duration:** {scenario.duration}s
- **Details:** {scenario.details}
- **Error:** {scenario.error}
- **Root Cause:** {diagnosis.root_cause}
- **Recommended Fix:** {diagnosis.fix_suggestion}
- **Confidence:** {diagnosis.fix_confidence}
- **Reference:** {diagnosis.reference_url}
```

## Section 4: Performance Metrics

From `metrics_analysis`, create a table:

| Metric | Value | Baseline | Status |
|--------|-------|----------|--------|

For each metric in `feature_metrics[]`:
- Include value, unit, baseline range, and status (within baseline / regression / no baseline)
- Add memory usage and battery drain rows

## Section 5: Evidence

Screenshots:
- For each path in `screenshot_paths[]`, include as markdown image

Logcat excerpt:
- Include `filtered_log_lines[]` (relevant lines only)
- For failed scenarios, include crash stack traces from `crash_logs[]`

## Section 6: Recommendations

Insert `recommendations` from step 7 analysis:
- Ship confidence / actionable fixes / improvement suggestions
- Include fix code examples for failed scenarios
