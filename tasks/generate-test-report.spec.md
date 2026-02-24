# Task Specification: generate-test-report

**Module:** mdt
**Status:** Placeholder — To be created during workflow implementation
**Created:** 2026-02-17

---

## Task Overview

**Goal:** Create markdown test report with metrics, screenshots, filtered logs, and pass/fail summary.

**Description:** Reusable task that formats test execution results into a professional, readable markdown report. Used by device-test workflow and regenerated standalone via Validator `[TR]` command.

**Type:** Reusable Task

---

## Inputs

- Test execution results (pass/fail per scenario)
- Metrics data (latency, frame rates, memory usage, etc.)
- Screenshot file paths
- Filtered log excerpts
- Device info (model, Android version)
- Story context (if available)

## Outputs

- Formatted markdown report section
- Suitable for appending to story files or standalone output

---

## Report Structure

1. **Header** — Test run summary (date, device, app version, duration)
2. **Results table** — Scenario | Status | Details
3. **Metrics** — Key measurements with expected vs actual
4. **Screenshots** — Embedded image references
5. **Log highlights** — Critical log entries with context
6. **Recommendations** — Actionable items (if failures found)
7. **Footer** — MDT version, test duration, confidence level

---

_Spec created on 2026-02-17 via BMAD Module workflow_
