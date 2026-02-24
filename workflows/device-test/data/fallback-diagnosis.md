# Fallback Diagnosis Table

When no sidecar match exists, use this prescribed fallback analysis.

## Exception Category Mapping

| Exception Type | Root Cause | Guidance |
|---|---|---|
| `NullPointerException` | Null reference | Check object initialization and lifecycle |
| `IllegalStateException` | Invalid state | Check component lifecycle and threading |
| `SecurityException` | Permission not granted | Check runtime permission handling |
| `IOException` | I/O failure | Check file/network access and error handling |
| `OutOfMemoryError` | Memory exhaustion | Check for leaks and large allocations |
| `ANR` | Application Not Responding | Check main thread blocking |
| Other | Unrecognized exception | Review stack trace |

## Log Context Extraction

For each unmatched failure, extract from `filtered_log_lines[]`:
- 3 lines before and after the crash
- Any permission denial messages
- Any resource exhaustion warnings

## Fallback Values

- Set `diagnosis_source = "fallback_analysis"`
- Set `fix_confidence = "N/A (no historical data)"`
