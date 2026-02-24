# Getting Started with MDT: Mobile Device Testing & Validation

Welcome to MDT! This guide will help you get up and running.

---

## What This Module Does

MDT is an AI-powered QA partner that provides instant hardware validation during Android development. When you implement hardware features (audio, camera, sensors, permissions), MDT detects them, runs context-aware tests on your physical device, and documents the results — all in under a minute without breaking your flow state.

---

## Installation

If you haven't installed the module yet:

```bash
bmad install mdt
```

Follow the prompts to configure:
- Your device serial (ADB)
- App package name
- Testing mode preference (auto/manual/skip)
- Test artifacts output location
- BMM integration toggle

---

## Prerequisites

Before using MDT, ensure you have:

1. **ADB** (Android Debug Bridge) installed via Android SDK
2. **Physical Android device** connected via USB with developer mode enabled
3. **Gradle** project with `./gradlew assembleDebug` working
4. **BMAD** framework installed (BMM module recommended for full integration)

---

## First Steps

### 1. Check Device Connection

Run `[DS]` (Device Status) to verify your device is connected and ready:

```
📱 Device Status
Model: Pixel 8a
Android: 14 (API 34)
Battery: 85%
Connection: USB (stable)
```

### 2. Run Your First Test

Either:
- **With BMM:** Work on a story with hardware features — MDT auto-detects and prompts
- **Direct:** Run `[DT]` (Device Test) and describe the feature to test

### 3. Review Results

Test results include pass/fail summary, metrics, screenshots, and log highlights — appended to your story or as a standalone report.

---

## Common Use Cases

### Hardware Feature Validation
Implementing audio recording, camera capture, or sensor reading? MDT generates and runs relevant test scenarios automatically.

### Log Investigation
Something not working right? Run `[LA]` (Log Analysis) for deep logcat investigation with pattern recognition and fix suggestions.

### Pre-Commit Confidence
Before committing hardware-related code, run `[DT]` for a quick validation pass. Results document what was tested and verified.

### Code Review Evidence
Test reports embedded in stories give PR reviewers professional test evidence instead of "tested on my device."

---

## What's Next?

- Check out the [Agents Reference](agents.md) to meet Validator
- Browse the [Workflows Reference](workflows.md) to see what you can do
- See [Examples](examples.md) for real-world usage

---

## Need Help?

If you run into issues:
1. Run `[DS]` to verify device connection
2. Check the troubleshooting section in examples.md
3. Review your module configuration in module.yaml
4. Consult the broader BMAD documentation
