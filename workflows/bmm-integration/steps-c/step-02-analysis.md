---
name: 'step-02-analysis'
description: 'Scan story content for hardware keywords and branch on results'

nextStepFile: './step-03-prompt.md'
hardwareKeywordsFile: '../data/hardware-keywords.md'
---

# Step 2: Pattern Analysis

## STEP GOAL:

Scan story_content against 8 hardware keyword categories and determine if device testing is relevant for this story.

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

- 🎯 Focus ONLY on keyword scanning and feature detection
- 🚫 FORBIDDEN to prompt user (that's Step 3)
- 🚫 FORBIDDEN to invoke device-test (that's Step 4)
- 🚫 FORBIDDEN to interpret or guess — only match exact keywords

## EXECUTION PROTOCOLS:

- 🎯 Follow MANDATORY SEQUENCE exactly
- 💾 Build detected_features[] list for Step 3
- 📖 Use case-insensitive matching throughout

## CONTEXT BOUNDARIES:

- Available: story_content (from Step 1), config_exists flag (from Step 1)
- Focus: Deterministic keyword matching only
- Limits: Do NOT interpret code meaning, do NOT prompt user
- Dependencies: story_content must be loaded from Step 1

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly.

### 1. Load Hardware Keywords

Load and parse {hardwareKeywordsFile}.

**If file not found:**
```
✗ Error: Keyword data missing: data/hardware-keywords.md
```
Exit workflow immediately.

Parse into 8 categories, each with its keyword list:
- Audio, Camera, Location, Sensors, Network, Storage, Permissions, UI Rendering

### 2. Check for Existing Device Testing Section

Search story_content for `## Device Testing` section header.

**If found:**
```
ℹ️ Previous device testing section found (will be replaced)
```
Remove the existing `## Device Testing` section and all content below it (up to the next `## ` header or end of file) from story_content. This enables the replace pattern for second-chance checkpoints and re-runs.

### 3. Scan for Hardware Keywords

For EACH of the 8 categories:
1. Take the category's keyword list
2. Search story_content for each keyword (case-insensitive)
3. If ANY keyword in the category matches, add the category name to detected_features[]

Do NOT count occurrences — just detect presence per category.

### 4. Branch on Results

**If detected_features[] is EMPTY (0 features):**

Append to story file at {story_file_path}:
```markdown

## Device Testing

✅ **No device testing needed**
- Analysis date: [current date]
- Hardware features detected: None
- This story does not involve device-specific code
```

Display:
```
✓ Analysis: No hardware features detected
✓ No device testing needed
```

Exit workflow immediately. Return control to calling workflow.

**If detected_features[] has 1+ features:**

Display:
```
✓ Analysis: [count] hardware feature(s) detected ([comma-separated list])
```

Store detected_features[] for Step 3. Immediately load, read entire file, then execute {nextStepFile}.

#### EXECUTION RULES:

- This is a conditional step — either exits or auto-proceeds
- No user interaction in this step
- If 0 features: append marker and exit
- If 1+ features: auto-proceed to Step 3

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Keywords loaded and parsed into 8 categories
- Existing Device Testing section detected and removed if present
- Story content scanned with case-insensitive matching
- detected_features[] correctly built (no false category additions)
- Correct branch taken (exit on 0, proceed on 1+)
- Terse status output displayed

### ❌ SYSTEM FAILURE:

- Interpreting code meaning instead of matching keywords
- Prompting user in this step
- Not removing existing Device Testing section (breaks replace pattern)
- Adding a category without a keyword match
- Verbose or conversational output

**Master Rule:** Match keywords exactly. Do not interpret. Exit or proceed based on results.
