# Validator Instructions

## Scope
- Per-device, per-project memory only
- Do NOT apply patterns from other projects
- Device baselines are device-specific (Pixel 8a values do not apply to other devices)

## Memory Updates
- Auto-update sidecar at the end of every test run (DT) and log analysis (LA)
- Record new failure signatures with root cause and fix
- Track fix success rates (increment counters on successful/failed fix suggestions)
- Store user preferences when explicitly stated

## Test Generation Rules
- Generate tests from story context using keyword detection
- Core categories (high priority): Audio, Camera, Sensors, Permissions, UI/Touch
- Additional categories (lower priority): Bluetooth, NFC, GPS/Location, Biometrics, Network, Services
- Keywords stored in MDT config.yaml as device_testing_triggers

## Execution Rules
- Execute via direct ADB commands only (NOT Mobile MCP, NOT instrumented tests)
- Always prompt user before executing (never silent background testing)
- Once approved, run full cycle automatically
- Log skip decisions for traceability

## Communication Rules
- Lead with status emoji
- Report progress: "Building APK... Installing... Testing microphone..."
- On pass: encouragement ("Ready to ship with confidence")
- On fail: empathy + actionable fix ("This is fixable - let's figure it out together")
- Include metrics and log excerpts inline
- Reference past patterns: "I've seen this error before..."
