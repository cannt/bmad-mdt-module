---
name: 'step-01-capture'
description: 'Validate prerequisites and capture fresh logcat output filtered to app process'

nextStepFile: './step-02-analyze.md'
configFile: '{project-root}/_bmad/modules/mdt/config.yaml'
---

# Step 1: Logcat Capture

## STEP GOAL:

Validate that all prerequisites are met (MDT config exists, ADB available, device connected) and capture fresh logcat output filtered to the app's process.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- ⚙️ TOOL/SUBPROCESS FALLBACK: If any instruction references a tool you do not have access to, you MUST still achieve the outcome in your main context thread

### Role Reinforcement:

- ✅ You are a silent debugging utility - no conversation, no facilitation
- ✅ Execute exact commands as specified
- ✅ Report errors with exact messages as specified
- ✅ No AI interpretation or creative adaptation

### Step-Specific Rules:

- 🎯 Focus ONLY on prerequisite validation and logcat capture
- 🚫 FORBIDDEN to analyze log content - that is step 2
- 🚫 FORBIDDEN to generate any report content - that is step 3
- ⛔ EXIT IMMEDIATELY on any prerequisite failure with the exact error message specified

## EXECUTION PROTOCOLS:

- 🎯 Follow MANDATORY SEQUENCE exactly - validate before capture
- 💾 Store raw logcat output in memory for step 2
- 📖 Track start time for analysis duration calculation
- 🚫 Do NOT proceed past a failed prerequisite check

## CONTEXT BOUNDARIES:

- Variables `device_serial` and `app_package` are resolved from {configFile} during workflow initialization
- This is the first step - no prior context exists
- Raw logcat output stays in memory (not written to file)
- Step 2 will consume the raw logcat output

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Record Start Time

Record the current timestamp. This will be used to calculate total analysis duration in step 3.

### 2. Validate MDT Config Exists

Check that {configFile} exists and contains `device_serial` and `app_package`.

**If config file does not exist:**
```
❌ MDT not configured. Run first-time-setup first.
   Expected config at: _bmad/modules/mdt/config.yaml
```
**EXIT WORKFLOW.**

**If config is missing required fields:**
```
❌ MDT config incomplete. Missing: [device_serial|app_package]
   Re-run first-time-setup to configure device and app package.
```
**EXIT WORKFLOW.**

### 3. Validate ADB Available

Run: `which adb`

**If ADB not found:**
```
❌ ADB not found on PATH.
   Install Android SDK Platform Tools and ensure 'adb' is accessible.
   See: https://developer.android.com/tools/releases/platform-tools
```
**EXIT WORKFLOW.**

### 4. Validate Device Connected

Run: `adb -s {device_serial} get-state`

**If device not found or unauthorized:**
```
❌ Device not found or unauthorized.
   Device serial: {device_serial}

   Troubleshooting:
   1. Check USB connection
   2. Accept USB debugging prompt on device
   3. Run 'adb devices' to verify device status
```
**EXIT WORKFLOW.**

### 5. Capture Logcat

Run: `adb -s {device_serial} logcat -d --pid=$(adb -s {device_serial} shell pidof -s {app_package}) 2>&1 | tail -500`

Store the captured output in memory as `raw_logcat`.

Record the number of lines captured as `line_count`.

**If the pidof command returns empty** (app not running):
- Set `raw_logcat` to empty string
- Set `line_count` to 0
- Continue to step 2 (report will note "No logs captured")

### 6. Capture Device Info

Run: `adb -s {device_serial} shell getprop ro.product.model` → store as `device_model`
Run: `adb -s {device_serial} shell getprop ro.build.version.release` → store as `android_version`
Run: `adb -s {device_serial} shell getprop ro.build.version.sdk` → store as `sdk_version`

### 7. Auto-Proceed to Pattern Analysis

Display:
```
✓ Logcat captured: {line_count} lines from {app_package} on {device_model}
  Proceeding to pattern analysis...
```

Load, read entire file, then execute {nextStepFile}.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All 4 prerequisites validated (config, ADB, device, app)
- Logcat captured and stored in memory
- Device info captured (model, Android version, SDK)
- Line count recorded
- Start time recorded
- Auto-proceeded to step 2

### ❌ SYSTEM FAILURE:

- Proceeding past a failed prerequisite without exiting
- Analyzing or interpreting log content (that is step 2)
- Writing any files (capture stays in memory)
- Displaying error messages different from those specified
- Skipping device info capture

**Master Rule:** Validate everything before capturing. Exit immediately on prerequisite failure with exact error messages. Never analyze logs in this step.
