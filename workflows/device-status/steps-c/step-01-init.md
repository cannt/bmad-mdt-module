---
name: 'step-01-init'
description: 'Initialize device status check - load config, resolve paths, validate ADB'

nextStepFile: './step-02-checks.md'
sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
---

# Step 1: Initialize & Validate Prerequisites

## STEP GOAL:

Load MDT module configuration, resolve the sidecar memory path, and validate that ADB is available on the system PATH before proceeding to device checks.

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

- 🎯 Focus ONLY on config loading and ADB validation
- 🚫 FORBIDDEN to run device checks yet — that is step 2
- 🚫 FORBIDDEN to display any status summary yet — that is step 3
- 💬 Output only error messages if something fails

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store resolved config values in memory for subsequent steps
- 📖 No document output — all state is in-memory
- 🚫 FORBIDDEN to proceed if ADB is not available

## CONTEXT BOUNDARIES:

- Available: MDT module config with `device_serial`
- Focus: Config resolution and prerequisite validation
- Limits: Do not query device, do not check MCP, do not read sidecar yet
- Dependencies: None — this is the first step

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Load MDT Module Configuration

Load the MDT module config and resolve:

- `device_serial` — the target device ADB serial (e.g., "4B271JEKB07731")

Store in memory for use in step 2.

### 2. Resolve Sidecar Path

Resolve the Validator sidecar memory path:

- Sidecar file: `{sidecarFile}`

Verify the sidecar directory exists. If the directory does not exist:
- This is acceptable — treat as first-time use
- Set `sidecar_available = false`

If the directory exists:
- Set `sidecar_available = true`

### 3. Validate ADB Availability

Execute: `adb version`

**IF ADB is found:**
- Set `adb_available = true`
- Auto-proceed to step 2

**IF ADB is NOT found:**
- Display:
  ```
  ❌ ADB not found on system PATH
  💡 Install Android SDK platform-tools and ensure `adb` is on your PATH
  Workflow cannot continue without ADB.
  ```
- Exit workflow — do not proceed to step 2

### 4. Auto-Proceed to Device Checks

Display: **Proceeding to device checks...**

#### Menu Handling Logic:

- After ADB validation succeeds, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed init step with no user choices
- Proceed directly to next step after successful validation
- Only halt if ADB is not found (exit workflow)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- MDT config loaded with `device_serial` resolved
- Sidecar path resolved (existence checked, first-time flagged if missing)
- ADB validated on PATH
- Auto-proceed to step-02-checks.md

### ❌ SYSTEM FAILURE:

- Proceeding to step 2 without validating ADB
- Attempting device checks in this step
- Displaying status summary in this step
- Greeting the user or adding conversational text

**Master Rule:** Validate prerequisites, then proceed. No unnecessary output.
