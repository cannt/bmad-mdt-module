# Workflows Reference

MDT includes 5 workflows and 3 reusable tasks:

---

## Core Workflows

### device-test — Main Validation Journey

**Trigger:** `[DT]` Device Test
**Type:** Core

**Purpose:**
Execute the complete 8-step device testing flow: build APK, install on device, generate test scenarios from context, execute tests, capture logs/screenshots, analyze results, and generate report.

**When to Use:**
After implementing a hardware feature and wanting comprehensive validation. Works with story context (BMM) or standalone feature descriptions.

**Key Steps:**
1. Context analysis — detect hardware features and generate scenarios
2. Device check — verify connection and readiness
3. Build & install — `./gradlew assembleDebug` + ADB install
4. Test execution — run generated scenarios
5. Log capture — logcat + screenshots
6. Analysis — pattern matching and failure diagnosis
7. Report generation — metrics, pass/fail, recommendations
8. Documentation — append to story or standalone output

---

### bmm-integration — BMM Entry Point Hook

**Trigger:** Automatic (from BMM dev-story or code-review)
**Type:** Core

**Purpose:**
Bridge between BMM workflows and MDT device testing. Detects hardware keywords in stories and invokes device-test when appropriate.

**When to Use:**
Automatically triggered during BMM story development when hardware features are detected. Requires `enable_bmm_integration: true`.

**Key Steps:**
1. Story analysis — scan for hardware keywords
2. Detection prompt — present findings, offer test/skip
3. Invoke device-test — run validation with story context
4. Return results — append to story file

---

## Feature Workflows

### log-analysis — Deep Logcat Analysis

**Trigger:** `[LA]` Log Analysis
**Type:** Feature

**Purpose:**
Focused logcat investigation with pattern recognition. Captures logs, filters by relevance, matches against known failure signatures, and suggests fixes.

**When to Use:**
When debugging device behavior, investigating crashes, or analyzing performance issues.

**Key Steps:**
1. Capture logcat with optional filters
2. Filter by app package and severity
3. Pattern match against known issues
4. Generate diagnostic report with fix suggestions

---

## Utility Workflows

### device-status — Quick Device Check

**Trigger:** `[DS]` Device Status
**Type:** Utility

**Purpose:**
Quick device connection verification with device info summary.

**When to Use:**
Before testing, after reconnecting device, or to check last test results.

**Key Steps:**
1. ADB connection check
2. Device property query (model, Android version, battery)
3. mobile-mcp availability check
4. Last test summary from sidecar

---

### first-time-setup — Initial Configuration Wizard

**Trigger:** Automatic (on first use)
**Type:** Utility

**Purpose:**
One-time MDT setup: prerequisite verification, device detection, preference configuration, and connectivity test.

**When to Use:**
Auto-triggers on first MDT use when no config is detected.

**Key Steps:**
1. Verify prerequisites (ADB, Gradle)
2. Detect and select device
3. Validate device connection
4. Configure preferences
5. Run verification test

---

## Reusable Tasks

### generate-test-report
Creates formatted markdown test reports with metrics, screenshots, filtered logs, and pass/fail summary.

### analyze-logs
Parses logcat output, matches against known Android failure patterns, produces actionable diagnostics with fix suggestions.

### detect-test-scenarios
Generates context-aware test scenarios from story content by analyzing hardware keywords, acceptance criteria, and implementation notes.
