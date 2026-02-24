# Feature-Specific Metrics Baselines

## Metric Extraction by Pattern

| Detected Pattern | Metric | Source | Baseline |
|---|---|---|---|
| `audio_recording_pattern` | Audio latency (ms) | logcat AudioTrack/AudioRecord timestamps | 40-60ms |
| `camera_capture_pattern` | Capture time (ms) | logcat Camera timestamps | 200-500ms |
| `location_pattern` | Fix time (ms) | logcat LocationManager timestamps | 1000-5000ms |
| `ui_interaction_pattern` | Frame render time (ms) | logcat Choreographer timestamps | <16ms (60fps) |

## Extraction Method

Search `filtered_log_lines[]` for metric-specific log patterns matching `detected_patterns[]` from step 2 and extract values.

## Default Thresholds

- Memory usage: Flag if > 150MB total PSS
- Battery drain: Flag if > 2% for a short test cycle
- Regression threshold: Flag any metric exceeding baseline by >20%
