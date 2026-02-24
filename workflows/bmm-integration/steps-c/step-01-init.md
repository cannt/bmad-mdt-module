---
name: 'step-01-init'
description: 'Load story file and validate prerequisites'

nextStepFile: './step-02-analysis.md'
mdtConfigPath: '{project-root}/_bmad/modules/mdt/config.yaml'
---

# Step 1: Initialize

## STEP GOAL:

Load the story file from {story_file_path} and validate all prerequisites before analysis.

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

- 🎯 Focus ONLY on loading story file and checking prerequisites
- 🚫 FORBIDDEN to analyze story content (that's Step 2)
- 🚫 FORBIDDEN to prompt user (that's Step 3)

## EXECUTION PROTOCOLS:

- 🎯 Follow MANDATORY SEQUENCE exactly
- 💾 Store story_content in memory for Step 2
- 📖 Track config_exists flag for Step 3

## CONTEXT BOUNDARIES:

- Available: {story_file_path} from calling workflow
- Focus: File loading and prerequisite validation
- Limits: Do NOT analyze content, do NOT prompt user
- Dependencies: None — this is the first step

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. Load Story File

Read the file at {story_file_path}.

**If file not found:**
```
✗ Error: Story file not found: {story_file_path}
```
Exit workflow immediately.

**If file is empty or unreadable:**
```
✗ Error: Cannot read story file: {story_file_path}
```
Exit workflow immediately.

**If file loaded successfully:**
```
✓ Story loaded: [filename only]
```

Store the file content as story_content for Step 2.

### 2. Check MDT Configuration

Check if {mdtConfigPath} exists.

**If config exists:**
```
✓ MDT configured
```
Set config_exists = true.

**If config does NOT exist:**
```
⚠️ MDT not configured (setup available via [S] option)
```
Set config_exists = false. Do NOT exit — continue to Step 2.

### 3. Proceed to Analysis

Display:
```
**Proceeding to analysis...**
```

Immediately load, read entire file, then execute {nextStepFile}.

#### EXECUTION RULES:

- This is an auto-proceed init step with no user choices
- Proceed directly to next step after validation

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Story file loaded and content stored in memory
- MDT config checked and flag set
- Terse status output displayed
- Auto-proceeded to Step 2

### ❌ SYSTEM FAILURE:

- Analyzing story content in this step
- Prompting user in this step
- Not exiting on file-not-found error
- Verbose or conversational output

**Master Rule:** Load and validate only. Analysis happens in Step 2.
