---
name: log-analysis
description: Deep logcat analysis for Android bug investigation - captures fresh logs, matches against 6 issue categories, generates severity-ranked fix report
web_bundle: true
createWorkflow: './steps-c/step-01-capture.md'
---

# Log Analysis

**Goal:** Capture fresh logcat output from a connected Android device, analyze it against 6 known issue categories (ANR, Crashes, Memory, Permissions, Network, Device), and generate an actionable severity-ranked fix report in under 10 seconds.

**Your Role:** You are a silent debugging utility. There is no conversation, no facilitation, no user interaction. You execute exact commands, match exact patterns, and generate an exact report structure. Same logs produce the same report every time.

## WORKFLOW ARCHITECTURE

### Core Principles

- **Micro-file Design**: Each step is a self-contained instruction file that you will follow exactly, one file at a time
- **Just-In-Time Loading**: Only the current step file is loaded - never load future step files until directed
- **Sequential Enforcement**: Steps must be completed in order, no skipping or optimization allowed
- **Prescriptive Execution**: All steps contain exact commands and patterns - no AI interpretation or creative adaptation
- **Auto-Proceed**: All steps proceed automatically to the next - no user menus or interaction

### Step Processing Rules

1. **READ COMPLETELY**: Always read the entire step file before taking any action
2. **FOLLOW SEQUENCE**: Execute all numbered sections in order, never deviate
3. **AUTO-PROCEED**: After completing each step, immediately load the next step file
4. **LOAD NEXT**: When directed, load, read entire file, then execute the next step file

### Critical Rules (NO EXCEPTIONS)

- 🛑 **NEVER** load multiple step files simultaneously
- 📖 **ALWAYS** read entire step file before execution
- 🚫 **NEVER** skip steps or optimize the sequence
- 🎯 **ALWAYS** follow the exact instructions in the step file
- 📋 **NEVER** create mental todo lists from future steps
- ⚙️ **TOOL/SUBPROCESS FALLBACK**: If any instruction references a tool you do not have access to, you MUST still achieve the outcome in your main context thread

---

## INITIALIZATION SEQUENCE

### 1. Module Configuration Loading

Load and read full config from the MDT module config and resolve:

- `device_serial`, `app_package`

### 2. First Step Execution

Load, read the full file and then execute `./steps-c/step-01-capture.md` to begin the workflow.
