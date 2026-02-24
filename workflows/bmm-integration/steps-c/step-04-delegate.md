---
name: 'step-04-delegate'
description: 'Invoke device-test workflow and append results to story'

deviceTestWorkflow: '{project-root}/src/modules/mdt/workflows/device-test/workflow.md'
---

# Step 4: Device Test Delegation

## STEP GOAL:

Invoke the device-test workflow, wait for completion, and append test results to the story file.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- ⚙️ TOOL/SUBPROCESS FALLBACK: If any tool is unavailable, achieve the outcome in main thread

### Role Reinforcement:

- ✅ You are a bridge utility executor — terse, factual, status-oriented
- ✅ Use status symbols: ✓ (success), ⚠️ (warning), ✗ (error), ℹ️ (info)
- ✅ No conversational warmth — report facts only

### Step-Specific Rules:

- 🎯 Focus ONLY on invoking device-test and appending results
- 🚫 FORBIDDEN to re-analyze story content
- 🚫 FORBIDDEN to re-prompt user
- 🚫 FORBIDDEN to modify test results — append as received

## EXECUTION PROTOCOLS:

- 🎯 Follow MANDATORY SEQUENCE exactly
- 💾 Append test results to story file
- 📖 This is the final step — no next step to load

## CONTEXT BOUNDARIES:

- Available: detected_features[] (from Step 2), {story_file_path} (from frontmatter)
- Focus: Delegation and result documentation
- Limits: Do NOT re-analyze, do NOT re-prompt, do NOT modify results
- Dependencies: User selected Y in Step 3

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. Invoke Device-Test Workflow

Load and execute {deviceTestWorkflow}, passing {story_file_path} as context.

**If device-test workflow not found:**

Append to story file at {story_file_path}:
```markdown

## Device Testing

✗ **Device test failed** ([current date])
- Detected features: [comma-separated detected_features]
- Error: device-test workflow not found
- Action: Verify MDT module installation
```

Display:
```
✗ Error: device-test workflow not found
✓ Failure recorded in story
```

Exit workflow immediately.

### 2. Wait for Device-Test Completion

Wait for device-test workflow to complete. Device testing typically takes 60-180 seconds.

**If device-test completes successfully:**

Proceed to section 3.

**If device-test fails mid-execution:**

Capture whatever results are available. Proceed to section 3 with partial/failure results.

### 3. Append Results to Story

Append to story file at {story_file_path}:

**If tests passed:**
```markdown

## Device Testing

✅ **Device tests passed** ([current date])
- Features tested: [comma-separated detected_features]
- Device: [device name and OS from test results]
- Test mode: [test mode from results]
- Results: [pass count] scenarios passed, [fail count] failed
- Duration: [duration] seconds
- Full report: [path to test artifacts if available]
```

**If tests failed:**
```markdown

## Device Testing

✗ **Device tests failed** ([current date])
- Features tested: [comma-separated detected_features]
- Device: [device name and OS from test results]
- Test mode: [test mode from results]
- Results: [pass count] scenarios passed, [fail count] failed
- Duration: [duration] seconds
- Full report: [path to test artifacts if available]
- Action: Review failures before merging
```

**If device-test crashed or returned partial results:**
```markdown

## Device Testing

✗ **Device test incomplete** ([current date])
- Features tested: [comma-separated detected_features]
- Error: [error description from device-test]
- Partial results: [whatever was captured]
- Action: Re-run device testing manually
```

### 4. Display Completion Status

**If tests passed:**
```
✓ Device tests passed ([pass count] scenarios, [duration]s)
✓ Results appended to story
```

**If tests failed:**
```
✗ Device tests failed ([fail count] failures)
✓ Results appended to story
```

**If incomplete:**
```
✗ Device test incomplete
✓ Partial results appended to story
```

### 5. Exit Workflow

This is the final step. Exit workflow and return control to the calling workflow (dev-story or code-review).

No next step to load. Workflow complete.

#### EXECUTION RULES:

- This is the final step — no menu, no next step
- Always append results to story before exiting (even on failure)
- Always exit after appending results

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- device-test workflow invoked correctly
- Test results (pass, fail, or partial) appended to story
- Terse completion status displayed
- Workflow exited cleanly, control returned to caller

### ❌ SYSTEM FAILURE:

- Not appending results on device-test failure
- Re-prompting user after test completion
- Modifying or summarizing test results
- Not exiting after results appended
- Verbose or conversational output

**Master Rule:** Invoke, wait, append results exactly as received, exit. This is the last step.
