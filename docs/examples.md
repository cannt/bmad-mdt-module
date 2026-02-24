# Examples & Use Cases

This section provides practical examples for using MDT: Mobile Device Testing & Validation.

---

## Example Workflows

### Example 1: Audio Recording Feature

You've just implemented audio recording in your app. MDT detects "audio recording" and "microphone" keywords in the story.

**What MDT tests:**
- RECORD_AUDIO permission grant/deny flows
- Recording quality (sample rate, bit depth)
- Audio latency measurement
- Background recording behavior
- Edge cases (no microphone, permission revoked mid-recording)

**Result:** 5 scenarios tested in ~45 seconds, report appended to story.

### Example 2: Camera Capture Feature

Story describes photo capture with CameraX.

**What MDT tests:**
- CAMERA permission flow
- Capture quality and resolution
- Orientation handling (portrait/landscape)
- Flash behavior
- Preview vs captured image consistency

### Example 3: Standalone Log Investigation

App crashes on startup. No story context — direct `[LA]` invocation.

**What MDT does:**
- Captures logcat filtered by package
- Identifies NPE in MainActivity.onCreate
- Matches pattern: "uninitialized ViewModel before setContentView"
- Suggests fix with exact file and line reference

---

## Common Scenarios

### Pre-Commit Validation
Before committing hardware code, run `[DT]` for a quick validation pass. Catches permission issues, lifecycle bugs, and hardware API misuse before they reach code review.

### Code Review Evidence
When creating a PR, test reports embedded in story files give reviewers confidence. Instead of "tested on my device," they see: specific scenarios tested, metrics measured, screenshots captured, and logs analyzed.

### Debugging Device Issues
When something works in the emulator but fails on device, `[LA]` provides deep logcat analysis with pattern recognition. Common catches: missing permissions, hardware-specific API behavior, Android version restrictions.

---

## Tips & Tricks

1. **Auto mode is recommended** — MDT knows when to test and what to check
2. **Keep your device charged** — MDT warns at <10% but testing drains battery
3. **Trust the skip option** — Some stories genuinely don't need device testing
4. **Check sidecar history** — Validator learns patterns specific to your device
5. **Use `[TR]` for reports** — Regenerate test reports without re-running tests

---

## Troubleshooting

### Common Issues

**Device not detected:**
- Verify USB cable (data, not charge-only)
- Check developer mode and USB debugging enabled
- Run `adb devices` manually to verify
- Try `adb kill-server && adb start-server`

**Build fails:**
- Ensure `./gradlew assembleDebug` works outside MDT
- Check for compilation errors in recent changes
- Verify Gradle daemon is running

**Tests timeout:**
- Check device isn't locked/sleeping
- Verify app installs and launches correctly
- Reduce test scope if device is slow

**Pattern not recognized:**
- MDT learns over time via sidecar memory
- Report unrecognized patterns to improve the database
- Manual log review may still be needed for novel issues

---

## Getting More Help

- Review the main BMAD documentation
- Check module configuration in module.yaml
- Run `[DS]` to verify device and MDT status
- Consult the Validator agent spec for detailed capabilities
