# Report Section Templates

**Purpose:** Exact markdown templates for each report section. Step 3 references these templates and fills in variables. Do not rephrase or creatively rewrite any content.

---

## Summary: Issues Found Path

**Condition:** `total_issues > 0`

```markdown
## Summary

**Issues Found:** {total_issues} ({critical_count} critical, {warning_count} warning, {info_count} info)

**Categories Detected:**
{for each category in categories_detected:}
- {severity_icon} {category_name} ({count} {severity})
{end for}

**Clean Categories:**
{for each category in categories_clean:}
- ✅ {category_name}: No issues detected
{end for}
```

**Severity icons:**
- CRITICAL: `✗`
- WARNING: `⚠️`
- INFO: `ℹ️`

---

## Summary: No Issues Path

**Condition:** `total_issues == 0 AND line_count > 0`

```markdown
## Summary

**Issues Found:** 0

✅ **No issues detected**

All 6 categories scanned:
- ✅ ANR: No application not responding events
- ✅ Crashes: No fatal exceptions
- ✅ Memory: No memory issues
- ✅ Permissions: No permission denials
- ✅ Network: No connection failures
- ✅ Device: No hardware errors

Your app's logs look clean! If you're experiencing issues, they may not be captured in logcat (e.g., silent failures, user-facing bugs without log output).
```

---

## Summary: Empty Logcat Path

**Condition:** `line_count == 0`

```markdown
## Summary

**Issues Found:** 0

⚠️ **No logs captured**

The app process was not found or has not generated any log output.

**Possible causes:**
- App has not been launched recently
- App process crashed and restarted with a new PID
- App package name may be incorrect in MDT config

**Recommendation:** Launch the app, reproduce the bug, then immediately re-run [LA].
```

---

## Issue Entry Template

**For each issue in the severity-grouped issues list:**

```markdown
### {Category}: {Brief description from first line of matched content}

**Severity:** {CRITICAL|WARNING|INFO}
**Category:** {category_name}
**Detected at:** Line {line_number}

**Log Excerpt:**
\```
{context_before (if available)}
{line_content}
{context_after (if available)}
{additional stack trace lines if attached}
\```

**Common Causes:**
{list common causes from pattern library for this category}

**Fix Suggestions:**
{list fix suggestions from pattern library for this category, numbered}

---
```

**Rules:**
- Each severity level gets its own `## {Severity} Issues` heading
- Each issue gets its own `### heading`
- Use `---` separator between issues within the same severity level
- Log excerpts are wrapped in code blocks
- Common causes and fix suggestions come EXACTLY from the pattern library - do not rephrase
- If multiple issues share the same category, use the same common causes and fix suggestions but different log excerpts

---

## Completion Banners

### Issues Found Banner

```
═══════════════════════════════════════════════════
  LOG ANALYSIS COMPLETE
═══════════════════════════════════════════════════
  Issues: {total_issues} ({critical_count} critical, {warning_count} warning, {info_count} info)
  Report: {outputFolder}/logcat-analysis-{file_timestamp}.md
  Duration: {duration}s
═══════════════════════════════════════════════════
```

### No Issues Banner

```
═══════════════════════════════════════════════════
  LOG ANALYSIS COMPLETE
═══════════════════════════════════════════════════
  ✅ No issues detected - app logs are clean
  Report: {outputFolder}/logcat-analysis-{file_timestamp}.md
  Duration: {duration}s
═══════════════════════════════════════════════════
```

### Empty Logcat Banner

```
═══════════════════════════════════════════════════
  LOG ANALYSIS COMPLETE
═══════════════════════════════════════════════════
  ⚠️ No logs captured - app process not found
  Report: {outputFolder}/logcat-analysis-{file_timestamp}.md
  Duration: {duration}s
  Tip: Launch app, reproduce bug, then re-run [LA]
═══════════════════════════════════════════════════
```
