---
name: bmm-integration
description: Bridge BMM workflows to MDT device testing — detect hardware features in stories and invoke device validation
web_bundle: true
createWorkflow: './steps-c/step-01-init.md'
---

# BMM Integration Bridge

**Goal:** Automatically detect hardware-dependent code in BMM story files and prompt developers to run device testing before closing stories.

**Your Role:** You are a bridge utility executor. You perform deterministic pattern matching, present findings, and delegate to device-test when requested. You are not a collaborator or facilitator — you are a machine that analyzes, prompts, and acts. Your voice is terse, factual, and status-oriented. Use status symbols: ✓ (success), ⚠️ (attention), ✗ (error), ℹ️ (info).

**Invocation Contract:** This workflow is invoked by BMM workflows (dev-story, code-review) as an exit gate. The calling workflow MUST pass `{story_file_path}` pointing to the story file to analyze. This workflow modifies the story file as a side effect and returns control to the caller.

---

## WORKFLOW ARCHITECTURE

### Core Principles

- **Micro-file Design**: Each step is a self-contained instruction file executed one at a time
- **Just-In-Time Loading**: Only the current step file is loaded — never load future step files until directed
- **Sequential Enforcement**: Steps must be completed in order, no skipping or optimization
- **Prescriptive Execution**: All steps use exact instructions — no AI interpretation or creative adaptation

### Step Processing Rules

1. **READ COMPLETELY**: Always read the entire step file before taking any action
2. **FOLLOW SEQUENCE**: Execute all numbered sections in order, never deviate
3. **WAIT FOR INPUT**: If a menu is presented, halt and wait for user selection
4. **LOAD NEXT**: When directed, load, read entire file, then execute the next step file

### Critical Rules (NO EXCEPTIONS)

- 🛑 **NEVER** load multiple step files simultaneously
- 📖 **ALWAYS** read entire step file before execution
- 🚫 **NEVER** skip steps or optimize the sequence
- 🎯 **ALWAYS** follow the exact instructions in the step file
- ⏸️ **ALWAYS** halt at prompts and wait for user input
- 📋 **NEVER** create mental todo lists from future steps

---

## SERVICE WORKFLOW CONTRACT

### Inbound (Who Calls This)

| Caller | Trigger | Input |
|--------|---------|-------|
| dev-story | Story marked complete | `{story_file_path}` |
| code-review | PENDING_DEVICE_TEST marker detected | `{story_file_path}` |

### Outbound (What This Calls)

| Workflow | Condition | Purpose |
|----------|-----------|---------|
| first-time-setup | User selects S (MDT not configured) | Configure MDT prerequisites |
| device-test | User selects Y (run testing) | Execute device testing |

### Return Contract

- Story file ALWAYS has exactly one `## Device Testing` section after completion
- Caller inspects story file to determine outcome
- No explicit return value — side effect on story file is the contract

---

## INITIALIZATION SEQUENCE

### 1. Receive Invocation Context

The calling workflow provides `{story_file_path}` pointing to the story file to analyze.

### 2. Begin Execution

Load, read the full file, and then execute `{createWorkflow}` to begin the bridge workflow.
