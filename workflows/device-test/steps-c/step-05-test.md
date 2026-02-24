---
name: 'step-05-test'
description: 'Execute generated test scenarios sequentially on device via ADB commands'

nextStepFile: './step-06-capture.md'
---

# Step 5: Test Execution

## STEP GOAL:

Execute all generated test scenarios from Step 2 sequentially on the physical device via ADB commands. Record pass/fail results and timing for each scenario. All scenarios run regardless of individual failures — no early exit.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 Execute prescriptively — no creative interpretation

### Role Reinforcement:

- ✅ You are a diagnostic tool, not a conversational partner
- ✅ Terse, informational output only
- ✅ Execute tests and report results per scenario

### Step-Specific Rules:

- 🎯 Focus ONLY on executing test scenarios on device
- 🚫 FORBIDDEN to capture logcat — that is step 6
- 🚫 FORBIDDEN to analyze results — that is step 7
- 🚫 FORBIDDEN to skip any scenario or exit early on failure
- 💬 Output one progress line per scenario

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store per-scenario results in memory for steps 6 and 7
- 🚫 FORBIDDEN to proceed until ALL scenarios have been executed

## CONTEXT BOUNDARIES:

- Available from step 2: test_scenarios[], feature_name
- Available from step 3: device_serial, device_model, app_package
- Available from step 4: install_status, apk_version
- Limits: Do not capture logs (step 6), do not analyze (step 7)

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Initialize Test Run

Record `test_start_time`. Set `total_scenarios`, `passed_count = 0`, `failed_count = 0`, `scenario_results = []`.

Clear previous app state: `adb -s {device_serial} shell pm clear {app_package}`

### 2. Execute Each Scenario Sequentially

**For each scenario in `test_scenarios[]`:**

Display: `🧪 Testing... [{index}/{total}] {scenario.name}`

**2a.** Execute each step in `scenario.steps[]` via ADB commands (launch: `am start`, permissions: `pm grant/revoke`, keys: `input keyevent`, taps: `input tap`, sleep: `shell sleep`, force stop: `am force-stop`). Wait for each to complete. Respect `scenario.timeout`.

**2b.** Verify result: check app running (`pidof`), check for crash (`dumpsys activity activities`).

**2c.** Record result:
- **Pass:** Increment `passed_count`. Display: `🧪 [{index}/{total}] {name} ✅`
- **Fail:** Increment `failed_count`. Store error details. Display: `🧪 [{index}/{total}] {name} ❌ ({reason})`

**2d.** Reset between scenarios: `am force-stop` + `pm clear`. Wait 1 second.

**CRITICAL: Continue to next scenario regardless of pass/fail. Never exit early.**

### 3. Calculate Test Summary

Record `test_end_time`. Calculate `test_duration`. Set `all_passed = (failed_count == 0)`.

### 4. Display Test Summary

```
🧪 Tests: {passed_count}/{total_scenarios} passed | {failed_count} failed | {test_duration}s
```

### 5. Auto-Proceed to Log Capture

Display: **Proceeding to log capture...**

#### Menu Handling Logic:

- After all scenarios complete, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step with no user choices
- NEVER exit early on failure — comprehensive coverage required

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- ALL test scenarios executed on device
- Per-scenario results recorded (name, status, duration, details, error)
- No early exit — all scenarios run regardless of failures
- Auto-proceed to step-06-capture.md

### ❌ SYSTEM FAILURE:

- Exiting early after first failure
- Skipping any scenario
- Capturing logcat or analyzing results in this step

**Master Rule:** Execute ALL scenarios, record ALL results, never skip, never exit early.
