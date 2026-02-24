---
name: 'step-03-device'
description: 'Verify device connection and readiness by delegating to device-status workflow'

nextStepFile: './step-04-build.md'
deviceStatusWorkflow: '{project-root}/src/modules/mdt/workflows/device-status/workflow.md'
---

# Step 3: Device Check

## STEP GOAL:

Verify that the target Android device is connected, responsive, and ready for testing by delegating to the device-status workflow. Capture device properties for the test report.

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
- ✅ Execute checks and report results

### Step-Specific Rules:

- 🎯 Focus ONLY on device connectivity and readiness verification
- 🚫 FORBIDDEN to build or install anything — that is step 4
- 🚫 FORBIDDEN to execute tests — that is step 5
- 🚫 FORBIDDEN to duplicate device-status logic — delegate to it
- 💬 Output only the device summary line after verification

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store device properties in memory for subsequent steps and report
- 📖 No document output — all state is in-memory
- 🚫 FORBIDDEN to proceed if device is not ready

## CONTEXT BOUNDARIES:

- Available from step 1: device_serial, adb_available
- Available from step 2: test_scenarios[], feature_name
- Focus: Device connectivity and readiness verification
- Limits: Do not build, do not install, do not test
- Dependencies: ADB validated in step 1

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Invoke Device-Status Workflow

Delegate device verification to the device-status workflow:

- Load and execute `{deviceStatusWorkflow}`
- The device-status workflow will:
  - Verify ADB connection to `device_serial`
  - Check device responsiveness
  - Handle connection prompts if device is not found
  - Report device properties

**Wait for device-status to complete before continuing.**

### 2. Capture Device Properties

After device-status completes successfully, capture and store:

- `device_model` — device model name (e.g., "Pixel 8a")
- `device_serial` — ADB serial (from config)
- `android_version` — Android OS version (e.g., "14")
- `api_level` — Android API level (e.g., "34")
- `device_battery` — battery percentage
- `device_storage` — available storage in GB

These values are used in step 8 for the Test Environment section of the report.

### 3. Verify Device Readiness for Testing

Confirm the device is ready for the test cycle:

- Battery above 15% (warn below 25%)
- Sufficient storage for APK install (warn below 500MB)
- Screen is on and unlocked (or can be unlocked)

**IF device is ready:**
- Set `device_ready = true`

**IF device has warnings (low battery/storage):**
- Display warning but continue:
  ```
  ⚠️ Device warning: Battery at {battery}% (recommend >25%)
  ```

**IF device is not usable (dead battery, no storage):**
- Display error and exit:
  ```
  ❌ Device not ready: {reason}
  💡 {suggestion}
  Workflow cannot continue.
  ```

### 4. Display Device Summary

Display a single-line summary:

```
📱 Device: {device_model} | Android {android_version} (API {api_level}) | Battery: {battery}% | Ready ✅
```

### 5. Auto-Proceed to Build & Install

Display: **Proceeding to build & install...**

#### Menu Handling Logic:

- After device verification succeeds, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step with no user choices
- Proceed directly to next step after device verification
- Only halt if device is not usable (exit workflow)
- Device-status workflow may present its own prompts for connection issues — those are handled within device-status, not here

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Device-status workflow invoked and completed
- Device properties captured (model, serial, Android version, API level, battery, storage)
- Device readiness verified (battery, storage, screen state)
- Properties stored in memory for report generation
- Single-line device summary displayed
- Auto-proceed to step-04-build.md

### ❌ SYSTEM FAILURE:

- Duplicating device-status logic instead of delegating
- Proceeding without verifying device is ready
- Building or installing in this step
- Executing tests in this step
- Verbose output or conversational text

**Master Rule:** Delegate to device-status, capture properties, verify readiness. No duplication.
