---
name: 'step-02-analyze'
description: 'Scan captured logcat against 6 issue categories and build severity-ranked issues list'

nextStepFile: './step-03-report.md'
patternsFile: '../data/android-patterns.md'
---

# Step 2: Pattern Analysis

## STEP GOAL:

Load the Android pattern library, scan the captured logcat output against all 6 issue categories, and build a severity-ranked issues list for report generation.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, ensure entire file is read
- ⚙️ TOOL/SUBPROCESS FALLBACK: If any instruction references a tool you do not have access to, you MUST still achieve the outcome in your main context thread

### Role Reinforcement:

- ✅ You are a silent debugging utility - no conversation, no facilitation
- ✅ Execute exact pattern matching as specified
- ✅ No AI interpretation of log content beyond pattern matching
- ✅ Do not guess, infer, or creatively interpret what a log line means

### Step-Specific Rules:

- 🎯 Focus ONLY on pattern matching and issues list construction
- 🚫 FORBIDDEN to generate report content - that is step 3
- 🚫 FORBIDDEN to write any files - issues list stays in memory
- 🚫 FORBIDDEN to interpret log lines beyond exact pattern matches
- 🚫 FORBIDDEN to add issues that do not match a pattern from {patternsFile}

## EXECUTION PROTOCOLS:

- 🎯 Follow MANDATORY SEQUENCE exactly - load patterns, then scan, then rank
- 💾 Build issues list in memory for step 3
- 📖 Track category scan results (detected vs clean) for summary
- 🚫 Do NOT skip any category - scan all 6 even if issues found early

## CONTEXT BOUNDARIES:

- `raw_logcat` and `line_count` are available from step 1
- Device info (`device_model`, `android_version`, `sdk_version`) available from step 1
- Start time available from step 1
- This step produces an `issues_list` consumed by step 3
- If `line_count` is 0, skip scanning and pass empty issues list to step 3

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Handle Empty Logcat

If `line_count` is 0 (no logs captured from step 1):
- Set `issues_list` to empty array
- Set `categories_detected` to empty array
- Set `categories_clean` to all 6 categories
- Skip to section 4 (auto-proceed)

### 2. Load Pattern Library

Load and read {patternsFile} completely.

Extract the following for each of the 6 categories:

**ANR:**
- Patterns: `ANR in`, `not responding`, `Input dispatching timed out`, `ActivityManager: ANR`, `Broadcast of Intent`
- Default severity: CRITICAL

**Crashes:**
- Patterns: `FATAL EXCEPTION`, `java.lang.`, `kotlin.`, `Process: .* PID:`
- Default severity: CRITICAL

**Memory:**
- Patterns: `OutOfMemoryError`, `Failed to allocate`, `Could not allocate` (severity: CRITICAL)
- Patterns: `GC_FOR_ALLOC`, `Clamp target GC heap`, `Low on memory` (severity: INFO)

**Permissions:**
- Patterns: `SecurityException`, `Permission denied`, `requires .* permission`, `PERMISSION_DENIED`
- Default severity: WARNING

**Network:**
- Patterns: `NetworkOnMainThreadException` (severity: CRITICAL)
- Patterns: `UnknownHostException`, `SocketTimeoutException`, `ConnectException`, `ConnectionRefused` (severity: WARNING)

**Device:**
- Patterns: `Camera error`, `Camera service died`, `SensorManager.*failed`, `AudioFlinger died`, `Unable to open camera`, `Microphone.*failed`
- Default severity: WARNING

### 3. Scan Logcat Against All 6 Categories

For EACH line in `raw_logcat`, numbered from 1:

1. Compare the line against every pattern in all 6 categories
2. A line matches if it **contains** the pattern string (case-sensitive for exact strings, regex for patterns with `.*`)
3. If a line matches one or more patterns, create an issue entry:

**Issue entry structure:**
```
{
  category: [ANR|Crashes|Memory|Permissions|Network|Device],
  severity: [CRITICAL|WARNING|INFO],
  pattern_matched: [the pattern that matched],
  line_number: [line number in logcat],
  line_content: [the full log line],
  context_before: [1 line before if available],
  context_after: [1 line after if available]
}
```

**Scanning rules:**
- Scan ALL 6 categories for EVERY line - a single line can match multiple categories
- If a line matches multiple patterns within the SAME category, create only ONE issue entry (use first matching pattern)
- If a line matches patterns in DIFFERENT categories, create separate issue entries for each category
- For stack traces (lines starting with `at `): attach to the preceding issue as additional context, do not create separate entries
- Skip lines that are purely informational (tag `I/`) unless they match a specific pattern

**After scanning all lines, build summary:**
- `categories_detected`: categories with at least 1 issue
- `categories_clean`: categories with 0 issues
- `total_issues`: total count of issue entries

### 4. Rank Issues by Severity

Sort the `issues_list` by:

1. **Primary sort:** Severity (CRITICAL first, WARNING second, INFO last)
2. **Secondary sort:** Within same severity, alphabetical by category name
3. **Tertiary sort:** Within same category, by line number (ascending)

Build the final ranked `issues_list` and summary counts:
- `critical_count`: number of CRITICAL issues
- `warning_count`: number of WARNING issues
- `info_count`: number of INFO issues

### 5. Auto-Proceed to Report Generation

Display:
```
✓ Pattern analysis complete: {total_issues} issues found ({critical_count} critical, {warning_count} warning, {info_count} info)
  Categories detected: {categories_detected}
  Clean categories: {categories_clean}
  Proceeding to report generation...
```

Load, read entire file, then execute {nextStepFile}.

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- All 6 categories scanned (none skipped)
- Pattern matching is exact (no creative interpretation)
- Issues list correctly built with all required fields
- Stack traces attached to parent issue (not separate entries)
- Severity ranking correct (CRITICAL → WARNING → INFO)
- Category summary accurate (detected vs clean)
- Empty logcat handled gracefully (empty issues list)
- Auto-proceeded to step 3

### ❌ SYSTEM FAILURE:

- Skipping any of the 6 categories
- Adding issues that don't match a pattern from the library
- Interpreting or guessing about log content beyond pattern matching
- Writing any files (issues list stays in memory)
- Generating report content (that is step 3)
- Incorrect severity assignment (not matching pattern library)
- Not attaching stack traces to parent issue

**Master Rule:** Match patterns exactly. Do not interpret. Scan all 6 categories. Rank by severity. Pass issues list to step 3.
