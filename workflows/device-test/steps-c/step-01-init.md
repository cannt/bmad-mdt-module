---
name: 'step-01-init'
description: 'Initialize device test - load config, resolve paths, validate prerequisites'

nextStepFile: './step-02-context.md'
sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
reportTemplate: '../templates/test-report.template.md'
---

# Step 1: Initialize & Validate Prerequisites

## STEP GOAL:

Load MDT module configuration, resolve story file and sidecar paths, and validate that ADB and Gradle are available before proceeding to context analysis.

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

### Step-Specific Rules:

- 🎯 Focus ONLY on config loading, path resolution, and prerequisite validation
- 🚫 FORBIDDEN to read story content — that is step 2
- 🚫 FORBIDDEN to check device connectivity — that is step 3
- 💬 Output only error messages if something fails

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store resolved config values in memory for subsequent steps
- 🚫 FORBIDDEN to proceed if any prerequisite fails

## CONTEXT BOUNDARIES:

- Available: MDT module config (device_serial, app_package, test_artifacts, test_mode, enable_bmm_integration)
- Focus: Config resolution and prerequisite validation
- Limits: Do not read story, do not query device
- Dependencies: None — this is the first step

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Load MDT Module Configuration

Load and resolve: `device_serial`, `app_package`, `test_artifacts`, `test_mode` (default: auto), `enable_bmm_integration`. Store all values in memory.

### 2. Resolve Story File Path

Search `{project-root}/_bmad-output/` for the most recent story file (pattern: `stories/epic-*/story-*.md` or `implementation-artifacts/*.md`).
- **Found:** Set `story_path`, `story_available = true`
- **Not found:** Set `story_available = false` (acceptable — step 2 uses defaults)

### 3. Resolve Sidecar Path

Verify `{sidecarFile}` directory exists.
- **Exists:** Set `sidecar_available = true`
- **Missing:** Set `sidecar_available = false` (acceptable — defaults used)

### 4. Resolve Report Output Path

Report: `{test_artifacts}/device-test-report-{timestamp}.md`. Template: `{reportTemplate}`. Create `test_artifacts` directory if missing.

### 5. Validate ADB

Execute `adb version`. **If not found:** Display `❌ ADB not found. Install Android SDK platform-tools and add to PATH.` Exit workflow.

### 6. Validate Gradle

Check for `./gradlew` (Unix) or `gradlew.bat` (Windows) in project root. **If not found:** Display `❌ Gradle wrapper not found. Run gradle wrapper in project root.` Exit workflow. **If found:** Set `gradle_command` to resolved path.

### 7. Display Init Summary

```
⚙️ Init: {app_package} | device:{device_serial} | story:{found/none} | sidecar:{found/none} | mode:{test_mode}
```

### 8. Auto-Proceed to Context Analysis

Display: **Proceeding to context analysis...**

#### Menu Handling Logic:

- After all validations succeed, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed init step with no user choices
- Only halt if a prerequisite fails (exit workflow)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- MDT config loaded with all variables resolved
- Story and sidecar paths resolved (or flagged as unavailable)
- ADB and Gradle validated
- Auto-proceed to step-02-context.md

### ❌ SYSTEM FAILURE:

- Proceeding without validating ADB or Gradle
- Reading story content or checking device in this step
- Continuing when a required prerequisite is missing

**Master Rule:** Validate all prerequisites, resolve all paths, then proceed. No unnecessary output.
