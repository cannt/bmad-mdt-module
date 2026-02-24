---
name: 'step-01-init'
description: 'Validate project context and prerequisites - Android project, BMAD framework, ADB, Gradle'

nextStepFile: './step-02-detection.md'
---

# Step 1: Project Context & Prerequisite Validation

## STEP GOAL:

Verify that we are in a valid Android project with BMAD installed, and that ADB and Gradle are available on the system PATH, before proceeding to device detection.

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
- ✅ Run checks, report results

### Step-Specific Rules:

- 🎯 Focus ONLY on project context and prerequisite validation
- 🚫 FORBIDDEN to detect devices — that is step 2
- 🚫 FORBIDDEN to gather preferences — that is step 4
- 💬 Output only check results (✓/✗) and error messages on failure

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 No file output — all state is in-memory
- 📖 No document tracking — single-session workflow
- 🚫 FORBIDDEN to proceed if any check fails

## CONTEXT BOUNDARIES:

- Available: Project filesystem, system PATH
- Focus: Environment validation only
- Limits: Do not run `adb devices`, do not query any device, do not read gradle files for app info
- Dependencies: None — this is the first step

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Validate Project Context

Check for the presence of these files/directories in the project root:

**Check 1: Android project**
- Look for `build.gradle` OR `build.gradle.kts` in project root
- **IF found:** Display `✓ Android project detected`
- **IF NOT found:**
  ```
  ✗ Not in an Android project root
  💡 Run first-time-setup from a directory containing build.gradle or build.gradle.kts

  ⚠️ Navigate to your Android project root and try again.
  ```
  Exit workflow.

**Check 2: App module**
- Look for `app/` directory in project root
- **IF found:** Display `✓ App module found`
- **IF NOT found:**
  ```
  ✗ No app/ module found
  💡 Expected an app/ directory in the project root

  ⚠️ Ensure this is a standard Android project with an app module.
  ```
  Exit workflow.

**Check 3: BMAD framework**
- Look for `_bmad/` directory in project root
- **IF found:** Display `✓ BMAD framework detected`
- **IF NOT found:**
  ```
  ✗ BMAD framework not installed
  💡 The _bmad/ directory is missing from the project root

  ⚠️ Install BMAD framework first, then run first-time-setup.
  ```
  Exit workflow.

### 2. Validate ADB

Execute: `adb version`

- **IF found:** Display `✓ ADB found: [version string]`
- **IF NOT found:**
  ```
  ✗ ADB not found on system PATH
  💡 Install Android SDK platform-tools and add to PATH:
     Mac:     brew install --cask android-platform-tools
     Linux:   sudo apt-get install android-tools-adb
     Windows: Download from developer.android.com/tools

  ⚠️ After installing, restart your terminal and run first-time-setup again.
  ```
  Exit workflow.

### 3. Validate Gradle Wrapper

Execute: `./gradlew --version`

- **IF found:** Display `✓ Gradle wrapper found: [version string]`
- **IF NOT found:**
  ```
  ✗ Gradle wrapper not found
  💡 Run the following in project root:
     gradle wrapper

  ⚠️ After creating the wrapper, run first-time-setup again.
  ```
  Exit workflow.

### 4. Auto-Proceed to Device Detection

All checks passed. Display:

```
─────────────────────────────
✓ Environment validated
→ Proceeding to device detection...
─────────────────────────────
```

#### Menu Handling Logic:

- After all validations succeed, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed init step with no user choices
- Proceed directly to next step after successful validation
- Only halt if any check fails (exit workflow)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Android project confirmed (build.gradle exists)
- App module confirmed (app/ exists)
- BMAD framework confirmed (_bmad/ exists)
- ADB validated on PATH with version displayed
- Gradle wrapper validated with version displayed
- Auto-proceed to step-02-detection.md

### ❌ SYSTEM FAILURE:

- Proceeding to step 2 without completing all checks
- Attempting device detection in this step
- Greeting the user or adding conversational text
- Running checks out of order
- Continuing after a failed check

**Master Rule:** Validate environment, report results, proceed or exit. No unnecessary output.
