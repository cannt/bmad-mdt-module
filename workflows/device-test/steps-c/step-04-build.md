---
name: 'step-04-build'
description: 'Build APK with smart rebuild detection and install on device via ADB'

nextStepFile: './step-05-test.md'
---

# Step 4: Build & Install

## STEP GOAL:

Compare APK and source file timestamps to determine if a rebuild is needed, run Gradle build if necessary, and install the APK on the target device via ADB. This step is the retest loop entry point — Step 8 loops back here.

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

- 🎯 Focus ONLY on building and installing the APK
- 🚫 FORBIDDEN to execute tests — that is step 5
- 🚫 FORBIDDEN to skip install even if rebuild was skipped
- 💬 Output progress lines for each phase

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Store build info in memory (APK version, build timestamp)
- 🚫 FORBIDDEN to proceed if build or install fails

## CONTEXT BOUNDARIES:

- Available from step 1: gradle_command, app_package, device_serial, project_root
- Available from step 3: device_ready, device properties
- Retest context: When looping from step 8, always rebuild

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Smart Rebuild Detection

Find `app/build/outputs/apk/debug/app-debug.apk`. If missing, set `needs_rebuild = true`.

If APK exists, find the most recently modified `.kt`, `.java`, or `.xml` file in `app/src/main/` and compare timestamps:
- `source_timestamp > apk_timestamp` → `needs_rebuild = true`
- `source_timestamp <= apk_timestamp` → `needs_rebuild = false`

**Retest loop override:** If looping from step 8, always `needs_rebuild = true`.

Display: `🔍 Rebuild check: {needs_rebuild ? "Source changes, rebuilding..." : "No changes, using existing APK"}`

### 2. Gradle Build (If Needed)

**IF `needs_rebuild = true`:** Execute `{gradle_command} assembleDebug`.
- **Success:** Set `build_status = "success"`, record `build_duration`, `build_timestamp`. Display: `🔧 Build: ✅ ({build_duration}s)`
- **Failure:** Display `❌ Build failed: {error}. Fix and run [DT] again.` Exit workflow.

**IF `needs_rebuild = false`:** Set `build_status = "skipped"`, use existing APK timestamp. Display: `⏩ Build: Skipped`

### 3. Get APK Version

Extract version: `adb -s {device_serial} shell dumpsys package {app_package} | grep versionName`. Store `apk_version` and `build_timestamp`.

### 4. Install APK

Install: `adb -s {device_serial} install -r {apk_path}`

**If success:** Display: `📲 Install: ✅ {app_package}`

**If failure:** Display error with guidance:
- `INSTALL_FAILED_UPDATE_INCOMPATIBLE` → "Uninstall existing: `adb uninstall {app_package}`"
- `INSTALL_FAILED_INSUFFICIENT_STORAGE` → "Free device storage"
- `INSTALL_FAILED_OLDER_SDK` → "Device API too low"
Exit workflow.

### 5. Display Build Summary

```
🔧 Build: {build_status} | Install: ✅ | APK: {apk_version} (built {build_timestamp})
```

### 6. Auto-Proceed to Test Execution

Display: **Proceeding to test execution...**

#### Menu Handling Logic:

- After successful install, immediately load, read entire file, then execute {nextStepFile}

#### EXECUTION RULES:

- This is an auto-proceed step with no user choices
- Only halt if build or install fails (exit workflow)

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Smart rebuild detection compared timestamps correctly
- Gradle build executed only when needed
- APK installed on target device
- Build info stored in memory
- Auto-proceed to step-05-test.md

### ❌ SYSTEM FAILURE:

- Rebuilding when no source changes exist (wasted time)
- Skipping rebuild when source changes exist (stale APK)
- Proceeding after build or install failure

**Master Rule:** Smart rebuild, clean install, fail fast on errors. Every second counts.
