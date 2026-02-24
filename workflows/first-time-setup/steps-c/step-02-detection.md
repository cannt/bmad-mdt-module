---
name: 'step-02-detection'
description: 'Detect connected Android devices via ADB and select target device'

nextStepFile: './step-03-validation.md'
---

# Step 2: Device Detection

## STEP GOAL:

Detect all connected Android devices via `adb devices`, handle zero/one/multiple device scenarios, and select the target device for testing.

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
- ✅ Run detection, report results, select device

### Step-Specific Rules:

- 🎯 Focus ONLY on device detection and selection
- 🚫 FORBIDDEN to test device connectivity — that is step 3
- 🚫 FORBIDDEN to gather preferences — that is step 4
- 💬 Output device list or auto-selection result only

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store selected device_serial and device_model in memory for subsequent steps
- 📖 No document output — all state is in-memory
- 🚫 FORBIDDEN to proceed without a selected device

## CONTEXT BOUNDARIES:

- Available: ADB validated on PATH (from step 1)
- Focus: Device detection and selection only
- Limits: Do not run connectivity tests, do not query device properties beyond what `adb devices` provides
- Dependencies: Step 1 confirmed ADB is available

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Detect Connected Devices

Execute: `adb devices`

Parse the output. The format is:
```
List of devices attached
{serial}\t{state}
```

Where `{state}` is one of: `device`, `unauthorized`, `offline`, `no permissions`.

**Count only lines with state `device`** — these are usable devices.
**Separately note lines with state `unauthorized`** — these need RSA authorization.

### 2. Handle Results by Count

**CASE A: No usable devices found AND unauthorized devices present**

Display:
```
✗ Device found but not authorized
→ Device serial: [serial from unauthorized line]

💡 On your Android device:
   1. Unlock the screen
   2. Look for "Allow USB debugging?" prompt
   3. Check "Always allow from this computer"
   4. Tap "Allow"

⚠️ After authorizing, run first-time-setup again.
```
Exit workflow.

**CASE B: No devices found at all (no lines after header)**

Display:
```
✗ No Android devices detected

💡 Connect your device and enable USB debugging:
   1. Connect device via USB cable
   2. On device: Settings → Developer Options → USB Debugging → Enable
   3. If Developer Options not visible: Settings → About Phone → Tap Build Number 7 times

⚠️ After connecting, run first-time-setup again.
```
Exit workflow.

**CASE C: Exactly 1 usable device found**

Extract the serial from the device line.
Execute: `adb -s {serial} shell getprop ro.product.model` to get the device model name.

Store in memory:
- `device_serial` = extracted serial
- `device_model` = model name from getprop

Display:
```
✓ Device detected: {device_model} ({device_serial})
```

Auto-proceed to step 3.

**CASE D: Multiple usable devices found**

Extract serial from each device line.
For each device, execute: `adb -s {serial} shell getprop ro.product.model` to get model names.

Display numbered selection menu:
```
→ Multiple devices detected:

  [1] {model_1} ({serial_1})
  [2] {model_2} ({serial_2})
  [3] {model_3} ({serial_3})
  ...

? Select device [1-{N}]:
```

Wait for user input.

**IF valid selection (1-N):**
Store in memory:
- `device_serial` = selected device serial
- `device_model` = selected device model

Display:
```
✓ Selected: {device_model} ({device_serial})
```

Proceed to step 3.

**IF invalid selection:**
Display:
```
✗ Invalid selection. Enter a number between 1 and {N}.
```
Redisplay the selection menu.

### 3. Auto-Proceed to Device Validation

Display:
```
→ Proceeding to device validation...
```

#### Menu Handling Logic:

- After device selection (auto or manual), immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- For CASE C (single device): Auto-proceed with no user input
- For CASE D (multiple devices): Proceed after valid user selection
- For CASE A and B: Exit workflow, do not proceed

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- `adb devices` executed and output parsed correctly
- Unauthorized devices detected and reported with fix instructions
- Single device auto-selected with model name displayed
- Multiple devices presented as numbered menu, user selected one
- `device_serial` and `device_model` stored in memory
- Auto-proceed to step-03-validation.md

### ❌ SYSTEM FAILURE:

- Proceeding without a selected device
- Not detecting unauthorized state
- Attempting connectivity tests in this step
- Querying device properties beyond model name
- Not displaying model name alongside serial
- Greeting the user or adding conversational text

**Master Rule:** Detect devices, select one, proceed. No unnecessary output.
