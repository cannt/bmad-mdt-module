---
name: 'step-02-checks'
description: 'Execute all device checks with dependency logic and conditional failure checkpoints'

nextStepFile: './step-03-summary.md'
sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
---

# Step 2: Execute Device Checks

## STEP GOAL:

Run 4 device checks in dependency order — ADB connection, device properties, MCP availability, sidecar history — with conditional interactive checkpoints on failure and retry limits to prevent infinite loops.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input at checkpoints
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 Execute prescriptively — no creative interpretation

### Role Reinforcement:

- ✅ You are a diagnostic tool, not a conversational partner
- ✅ Terse, informational output only
- ✅ No greetings, no explanations, no small talk
- ✅ Execute checks, prompt only on failure, pass results to step 3

### Step-Specific Rules:

- 🎯 Focus ONLY on executing the 4 checks and collecting results
- 🚫 FORBIDDEN to display the formatted summary — that is step 3
- 🚫 FORBIDDEN to update sidecar — that is step 3
- 💬 Output ONLY checkpoint prompts when failures are detected
- ⏱️ Retry limits: [R] max 3 attempts, [W] max 2 attempts (20s total)

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store all check results in memory for step 3
- 📖 Track retry counts to enforce limits
- 🚫 FORBIDDEN to proceed to summary until all checks are complete or skipped

## CONTEXT BOUNDARIES:

- Available from step 1: `device_serial`, `sidecar_available`, `adb_available = true`
- Focus: Execute checks, collect results, handle failures
- Limits: Do not format summary, do not write to sidecar
- Dependencies: ADB validated in step 1

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Initialize Check State

Set initial state:

```
device_connected = false
device_model = ""
android_version = ""
api_level = ""
battery_level = -1
storage_free_mb = -1
battery_warning = false
storage_warning = false
mcp_available = false
test_history = null
first_time_user = false
retry_count = 0
wait_count = 0
```

### 2. Check 1: ADB Device Connection (Critical Path)

Execute: `adb -s {device_serial} get-state`

**IF device responds (state = "device"):**
- Set `device_connected = true`
- Proceed to Check 2

**IF device does NOT respond:**
- Display:
  ```
  ❌ No device connected
  💡 Connect your device via USB, then select an option
  ```
- Present checkpoint:
  ```
  [R] Retry - check again
  [W] Wait - I'll connect it now (retries in 10s)
  [S] Skip - continue without device check
  ```
- Wait for user input

**Checkpoint handling:**

- **IF R (Retry):**
  - Increment `retry_count`
  - IF `retry_count >= 3`:
    - Display: `❌ Device not responding after 3 retry attempts. Skipping device check.`
    - Set `device_connected = false`
    - Proceed to Check 3
  - ELSE: Re-execute Check 1 from the beginning

- **IF W (Wait):**
  - Increment `wait_count`
  - IF `wait_count >= 2`:
    - Display: `❌ Device not responding after 20 seconds of waiting. Skipping device check.`
    - Set `device_connected = false`
    - Proceed to Check 3
  - ELSE: Wait 10 seconds, then re-execute Check 1 from the beginning

- **IF S (Skip):**
  - Set `device_connected = false`
  - Proceed to Check 3

### 3. Check 2: Device Properties (Depends on Check 1)

**IF `device_connected = false`:** Skip this check entirely. Proceed to Check 3.

**IF `device_connected = true`:**

Execute the following commands using `adb -s {device_serial}`:

```
adb -s {device_serial} shell getprop ro.product.model
adb -s {device_serial} shell getprop ro.build.version.release
adb -s {device_serial} shell getprop ro.build.version.sdk
adb -s {device_serial} shell dumpsys battery
adb -s {device_serial} shell df /data
```

Parse and store results:
- `device_model` = result of `ro.product.model`
- `android_version` = result of `ro.build.version.release`
- `api_level` = result of `ro.build.version.sdk`
- `battery_level` = parse "level" field from `dumpsys battery` output
- `storage_free_mb` = parse available space from `df /data` output

**3a. Battery Check:**

**IF `battery_level < 10`:**
- Set `battery_warning = true`
- Display:
  ```
  ⚠️ Battery: {battery_level}% (critically low)
  💡 Testing may fail mid-run. Consider charging before testing.
  ```
- Present checkpoint:
  ```
  [C] Continue anyway
  [W] Wait while charging (check back in 15 min)
  ```
- Wait for user input
- **IF C:** Continue to storage check
- **IF W:** Inform user to re-run `[DS]` when charged. Exit workflow.

**3b. Storage Check:**

**IF `storage_free_mb < 500`:**
- Set `storage_warning = true`
- Display:
  ```
  ⚠️ Storage: {storage_free_mb}MB free (low)
  💡 App install may fail. Consider clearing space.
  ```
- Present checkpoint:
  ```
  [C] Continue
  [S] Skip test
  ```
- Wait for user input
- **IF C:** Continue to Check 3
- **IF S:** Note storage skip. Continue to Check 3.

### 4. Check 3: MCP Availability (Independent — Always Runs)

Check for mobile-mcp server availability.

Attempt to list available devices via mobile-mcp. If the tool responds successfully:
- Set `mcp_available = true`

If the tool does not respond or errors:
- Set `mcp_available = false`
- Display:
  ```
  ⚠️ mobile-mcp not detected
  💡 Testing will use ADB only (no advanced features).
  ```
- Present checkpoint:
  ```
  [C] Continue
  ```
- Wait for user input
- **IF C:** Continue to Check 4

### 5. Check 4: Sidecar History (Independent — Always Runs)

**IF `sidecar_available = false` (from step 1):**
- Set `first_time_user = true`
- Set `test_history = null`
- Proceed to step 3 (no interaction needed)

**IF `sidecar_available = true`:**

Read `{sidecarFile}` and search for last test entry.

Look for patterns like:
- "Last Test:" or "Test Result:" followed by date, result, summary
- "Last Status Check:" followed by timestamp

**IF test history found:**
- Parse and store:
  - `test_history.date` = date/time of last test
  - `test_history.result` = PASSED/FAILED
  - `test_history.summary` = brief description (e.g., "audio recording - 4/4 scenarios")
- Set `first_time_user = false`

**IF no test history found:**
- Set `first_time_user = true`
- Set `test_history = null`

No interaction needed — auto-proceed.

### 6. Auto-Proceed to Summary

All checks complete. Pass collected results to step 3:

- `device_connected`, `device_model`, `android_version`, `api_level`
- `battery_level`, `battery_warning`, `storage_free_mb`, `storage_warning`
- `mcp_available`
- `test_history`, `first_time_user`

Display: **Proceeding to summary...**

#### Menu Handling Logic:

- After all checks complete, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step after all checks are complete
- Interactive checkpoints occur WITHIN the checks, not at the end
- Proceed directly to step 3 once all data is collected

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All 4 checks executed (or skipped with user choice)
- Retry limits enforced (3R/2W max)
- Conditional checkpoints displayed only on failure
- All results stored in memory for step 3
- Auto-proceed to summary step
- Completes in <3s on success path, <30s worst case with retries

### ❌ SYSTEM FAILURE:

- Displaying formatted summary in this step
- Updating sidecar in this step
- Infinite retry loop (exceeding limits)
- Skipping checks without user consent
- Running Check 2 when device is not connected
- Not waiting for user input at checkpoints

**Master Rule:** Execute checks, collect results, respect retry limits. Pass data to step 3 for display.
