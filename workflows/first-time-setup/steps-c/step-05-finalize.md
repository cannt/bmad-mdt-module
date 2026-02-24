---
name: 'step-05-finalize'
description: 'Run final connectivity test via device-status, write config and sidecar, display success summary'

deviceStatusWorkflow: '{project-root}/src/modules/mdt/workflows/device-status/workflow.md'
---

# Step 5: Final Test & Configuration Write

## STEP GOAL:

Validate end-to-end device connectivity by delegating to the device-status workflow, then write the MDT config file, initialize the Validator sidecar memory, create required directories, and display the success summary.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: This is the final step — no next step to load
- 📋 Execute prescriptively — no creative interpretation

### Role Reinforcement:

- ✅ You are a setup configuration assistant, not a conversational partner
- ✅ Terse, informational, status-report style output
- ✅ No greetings, no explanations, no small talk
- ✅ Validate, write, confirm

### Step-Specific Rules:

- 🎯 Focus ONLY on final validation, config write, and sidecar initialization
- 🚫 FORBIDDEN to re-detect devices or re-gather preferences
- 🚫 FORBIDDEN to write config BEFORE the final validation passes
- 💬 Output validation result, then config write confirmation, then success summary

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Write config file and sidecar memory as final artifacts
- 📖 This is the LAST step — workflow ends after success summary
- 🚫 FORBIDDEN to write any files if final validation fails

## CONTEXT BOUNDARIES:

- Available from previous steps:
  - `device_serial`, `device_model`, `device_manufacturer` (step 2)
  - `android_version`, `sdk_level` (step 3)
  - `app_package`, `test_mode`, `enable_bmm_integration` (step 4)
- Focus: Final validation + artifact creation
- Limits: Do not re-run any previous step logic
- Dependencies: All data from steps 2-4 must be in memory

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Run Final Connectivity Test

Delegate to the device-status workflow for end-to-end validation.

Load and execute {deviceStatusWorkflow} using the `device_serial` from memory.

**IF device-status succeeds (device responds with status summary):**
Display:
```
✓ Connectivity test passed
```
Proceed to section 2.

**IF device-status fails:**
Display:
```
✗ Final connectivity test failed

💡 The device was reachable in step 3 but device-status workflow failed.
   This may indicate:
   - Device was disconnected during setup
   - ADB server became unresponsive
   - Device entered sleep mode

   Try:
   1. Wake and unlock the device
   2. Run: adb kill-server && adb start-server
   3. Verify with: adb -s {device_serial} shell echo ok

⚠️ Run first-time-setup again after fixing.
```
Exit workflow. Do NOT write any config files.

### 2. Create Required Directories

Create the following directories if they do not already exist:

- `{project-root}/_bmad/modules/mdt/`
- `{project-root}/_bmad/_memory/validator-sidecar/`
- `{project-root}/_bmad-output/mdt-test-artifacts/`

Display:
```
✓ Directories ready
```

### 3. Write MDT Config File

Write to `{project-root}/_bmad/modules/mdt/config.yaml`:

```yaml
# MDT Module Configuration
# Created by first-time-setup wizard on {current_date}

device_serial: "{device_serial}"
app_package: "{app_package}"
test_artifacts: "{project-root}/_bmad-output/mdt-test-artifacts"
test_mode: "{test_mode}"
enable_bmm_integration: {enable_bmm_integration}
```

Display:
```
✓ Config saved: _bmad/modules/mdt/config.yaml
```

### 4. Initialize Validator Sidecar Memory

Write to `{project-root}/_bmad/_memory/validator-sidecar/memories.md`:

```markdown
# Validator Sidecar Memory

Auto-initialized by first-time-setup on {current_date}

## Test Patterns
<!-- Populated by Validator agent as tests are created -->

## Failure Signatures
<!-- Populated by device-test as failures are diagnosed -->

## Performance Baselines
<!-- Populated by device-test as metrics are captured -->

## Tracking Data
- Total Tests: 0
- Last Test: Never
- Last Test Status: N/A
- Last Test Feature: N/A
```

Display:
```
✓ Sidecar initialized: _bmad/_memory/validator-sidecar/memories.md
```

### 5. Display Success Summary

Display:
```
═══════════════════════════════════════
✅ MDT Setup Complete!
═══════════════════════════════════════

  Device:          {device_manufacturer} {device_model}
  Android:         {android_version} (SDK {sdk_level})
  Serial:          {device_serial}
  Package:         {app_package}
  Test mode:       {test_mode}
  BMM integration: {enabled/disabled}

  Config:          _bmad/modules/mdt/config.yaml
  Sidecar:         _bmad/_memory/validator-sidecar/memories.md
  Artifacts:       _bmad-output/mdt-test-artifacts/

═══════════════════════════════════════
→ Ready to use! Try [DT] in Validator agent
═══════════════════════════════════════
```

Workflow complete. No next step.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- device-status workflow passed (end-to-end connectivity confirmed)
- All 3 directories created (or confirmed existing)
- Config YAML written with all values from steps 2-4
- Sidecar memory initialized with correct structure
- Success summary displayed with complete configuration details
- User knows next step: `[DT]` in Validator agent

### ❌ SYSTEM FAILURE:

- Writing config before final validation passes
- Writing partial config (missing values)
- Not creating required directories
- Not initializing sidecar memory
- Proceeding after device-status failure
- Not displaying success summary
- Greeting the user or adding conversational text

**Master Rule:** Validate first, write only on success, display complete summary. No partial configurations.
