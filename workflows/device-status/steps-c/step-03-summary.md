---
name: 'step-03-summary'
description: 'Assemble and display formatted device status summary, update sidecar timestamp, clean exit'

sidecarFile: '{project-root}/_bmad/_memory/validator-sidecar/memories.md'
---

# Step 3: Display Summary & Exit

## STEP GOAL:

Assemble the emoji-rich formatted device status summary from collected check results, write the device check timestamp to the Validator sidecar memory, and exit cleanly.

## MANDATORY EXECUTION RULES (READ FIRST):

### Universal Rules:

- 🛑 NEVER generate content without user input (not applicable — this step is fully autonomous)
- 📖 CRITICAL: Read the complete step file before taking any action
- 📋 Execute prescriptively — exact output format, no deviation

### Role Reinforcement:

- ✅ You are a diagnostic tool — display results and exit
- ✅ Terse, informational, emoji-formatted output
- ✅ No greetings, no follow-up questions, no suggestions
- ✅ Do one thing well, then exit

### Step-Specific Rules:

- 🎯 Focus ONLY on assembling the summary and updating sidecar
- 🚫 FORBIDDEN to re-run any checks — use data from step 2
- 🚫 FORBIDDEN to offer "[T] Run device test now?" or any next action
- 🚫 FORBIDDEN to add conversational text before or after the summary
- 💬 Output ONLY the formatted summary block

## EXECUTION PROTOCOLS:

- 🎯 Follow the MANDATORY SEQUENCE exactly
- 💾 Write timestamp to sidecar memory
- 📖 This is the final step — no next step to load
- 🚫 FORBIDDEN to continue after displaying summary

## CONTEXT BOUNDARIES:

- Available from step 2: All check results in memory
- Focus: Format, display, write timestamp, exit
- Limits: Do not re-query device, do not prompt user
- Dependencies: All data collected in step 2

## MANDATORY SEQUENCE

**CRITICAL:** Follow this sequence exactly. Do not skip, reorder, or improvise.

### 1. Determine Summary Template

Based on collected results, select the appropriate template:

**Template A: Full Success (device connected, all checks passed)**

Use when: `device_connected = true` AND `first_time_user = false` AND no warnings

```
📱 Device Status
✅ Connected: {device_model} ({device_serial})
📊 Android {android_version} (API {api_level}) | Battery: {battery_level}% | Storage: {storage_free_mb} free
🧪 Last test: {test_history.date} - {test_history.result} ({test_history.summary})
Ready for testing.
```

**Template B: Full Success, First Time User**

Use when: `device_connected = true` AND `first_time_user = true` AND no warnings

```
📱 Device Status
✅ Connected: {device_model} ({device_serial})
📊 Android {android_version} (API {api_level}) | Battery: {battery_level}% | Storage: {storage_free_mb} free
🧪 No previous tests yet - ready to run your first validation!
```

**Template C: Success with Warnings**

Use when: `device_connected = true` AND (`battery_warning = true` OR `storage_warning = true` OR `mcp_available = false`)

```
📱 Device Status
✅ Connected: {device_model} ({device_serial})
📊 Android {android_version} (API {api_level}) | Battery: {battery_level}% | Storage: {storage_free_mb} free
{IF battery_warning}⚠️ Battery critically low ({battery_level}%) - testing may be unreliable{/IF}
{IF storage_warning}⚠️ Storage low ({storage_free_mb}MB) - app install may fail{/IF}
{IF NOT mcp_available}⚠️ mobile-mcp unavailable - ADB-only mode{/IF}
🧪 {IF first_time_user}No previous tests yet{ELSE}Last test: {test_history.date} - {test_history.result} ({test_history.summary}){/IF}
Ready for testing (with warnings).
```

**Template D: Device Not Connected (Skipped)**

Use when: `device_connected = false`

```
📱 Device Status
❌ Device: Not connected (skipped)
{IF mcp_available}✅ mobile-mcp: Available{ELSE}⚠️ mobile-mcp: Unavailable{/IF}
🧪 {IF first_time_user}No previous tests yet{ELSE}Last test: {test_history.date} - {test_history.result} ({test_history.summary}){/IF}
Status: Partial info only - connect device for full check.
```

### 2. Display Formatted Summary

Output the selected template with all variables resolved. Display as a single block — no line-by-line output, no pauses between lines.

### 3. Update Sidecar Timestamp

**IF sidecar directory exists (`sidecar_available = true`):**

Read `{sidecarFile}` and update or append the following entry:

```
Last Status Check: {current_date_time}
```

Format: `YYYY-MM-DD HH:MM:SS`

If the file already contains a "Last Status Check" line, replace it.
If not, append it.

**IF sidecar write fails:**
- Do NOT display an error to the user
- The status check is the primary value — sidecar write is secondary
- Silently continue to exit

**IF sidecar directory does not exist (`sidecar_available = false`):**
- Skip sidecar write entirely
- No error, no warning

### 4. Clean Exit

Workflow complete. Do not:
- Offer next actions
- Ask if the user wants to do anything else
- Display any text after the summary
- Load any further step files

---

## 🚨 SYSTEM SUCCESS/FAILURE METRICS

### ✅ SUCCESS:

- Correct template selected based on check results
- All variables resolved in summary output
- Summary displayed as single formatted block
- Sidecar timestamp updated (if available)
- Clean exit with no trailing output
- No "run test now?" or follow-up prompts

### ❌ SYSTEM FAILURE:

- Wrong template selected for the state
- Unresolved variables in output (showing `{variable_name}` literally)
- Re-running checks instead of using step 2 data
- Offering next actions or follow-up questions
- Adding conversational text around the summary
- Blocking on sidecar write failure
- Corrupting sidecar memory file

**Master Rule:** Display the summary, update the timestamp, exit. Nothing more.
