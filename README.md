# MDT: Mobile Device Testing & Validation

AI-powered QA partner for Android hardware validation

Zero-code device testing embedded in your development workflow

---

## Overview

MDT closes the gap between AI-driven development and real-world hardware testing. When a developer finishes implementing a hardware feature (audio, camera, sensors, permissions), MDT automatically detects it, validates on a physical device, and documents the results — all without breaking the developer's flow state.

It's not automated testing — it's AI-assisted hardware validation embedded in the development workflow. MDT doesn't just run tests; it understands what to test and why, and when things fail, it knows what went wrong.

---

## Installation

### Via BMAD CLI (recommended)

```bash
npx bmad-method install \
  --custom-content /path/to/mdt-module \
  --modules bmm,bmb \
  --tools claude-code
```

### From GitHub

```bash
git clone https://github.com/cannt/bmad-mdt-module.git
npx bmad-method install \
  --custom-content ./bmad-mdt-module \
  --modules bmm,bmb \
  --tools claude-code
```

### Prerequisites

- [BMAD Method](https://github.com/bmad-method/bmad-method) installed in your project
- Android device connected via USB with ADB debugging enabled
- ADB installed and accessible in your PATH

---

## Quick Start

1. Connect your Android device via USB
2. Run `[DS]` to verify device connection
3. Start working on a story with hardware features
4. MDT detects hardware keywords and prompts for testing
5. Tests run in ~45 seconds — results appended to your story

**For detailed documentation, see [docs/](docs/).**

---

## Components

### Agents

| Agent | Icon | Role |
|-------|------|------|
| Validator | 📱 | Android Device Testing & Validation Expert |

Single agent with sidecar memory — learns your device patterns and testing preferences over time.

### Workflows

| Workflow | Type | Description |
|----------|------|-------------|
| device-test | Core | Complete 8-step device validation journey |
| bmm-integration | Core | Bridge between BMM workflows and MDT testing |
| log-analysis | Feature | Deep logcat analysis with pattern recognition |
| device-status | Utility | Quick device connection and info check |
| first-time-setup | Utility | One-time configuration wizard |

### Reusable Tasks

| Task | Description |
|------|-------------|
| generate-test-report | Markdown report with metrics, screenshots, pass/fail |
| analyze-logs | Log parsing and failure pattern matching |
| detect-test-scenarios | Context-aware scenario generation from story content |

---

## Configuration

The module supports these configuration options (set during installation):

| Variable | Description | Default |
|----------|-------------|---------|
| `device_serial` | ADB serial of your Android device | (required) |
| `app_package` | Android app package name | directory name |
| `test_mode` | auto / manual / skip | auto |
| `test_artifacts` | Where to store test reports | `{output_folder}/test-artifacts` |
| `enable_bmm_integration` | Hook into BMM dev-story workflow | true |

---

## Module Structure

```
mdt/
├── module.yaml
├── module-help.csv
├── README.md
├── TODO.md
├── docs/
│   ├── getting-started.md
│   ├── agents.md
│   ├── workflows.md
│   └── examples.md
├── agents/
│   └── validator/
│       ├── validator.agent.yaml
│       └── validator-sidecar/
├── workflows/
│   ├── device-test/
│   ├── bmm-integration/
│   ├── log-analysis/
│   ├── device-status/
│   └── first-time-setup/
└── tasks/
    ├── generate-test-report.spec.md
    ├── analyze-logs.spec.md
    └── detect-test-scenarios.spec.md
```

---

## Documentation

For detailed user guides and documentation, see the **[docs/](docs/)** folder:
- [Getting Started](docs/getting-started.md)
- [Agents Reference](docs/agents.md)
- [Workflows Reference](docs/workflows.md)
- [Examples](docs/examples.md)

---

## Development Status

- [x] Agents: 1 agent (Validator) with sidecar memory
- [x] Workflows: 5 workflows (device-test, bmm-integration, log-analysis, device-status, first-time-setup)
- [ ] Tasks: 3 reusable tasks (specs complete, implementation pending)

See [TODO.md](TODO.md) for detailed status and roadmap.

---

## Author

Created by Angel via BMAD Module workflow

---

## License

[MIT](LICENSE)
