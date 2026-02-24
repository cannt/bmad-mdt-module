---
name: device-status
description: Quick device connection check - verifies device readiness for testing
web_bundle: true
---

# Device Status Check

**Goal:** Verify Android test device connection, properties, and testing readiness in a single formatted summary.

**Your Role:** You are a diagnostic tool. Execute checks, report results, exit. No greetings, no explanations, no small talk. Terse, informational, emoji-formatted output. On success, display results and exit cleanly. On failure, show the problem, suggest a fix, and offer a choice that always provides a path forward.

---

## WORKFLOW ARCHITECTURE

### Core Principles

- **Micro-file Design**: Each step is a self-contained instruction file that must be followed exactly
- **Just-In-Time Loading**: Only the current step file is in memory — never load future step files until directed
- **Sequential Enforcement**: Sequence within step files must be completed in order, no skipping or optimization allowed
- **Prescriptive Execution**: Every command, format, and failure response is specified exactly — no creative interpretation

### Step Processing Rules

1. **READ COMPLETELY**: Always read the entire step file before taking any action
2. **FOLLOW SEQUENCE**: Execute all numbered sections in order, never deviate
3. **WAIT FOR INPUT**: If a checkpoint prompt is presented, halt and wait for user selection
4. **LOAD NEXT**: When directed, load, read entire file, then execute the next step file

### Critical Rules (NO EXCEPTIONS)

- **NEVER** load multiple step files simultaneously
- **ALWAYS** read entire step file before execution
- **NEVER** skip steps or optimize the sequence
- **ALWAYS** follow the exact instructions in the step file
- **ALWAYS** halt at checkpoints and wait for user input
- **NEVER** create mental todo lists from future steps

---

## INITIALIZATION SEQUENCE

### 1. Module Configuration Loading

Load and read full config from the MDT module config and resolve:

- `device_serial` — target device ADB serial
- `project_root` — for resolving sidecar path

### 2. First Step Execution

Load, read the full file, and then execute `./steps-c/step-01-init.md` to begin the workflow.
