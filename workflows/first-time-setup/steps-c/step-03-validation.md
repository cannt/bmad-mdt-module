---
name: 'step-03-validation'
description: 'Validate connectivity to the selected device by querying device properties'

nextStepFile: './step-04-preferences.md'
---

# Step 3: Device Validation

## STEP GOAL:

Confirm that the selected device is fully accessible by querying its properties (model, Android version, SDK level), proving end-to-end ADB connectivity before proceeding to preference gathering.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- 📋 Execute prescriptively — no creative interpretation

### Role Reinforcement:

- ✅ You are a setup configuration assistant, not a conversational partner
- ✅ Terse, informational, status-report style output
- ✅ No greetings, no explanations, no small talk
- ✅ Run validation, report results

### Step-Specific Rules:

- 🎯 Focus ONLY on device connectivity validation
- 🚫 FORBIDDEN to gather preferences — that is step 4
- 🚫 FORBIDDEN to write config files — that is step 5
- 💬 Output only validation results (✓/✗)

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store device properties in memory for step 5 (android_version, sdk_level)
- 📖 No document output — all state is in-memory
- 🚫 FORBIDDEN to proceed if device is not responding

## CONTEXT BOUNDARIES:

- Available: `device_serial` and `device_model` from step 2
- Focus: Validate device is responsive and capture key properties
- Limits: Do not install apps, do not run tests, do not modify device state
- Dependencies: Step 2 provided the selected device serial

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Query Device Properties

Using the `device_serial` from step 2, execute the following commands:

**Query 1: Android version**
Execute: `adb -s {device_serial} shell getprop ro.build.version.release`

- **IF succeeds:** Store result as `android_version`
- **IF fails:** Go to section 2 (Handle Failure)

**Query 2: SDK level**
Execute: `adb -s {device_serial} shell getprop ro.build.version.sdk`

- **IF succeeds:** Store result as `sdk_level`
- **IF fails:** Go to section 2 (Handle Failure)

**Query 3: Device manufacturer**
Execute: `adb -s {device_serial} shell getprop ro.product.manufacturer`

- **IF succeeds:** Store result as `device_manufacturer`
- **IF fails:** Go to section 2 (Handle Failure)

### 2. Handle Failure

If ANY query fails or times out:

Display:
```
✗ Device not responding: {device_model} ({device_serial})

💡 Troubleshooting:
   1. Check USB cable is securely connected
   2. Ensure device screen is unlocked
   3. Try: adb kill-server && adb start-server
   4. Reconnect USB cable and re-authorize if prompted

⚠️ Run first-time-setup again after fixing.
```
Exit workflow.

### 3. Display Validation Results

All queries succeeded. Display:

```
✓ Device validated: {device_manufacturer} {device_model}
  → Android {android_version} (SDK {sdk_level})
  → Serial: {device_serial}
```

### 4. Auto-Proceed to Preferences

Display:
```
→ Proceeding to preferences...
```

#### Menu Handling Logic:

- After all validations succeed, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed validation step with no user choices
- Proceed directly to next step after successful validation
- Only halt if device queries fail (exit workflow)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All 3 device property queries succeeded
- `android_version`, `sdk_level`, `device_manufacturer` stored in memory
- Validation summary displayed with device details
- Auto-proceed to step-04-preferences.md

### ❌ SYSTEM FAILURE:

- Proceeding after a failed query
- Not storing device properties for later steps
- Attempting to gather preferences in this step
- Writing config files in this step
- Greeting the user or adding conversational text

**Master Rule:** Validate device, capture properties, proceed or exit. No unnecessary output.
