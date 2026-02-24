---
name: 'step-08-report'
description: 'Generate structured test report, append to story file, update sidecar tracking, display summary'

reportTemplate: '../templates/test-report.template.md'
reportSections: '../data/report-sections.md'
retestStepFile: './step-04-build.md'
sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
---

# Step 8: Report & Documentation

## STEP GOAL:

Generate the structured markdown test report using the template, append results to the story file (if BMM integration enabled), write lightweight tracking to the Validator's sidecar, display the final summary, and offer fix-and-retest if failures were detected. This is the final step.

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
- ✅ Generate report, document results, offer retest path if needed

### Step-Specific Rules:

- 🎯 Focus on report generation, story update, sidecar tracking, and final summary
- 🚫 FORBIDDEN to re-run tests or re-analyze — use data already in memory
- 🚫 FORBIDDEN to modify test results — report exactly what happened
- 💬 Display the complete final summary (this is the one step with detailed output)

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Write report file, update story file, update sidecar
- 📖 This is the ONLY step that writes persistent output files
- 🚫 FORBIDDEN to skip any of the 6 report sections

## CONTEXT BOUNDARIES:

- Available from all previous steps: config, device properties, test scenarios, results, logs, screenshots, analysis, recommendations
- Focus: Assembling all collected data into final deliverables
- Limits: Do not re-test, do not re-analyze

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Generate Test Report

Load `{reportTemplate}` and `{reportSections}` for population instructions. Fill all 6 sections with data collected in steps 2-7. Every section is required — do not skip any.

### 2. Write Report File

Write the populated report to `{test_artifacts}/device-test-report-{timestamp}.md`. Confirm file was written successfully.

### 3. Append Results to Story File (If BMM Integration Enabled)

**IF `enable_bmm_integration = true` AND `story_available = true`:**

Append condensed results to `story_path`:

```markdown

---

## Device Test Results ({date})

**Environment:** {device_model} | Android {android_version} | APK {apk_version}
**Result:** {passed_count}/{total_scenarios} passed | {test_duration}s
**Status:** {all_passed ? "✅ HARDWARE VERIFIED" : "❌ FAILURES DETECTED"}

{IF failures: one-line summary per failure with fix suggestion}

Full report: {report_file_path}
```

**IF `enable_bmm_integration = false` OR `story_available = false`:** Skip story append.

### 4. Update Sidecar Tracking

**IF `sidecar_available = true`:**

Read `{sidecarFile}` and update lightweight tracking data:
- `Last Test: {current_date_time}`
- `Total Tests: {previous_count + 1}`
- `Last Test Status: {all_passed ? "PASSED" : "FAILED"} ({passed_count}/{total_scenarios})`
- `Last Test Feature: {feature_name}`

**Do NOT write** new patterns, failure signatures, or baselines (Validator's responsibility).

**IF `sidecar_available = false`:** Skip sidecar update.

### 5. Display Final Summary

**IF all tests passed:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ DEVICE TEST COMPLETE — ALL PASSED

📱 {device_model} | Android {android_version}
🧪 {passed_count}/{total_scenarios} scenarios passed
⏱️  {test_duration}s total
📝 Report: {report_file_path}
{IF story_appended: "📎 Results appended to story file"}

Ready to commit with confidence.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**IF failures detected:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ DEVICE TEST COMPLETE — {failed_count} FAILURE(S)

📱 {device_model} | Android {android_version}
🧪 {passed_count}/{total_scenarios} passed | {failed_count} failed
⏱️  {test_duration}s total
📝 Report: {report_file_path}

{For each failure:}
  ❌ {scenario_name}: {root_cause_one_line}
     Fix: {fix_suggestion_one_line} ({fix_confidence})

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 6. Conditional Retest Checkpoint

**IF `all_passed = true`:** Clean exit — **Device test complete.**

**IF `failed_count > 0`:**

Display: **Fix-and-retest?** [Y] Rerun device-test | [N] Exit

#### Menu Handling Logic:

- IF Y: Display "Looping back to Build & Install...", then load, read entire file, then execute {retestStepFile}
- IF N: Display "Device test complete.", exit workflow
- IF Any other: help user, then redisplay: **Fix-and-retest?** [Y] Rerun device-test | [N] Exit

#### EXECUTION RULES:

- ONLY present retest option if failures were detected
- IF all passed, exit cleanly without prompting
- ALWAYS halt and wait for user input when retest option is presented

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Test report generated with all 6 required sections
- Report file written to test_artifacts directory
- Story file updated (if BMM enabled), sidecar tracking updated (if available)
- Final summary displayed, retest offered for failures (or clean exit for passes)

### ❌ SYSTEM FAILURE:

- Missing any of the 6 report sections
- Modifying or re-interpreting test results
- Writing knowledge data to sidecar (Validator's job)
- Not offering retest when failures exist, or offering when all passed

**Master Rule:** Assemble evidence into professional deliverables, document everywhere required, offer path forward.
