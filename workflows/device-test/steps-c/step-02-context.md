---
name: 'step-02-context'
description: 'Analyze story content, extract hardware keywords, generate test scenarios from sidecar patterns'

nextStepFile: './step-03-device.md'
sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
---

# Step 2: Context Analysis

## STEP GOAL:

Read the story file to understand what feature was implemented, extract hardware-related keywords, map those keywords to test patterns in the Validator's sidecar memory, and generate a customized test scenario sequence for execution on device.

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
- ✅ Execute analysis and report results

### Step-Specific Rules:

- 🎯 Focus ONLY on story analysis and test scenario generation
- 🚫 FORBIDDEN to check device connectivity — that is step 3
- 🚫 FORBIDDEN to build or install anything — that is step 4
- 🚫 FORBIDDEN to execute any tests — that is step 5
- 💬 Output only the analysis summary line

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store generated test scenarios in memory for step 5
- 📖 No document output — all state is in-memory
- 🚫 FORBIDDEN to improvise test scenarios — use prescribed pattern matching only

## CONTEXT BOUNDARIES:

- Available from step 1: story_path, story_available, sidecar_available, app_package
- Focus: Story content analysis and test scenario generation
- Limits: Do not query device, do not build, do not execute tests
- Dependencies: Resolved paths from step 1

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Read Story File

**IF `story_available = true`:**
- Read the story file at `story_path`
- Extract the story title and description
- Store `feature_name` from the story title

**IF `story_available = false`:**
- Set `feature_name` to the app_package name
- Skip to section 3 (default test scenarios)

### 2. Extract Hardware Keywords

Scan the story content using these keyword pattern groups:

| Pattern Group | Keywords (case-insensitive regex) | Maps To |
|---|---|---|
| Audio | `audio\|microphone\|recording\|playback\|speaker\|waveform\|voice` | `audio_recording_pattern` |
| Camera | `camera\|photo\|capture\|preview\|flash\|image\|barcode\|qr` | `camera_capture_pattern` |
| Location | `gps\|location\|geofence\|map\|coordinates\|navigation` | `location_pattern` |
| Sensors | `accelerometer\|gyroscope\|sensor\|motion\|orientation\|compass` | `sensor_pattern` |
| Network | `bluetooth\|wifi\|nfc\|network\|connectivity\|download\|upload` | `network_pattern` |
| Storage | `file\|storage\|database\|cache\|download\|save\|export` | `storage_pattern` |
| Permissions | `permission\|runtime\|grant\|deny\|request` | `permission_pattern` |
| UI | `animation\|transition\|gesture\|scroll\|keyboard\|input\|display` | `ui_interaction_pattern` |

Store all matched pattern groups as `detected_patterns[]`.

**IF no keywords match any pattern:**
- Use `default_pattern` (basic app launch, navigation, background test)

### 3. Load Test Patterns from Sidecar

**IF `sidecar_available = true`:**
- Read `{sidecarFile}`
- For each entry in `detected_patterns[]`, search sidecar for the matching test pattern template
- Extract: scenario name, test steps, expected results, ADB commands

**IF `sidecar_available = false`:**
- Use built-in default patterns:

**Default Test Pattern (always included):**
1. App Launch — Verify app starts without crash
2. Permission Handling — Deny permission → verify error handling → grant → verify success
3. Background Transition — App to home → return → verify state preserved
4. Edge Case — Force stop → relaunch → verify clean recovery

### 4. Customize Scenarios with Story Details

For each loaded pattern, customize with story-specific details:

- Replace generic placeholders with feature-specific actions
  - Example: "Record audio" instead of "Use feature"
  - Example: "5-second recording" instead of "perform action"
  - Example: "waveform display" instead of "verify UI"
- Set concrete test durations and parameters from story context
- Generate specific ADB command sequences for each scenario

Store the complete test scenario sequence as `test_scenarios[]` in memory. Each scenario contains:
- `name` — descriptive scenario name
- `steps[]` — ordered list of ADB commands and checks
- `expected_result` — what success looks like
- `timeout` — maximum time for this scenario (seconds)

### 5. Display Analysis Summary

Display a single-line summary:

```
📖 Context: {feature_name} | Detected: {comma-separated detected patterns} | Scenarios: {count} generated
```

Example:
```
📖 Context: Audio Recording Pipeline | Detected: audio, permission, ui | Scenarios: 4 generated
```

### 6. Auto-Proceed to Device Check

Display: **Proceeding to device check...**

#### Menu Handling Logic:

- After scenario generation completes, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step with no user choices
- Proceed directly to next step after scenario generation
- Only halt if story file cannot be read (use defaults and continue)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Story file read and analyzed (or gracefully defaulted)
- Hardware keywords extracted via prescribed regex patterns
- Test patterns loaded from sidecar (or defaults used)
- Scenarios customized with story-specific details
- Complete test scenario sequence stored in memory
- Minimum 4 test scenarios generated
- Single-line analysis summary displayed
- Auto-proceed to step-03-device.md

### ❌ SYSTEM FAILURE:

- Improvising test scenarios instead of using pattern matching
- Querying the device in this step
- Building or installing in this step
- Generating fewer than 4 test scenarios without justification
- Verbose output or conversational text

**Master Rule:** Analyze story, match patterns, generate scenarios. Prescribed methods only, no improvisation.
