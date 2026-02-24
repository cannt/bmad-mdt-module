---
name: 'step-04-preferences'
description: 'Auto-detect app package and gather user preferences for test mode and BMM integration'

nextStepFile: './step-05-finalize.md'
---

# Step 4: Preferences

## STEP GOAL:

Auto-detect the Android application package name from project files, then gather user preferences for test mode and BMM integration — all with sensible defaults so users can accept by pressing Enter.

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
- ✅ Detect values, prompt when needed, report results

### Step-Specific Rules:

- 🎯 Focus ONLY on app package detection and preference gathering
- 🚫 FORBIDDEN to write config files — that is step 5
- 🚫 FORBIDDEN to run device tests — that is step 5
- 💬 Prompts are simple with defaults in brackets — not conversations

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store all values in memory: app_package, test_mode, enable_bmm_integration
- 📖 No document output — all state is in-memory
- 🚫 This step ALWAYS succeeds — it gathers input, never fails

## CONTEXT BOUNDARIES:

- Available: device_serial, device_model, android_version, sdk_level, device_manufacturer from steps 2-3
- Focus: App package detection and user preferences
- Limits: Do not write files, do not test device, do not validate preferences
- Dependencies: Steps 2-3 provided device info

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Detect App Package

Attempt to auto-detect the application package name using a cascade:

**Attempt 1: Parse build.gradle**
Read `app/build.gradle` OR `app/build.gradle.kts` in project root.
Search for `applicationId` value. Common patterns:
- `applicationId "com.example.app"` (Groovy)
- `applicationId = "com.example.app"` (Kotlin DSL)

- **IF found:** Store as `app_package`, go to section 1a (Confirm Detection)
- **IF NOT found:** Try Attempt 2

**Attempt 2: Parse AndroidManifest.xml**
Read `app/src/main/AndroidManifest.xml`.
Search for `package` attribute in the root `<manifest>` tag:
- `<manifest package="com.example.app"`

- **IF found:** Store as `app_package`, go to section 1a (Confirm Detection)
- **IF NOT found:** Go to section 1b (Manual Entry)

#### 1a. Confirm Detection

Display:
```
✓ App package detected: {app_package}
```

Proceed to section 2.

#### 1b. Manual Entry

Display:
```
→ Could not auto-detect app package

? Enter application package name (e.g., com.mango.catalantranslator):
```

Wait for user input. Store the entered value as `app_package`.

Display:
```
✓ App package set: {app_package}
```

Proceed to section 2.

### 2. Prompt: Test Mode

Display:
```
? Test mode - how should device tests run?
    auto   = Run tests automatically, report results (Recommended)
    manual = Pause before each test action for manual verification
    skip   = Skip device tests in workflows (not recommended)

  Test mode [auto]/manual/skip:
```

Wait for user input.

- **IF empty (Enter):** Set `test_mode = "auto"`
- **IF "auto":** Set `test_mode = "auto"`
- **IF "manual":** Set `test_mode = "manual"`
- **IF "skip":** Set `test_mode = "skip"`
- **IF any other value:**
  ```
  ✗ Invalid option. Enter: auto, manual, or skip
  ```
  Redisplay the prompt.

Display:
```
✓ Test mode: {test_mode}
```

### 3. Prompt: BMM Integration

Display:
```
? Enable BMM integration?
    yes = Link MDT test results to sprint stories and code reviews
    no  = Run MDT standalone without BMM workflow integration

  Enable BMM integration [yes]/no:
```

Wait for user input.

- **IF empty (Enter):** Set `enable_bmm_integration = true`
- **IF "yes" or "y":** Set `enable_bmm_integration = true`
- **IF "no" or "n":** Set `enable_bmm_integration = false`
- **IF any other value:**
  ```
  ✗ Invalid option. Enter: yes or no
  ```
  Redisplay the prompt.

Display:
```
✓ BMM integration: {enabled/disabled}
```

### 4. Display Preferences Summary

Display:
```
─────────────────────────────
→ Configuration ready:
  App package:      {app_package}
  Test mode:        {test_mode}
  BMM integration:  {enabled/disabled}
→ Proceeding to final validation...
─────────────────────────────
```

### 5. Auto-Proceed to Final Validation

#### Menu Handling Logic:

- After all preferences gathered, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This step always succeeds (all inputs have defaults or manual entry)
- Proceed directly to next step after preferences are gathered
- No exit conditions in this step

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- App package detected from build.gradle or AndroidManifest, OR entered manually
- Test mode gathered with valid value (auto/manual/skip)
- BMM integration gathered with valid value (true/false)
- All values stored in memory for step 5
- Preferences summary displayed
- Auto-proceed to step-05-finalize.md

### ❌ SYSTEM FAILURE:

- Writing config files in this step
- Running device tests in this step
- Not attempting auto-detection before manual entry
- Accepting invalid test_mode or BMM values
- Not displaying preferences summary before proceeding
- Greeting the user or adding conversational text

**Master Rule:** Detect, prompt, confirm, proceed. No unnecessary output.
