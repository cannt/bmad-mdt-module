---
name: 'step-07-analysis'
description: 'Analyze test results - pattern match failures against sidecar, measure metrics, generate recommendations'

nextStepFile: './step-08-report.md'
sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
fallbackDiagnosis: '../data/fallback-diagnosis.md'
metricsBaselines: '../data/metrics-baselines.md'
---

# Step 7: Analysis

## STEP GOAL:

Analyze test results using prescribed diagnostic methods: pattern match failed scenarios against the Validator's sidecar failure signatures, compare performance metrics against baselines, and generate actionable recommendations.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 Execute prescriptively — no creative interpretation

### Role Reinforcement:

- ✅ You are a diagnostic tool, not a conversational partner
- ✅ Terse, informational output only
- ✅ No greetings, no explanations, no small talk
- ✅ Diagnose using prescribed methods, report findings

### Step-Specific Rules:

- 🎯 Focus ONLY on analysis of collected evidence
- 🚫 FORBIDDEN to generate the report document — that is step 8
- 🚫 FORBIDDEN to write files — that is step 8
- 🚫 FORBIDDEN to improvise diagnoses — use prescribed pattern matching only
- 💬 Output the analysis summary line

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store analysis results in memory for step 8
- 📖 No document output — all state is in-memory
- 🚫 FORBIDDEN to proceed without completing analysis for all scenarios

## CONTEXT BOUNDARIES:

- Available from step 2: test_scenarios[], feature_name, detected_patterns[]
- Available from step 5: scenario_results[], all_passed, passed_count, failed_count, test_duration
- Available from step 6: filtered_log_lines[], crash_logs[], screenshot_paths[], raw_performance_data
- Available from step 1: sidecar_available
- Focus: Evidence analysis and diagnosis
- Limits: Do not write files, do not generate report document

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Analyze Failed Scenarios (If Any)

**IF `failed_count == 0`:** Skip to section 2 (metrics analysis).

**IF `failed_count > 0`:** For each failed scenario in `scenario_results[]`:

**1a. Extract Failure Signature**

From the scenario's crash log (in `crash_logs[]`), extract:
- `exception_type`, `exception_message`, `failing_component` (class/method from top of stack trace)
- `failure_signature` — composite key: `{exception_type}:{keyword from message}`

**1b. Pattern Match Against Sidecar**

**IF `sidecar_available = true`:**
- Read `{sidecarFile}` and search for matching `failure_signature`
- Match methods (priority order): 1) Exact match (type + message substring), 2) Type match alone, 3) Component match, 4) Keyword match
- **IF match found:** Extract `root_cause`, `fix_suggestion`, `fix_confidence`, `reference_url`. Set `diagnosis_source = "sidecar_pattern"`

**IF no match found OR `sidecar_available = false`:** Fall through to 1c.

**1c. Fallback Diagnosis (No Sidecar Match)**

Load `{fallbackDiagnosis}` and apply the exception category mapping table. Extract relevant log context (3 lines before/after crash, permission denials, resource warnings).

**1d. Store Failure Diagnosis**

For each failed scenario, store in `failure_diagnoses[]`: scenario_name, exception_type, exception_message, root_cause, fix_suggestion, fix_confidence, reference_url, diagnosis_source, relevant_log_lines[].

### 2. Analyze Performance Metrics

Parse `raw_performance_data` from step 6.

**2a. Memory & Battery**

- Extract total PSS from dumpsys meminfo → `memory_usage_mb`. Flag if > 150MB.
- Extract computed drain from batterystats → `battery_drain_percent`. Flag if > 2%.

**2b. Feature-Specific Metrics**

Load `{metricsBaselines}` for the pattern-to-metric mapping table. Based on `detected_patterns[]` from step 2, search `filtered_log_lines[]` for metric-specific log patterns and extract values.

**2c. Compare Against Baselines**

**IF `sidecar_available = true`:** Compare against sidecar baselines. Flag metrics exceeding baseline by >20% as regressions.
**IF `sidecar_available = false`:** Use defaults from `{metricsBaselines}`. Flag as "no historical baseline."

**2d. Store Metrics Analysis**

Store as `metrics_analysis`: memory_usage_mb, battery_drain_percent, feature_metrics[] (each with name, value, unit, baseline, status), metrics_summary (all_within_baseline | regressions_detected | no_baseline).

### 3. Generate Recommendations

**IF `all_passed = true` AND `metrics_summary = "all_within_baseline"`:**
- `recommendations = "✅ All tests passed. Performance within baselines. Ready to commit."`, `recommendation_type = "ship"`

**IF `all_passed = true` AND `metrics_summary = "regressions_detected"`:**
- `recommendations = "⚠️ All passed but regressions detected: {list}. Investigate before commit."`, `recommendation_type = "warning"`

**IF `failed_count > 0`:** For each failure, generate: `❌ FAILED: {name} | Problem: {root_cause} | Fix: {fix_suggestion} ({fix_confidence})`. Set `recommendation_type = "fix_required"`.

Store `recommendations` and `recommendation_type` in memory.

### 4. Display Analysis Summary

**IF all passed:**
```
🔍 Analysis: All passed | Memory: {memory_usage_mb}MB | Metrics: ✅ within baselines
```

**IF failures detected:**
```
🔍 Analysis: {failed_count} failures diagnosed | {sidecar_match_count} from sidecar | Fixes suggested
```

### 5. Auto-Proceed to Report Generation

Display: **Proceeding to report generation...**

#### Menu Handling Logic:

- After analysis completes, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step with no user choices
- Proceed directly to next step after analysis is complete
- Always proceed — even if analysis is partial (some value is better than none)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All failed scenarios diagnosed with root cause and fix suggestion
- Sidecar pattern matching attempted for every failure (if sidecar available)
- Fallback diagnosis provided when no sidecar match found
- Performance metrics extracted and compared against baselines
- Recommendations generated based on analysis results
- All analysis stored in memory for step 8
- Auto-proceed to step-08-report.md

### ❌ SYSTEM FAILURE:

- Improvising diagnoses instead of using prescribed pattern matching
- Skipping sidecar lookup when sidecar is available
- Writing files or generating report document in this step
- Verbose output or conversational text

**Master Rule:** Diagnose every failure, measure every metric, suggest every fix. Prescribed methods only.
