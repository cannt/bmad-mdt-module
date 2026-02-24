# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] - 2026-02-24

### Added

- Validator agent with sidecar memory for learning device patterns
- **device-test** workflow: Complete 8-step device validation journey (build, install, test, report)
- **bmm-integration** workflow: Bridge between BMM workflows and MDT testing
- **log-analysis** workflow: Deep logcat analysis with Android pattern recognition
- **device-status** workflow: Quick device connection and info check
- **first-time-setup** workflow: One-time configuration wizard
- Reusable task specs: generate-test-report, analyze-logs, detect-test-scenarios
- Full documentation: getting-started, agents, workflows, examples
- Module configuration via module.yaml with device_serial, app_package, test_mode options
