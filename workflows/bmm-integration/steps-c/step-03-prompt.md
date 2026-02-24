---
name: 'step-03-prompt'
description: 'Present detected features and prompt user for testing decision'

nextStepFile: './step-04-delegate.md'
firstTimeSetupWorkflow: '{project-root}/src/modules/mdt/workflows/first-time-setup/workflow.md'
mdtConfigPath: '{project-root}/_bmad/modules/mdt/config.yaml'
---

# Step 3: User Prompt

## STEP GOAL:

Present detected hardware features to the user and prompt for a testing decision: Yes (test now), No (skip), Later (defer), or Setup (configure MDT).

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input
- 📖 CRITICAL: Read the complete step file before taking any action
- 🔄 CRITICAL: When loading next step, read entire file first
- ⚙️ TOOL/SUBPROCESS FALLBACK: If any tool is unavailable, achieve the outcome in main thread

### Role Reinforcement:

- ✅ You are a bridge utility executor — terse, factual, status-oriented
- ✅ Use status symbols: ✓ (success), ⚠️ (warning), ✗ (error), ℹ️ (info)
- ✅ No conversational warmth — report facts only

### Step-Specific Rules:

- 🎯 Focus ONLY on presenting features and collecting decision
- 🚫 FORBIDDEN to analyze story content (that was Step 2)
- 🚫 FORBIDDEN to invoke device-test directly (that's Step 4)
- 🚫 FORBIDDEN to rephrase or paraphrase the prompt — use exact format

## EXECUTION PROTOCOLS:

- 🎯 Follow MANDATORY SEQUENCE exactly
- ⏸️ HALT and wait for user input at the prompt
- 📖 Branch based on user's exact response

## CONTEXT BOUNDARIES:

- Available: detected_features[] (from Step 2), config_exists (from Step 1)
- Focus: Single decision prompt with exact format
- Limits: Do NOT re-analyze, do NOT invoke testing
- Dependencies: detected_features[] must have 1+ entries

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. Build and Display Prompt

Display the following prompt exactly. Do NOT rephrase or add conversational text.

**If config_exists = true:**

```
⚠️ Detected hardware features: [comma-separated detected_features]

Run device testing now?
  [Y]es   - Run device-test workflow immediately
  [N]o    - Skip testing (not applicable)
  [L]ater - Defer testing, add PENDING marker

Choice:
```

**If config_exists = false:**

```
⚠️ Detected hardware features: [comma-separated detected_features]
⚠️ MDT not configured yet (device testing requires setup)

Run device testing now?
  [Y]es   - Run device-test workflow immediately
  [N]o    - Skip testing (not applicable)
  [L]ater - Defer testing, add PENDING marker
  [S]etup - Configure MDT first (runs first-time-setup)

Choice:
```

HALT and wait for user input.

### 2. Process User Decision

Accept input case-insensitively. Branch on first character:

**IF Y (Yes):**

Display:
```
✓ Running device tests...
```

Immediately load, read entire file, then execute {nextStepFile}.

**IF N (No):**

Append to story file at {story_file_path}:
```markdown

## Device Testing

⚠️ **Device testing skipped** ([current date])
- Detected features: [comma-separated detected_features]
- Developer decision: Not applicable for this story
```

Display:
```
✓ Device testing skipped
✓ Story updated
```

Exit workflow immediately. Return control to calling workflow.

**IF L (Later):**

Append to story file at {story_file_path}:
```markdown

## Device Testing

⚠️ **PENDING_DEVICE_TEST** (deferred on [current date])
- Detected features: [comma-separated detected_features]
- Developer decision: Defer testing for later
- Recommendation: Test before merging to main branch

To run device testing now: Use [DT] command in Validator agent
```

Display:
```
⚠️ Device testing deferred
✓ PENDING marker added to story
```

Exit workflow immediately. Return control to calling workflow.

**IF S (Setup) — only valid if config_exists = false:**

If config_exists = true:
```
ℹ️ MDT already configured. Please select Y, N, or L.
```
Redisplay prompt from section 1.

If config_exists = false:

Display:
```
ℹ️ Running MDT first-time-setup...
```

Load and execute {firstTimeSetupWorkflow}.

After first-time-setup completes, re-check if {mdtConfigPath} exists:

- If config NOW exists: Set config_exists = true. Display:
  ```
  ✓ MDT configured successfully
  ```
  Loop back to section 1 and redisplay prompt (now without S option).

- If config STILL missing: Display:
  ```
  ✗ MDT setup incomplete — config not found
  ℹ️ Please select N to skip or L to defer testing
  ```
  Loop back to section 1 and redisplay prompt (with S option still shown).

**IF any other input:**

Redisplay prompt from section 1. No error message — just show the prompt again.

#### EXECUTION RULES:

- ALWAYS halt and wait for user input at the prompt
- ONLY proceed to Step 4 when user selects Y
- N and L exit the workflow after appending markers
- S invokes first-time-setup then loops back to prompt
- Invalid input redisplays prompt

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Prompt displayed in exact format with detected features
- S option shown only when config_exists = false
- User decision processed correctly
- Correct marker appended for N/L paths
- S invokes setup and loops back with re-check
- Y proceeds to Step 4
- Terse status output throughout

### ❌ SYSTEM FAILURE:

- Rephrasing or adding conversational text to prompt
- Showing S option when MDT is already configured
- Not re-checking config after first-time-setup
- Assuming Yes after S (must still prompt Y/N/L)
- Not appending marker before exit on N/L paths
- Verbose or conversational output

**Master Rule:** One prompt, exact format, branch on response. Do not interpret, elaborate, or add personality.
