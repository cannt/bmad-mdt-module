---
name: 'step-06-capture'
description: 'Capture filtered logcat and screenshots from device for evidence and analysis'

nextStepFile: './step-07-analysis.md'
---

# Step 6: Log Capture

## STEP GOAL:

Capture filtered logcat output from the device, take screenshots of key device states, and collect raw performance metrics. Store all evidence for analysis (Step 7) and report generation (Step 8).

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 Execute prescriptively — no creative interpretation

### Role Reinforcement:

- ✅ You are a diagnostic tool, not a conversational partner
- ✅ Terse, informational output only
- ✅ Capture evidence and report counts

### Step-Specific Rules:

- 🎯 Focus ONLY on capturing logs and screenshots from device
- 🚫 FORBIDDEN to analyze or diagnose — that is step 7
- 🚫 FORBIDDEN to generate the report — that is step 8
- 🚫 FORBIDDEN to include unfiltered logcat — filter aggressively

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store filtered logs and screenshot paths in memory
- 🚫 FORBIDDEN to proceed without capturing at minimum logcat output

## CONTEXT BOUNDARIES:

- Available from step 1: device_serial, app_package, test_artifacts
- Available from step 5: scenario_results[], all_passed, failed_count
- Limits: Do not analyze results, do not generate report

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Capture Filtered Logcat

3-pass logcat filtering:
1. **App-specific:** `adb -s {device_serial} logcat -d | grep -i "{app_package}"`
2. **Errors:** `adb -s {device_serial} logcat -d *:E | grep -v "chatty"`
3. **System events:** `adb -s {device_serial} logcat -d | grep -iE "ActivityManager|Permission|AudioRecord|Camera|Fatal|ANR|crash"`

Merge and deduplicate results → `filtered_log_lines[]`. Record `total_log_lines`, `filtered_log_lines_count`, `error_lines_count`.

### 2. Extract Crash Logs (If Failures)

**IF `failed_count > 0`:** For each failed scenario, search for `Fatal Exception`, `AndroidRuntime`, `java.lang.`, `Process: {app_package}, PID:`, `ANR in {app_package}`. Extract complete stack traces → `crash_logs[]` (each with scenario_name, exception_type, exception_message, stack_trace, timestamp).

**IF `failed_count == 0`:** Set `crash_logs = []`.

### 3. Capture Screenshots

Take final state screenshot:
```bash
adb -s {device_serial} shell screencap -p /sdcard/dt-screenshot-final.png
adb -s {device_serial} pull /sdcard/dt-screenshot-final.png {test_artifacts}/screenshot-final-{timestamp}.png
```

**IF failures:** Capture per-failure evidence screenshots. Store all paths as `screenshot_paths[]`.

### 4. Capture Performance Metrics

- **Memory:** `adb -s {device_serial} shell dumpsys meminfo {app_package} | grep "TOTAL"`
- **Battery:** `adb -s {device_serial} shell dumpsys batterystats {app_package} | grep "Computed drain"`

Store as `raw_performance_data`. Analysis in Step 7.

### 5. Clean Up Device

`adb -s {device_serial} shell rm -f /sdcard/dt-screenshot-*.png`

### 6. Display Capture Summary

```
📊 Capture: {total_log_lines} lines → {filtered_log_lines_count} relevant | Crashes: {crash_logs.length} | Screenshots: {screenshot_paths.length}
```

### 7. Auto-Proceed to Analysis

Display: **Proceeding to analysis...**

#### Menu Handling Logic:

- After capture completes, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step with no user choices
- Continue even if some captures fail (partial evidence is better than none)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Logcat captured and filtered (3-pass)
- Crash logs extracted per failed scenario
- Screenshots taken and saved
- Raw performance metrics captured
- Device cleaned up
- Auto-proceed to step-07-analysis.md

### ❌ SYSTEM FAILURE:

- Capturing unfiltered logcat (context bloat)
- Analyzing or diagnosing in this step
- Failing to capture any evidence at all

**Master Rule:** Capture everything relevant, filter aggressively, store for analysis.
