# Task Specification: analyze-logs

**Module:** mdt
**Status:** Placeholder — To be created during workflow implementation
**Created:** 2026-02-17

---

## Task Overview

**Goal:** Parse logcat output, match against known failure patterns, and produce actionable diagnostics.

**Description:** Reusable task for log parsing with pattern recognition. Maintains a database of known Android failure signatures and maps them to root causes, fix suggestions, and documentation links. Used by device-test and log-analysis workflows.

**Type:** Reusable Task

---

## Inputs

- Raw logcat output (filtered by package)
- App package name
- Optional: tag/level filters
- Optional: sidecar history (for regression detection)

## Outputs

- Structured diagnostic report
- List of matched patterns with severity
- Fix suggestions with file/line references
- Documentation links

---

## Pattern Categories

1. **Permission denials** — SecurityException, missing manifest entries
2. **Service lifecycle** — Foreground service restrictions (Android 14+), service crashes
3. **Hardware errors** — AudioRecord errors, CameraX disconnects, sensor failures
4. **Memory issues** — OOM, excessive allocations, memory leaks
5. **Threading** — ANR warnings, main thread blocking, deadlocks
6. **Network** — Timeout, connection refused, SSL errors
7. **General crashes** — NPE, ClassCastException, stack traces

---

_Spec created on 2026-02-17 via BMAD Module workflow_
