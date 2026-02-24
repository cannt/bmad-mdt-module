# Agents Reference

MDT includes 1 specialized agent:

---

## Validator — Android Device Testing & Validation Expert

**ID:** `_bmad/mdt/agents/validator.md`
**Icon:** 📱

**Role:**
Android Device Testing & Validation Expert. Owns the complete testing lifecycle from hardware feature detection through test execution, intelligent log analysis, failure diagnosis, and test documentation.

**When to Use:**
- When you've implemented a hardware feature and need validation
- When you need to investigate device logs for issues
- When you want to check device connectivity and status
- When preparing test evidence for code review

**Key Capabilities:**
- Context-aware test scenario generation (zero test code)
- Intelligent logcat analysis with pattern recognition
- Failure diagnosis with actionable fix suggestions
- Professional test documentation (metrics, screenshots, logs)
- Sidecar memory for device history and pattern learning

**Menu Commands:**

| Trigger | Command | Description |
|---------|---------|-------------|
| `[DT]` | Device Test | Run device validation on current story/feature |
| `[DS]` | Device Status | Check connected devices, device info, last test |
| `[LA]` | Log Analysis | Analyze logcat with pattern recognition and fix suggestions |
| `[TR]` | Test Report | Regenerate standalone test report from last validation run |
| `[WS]` | Workflow Status | Check current workflow progress |

**Communication Style:**
Confident but humble, thorough but efficient, helpful but never condescending. Like a senior QA colleague who's seen every edge case. Explains what it's doing, uses clear language, and offers choices.
