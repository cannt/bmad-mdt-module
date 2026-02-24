# Android Log Pattern Library

**Version:** 1.0
**Categories:** 6
**Purpose:** Curated regex patterns for logcat analysis. Updated by maintainers, not configurable per-run.

---

## ANR (Application Not Responding)

**Patterns:**
- `ANR in`
- `not responding`
- `Input dispatching timed out`
- `ActivityManager: ANR`
- `Broadcast of Intent`

**Severity:** CRITICAL

**Common Causes:**
- Long-running operation on main thread (>5 seconds)
- Deadlock between threads
- Broadcast receiver taking too long (>10 seconds)
- ContentProvider blocking the main thread
- Excessive I/O on the UI thread

**Fix Suggestions Template:**
1. Move long-running operations off the main thread using coroutines or WorkManager
2. Check for database queries or network calls on the main thread
3. Review broadcast receivers for slow processing
4. Use StrictMode to detect accidental disk/network access on main thread
5. Review: [Android ANR Guide](https://developer.android.com/topic/performance/vitals/anr)

---

## Crashes (Fatal Exceptions)

**Patterns:**
- `FATAL EXCEPTION`
- `java.lang.`
- `kotlin.`
- `Process: .* PID:`

**Severity:** CRITICAL

**Common Causes:**
- NullPointerException: Accessing null object reference
- IllegalStateException: Invalid activity/fragment lifecycle state
- ClassCastException: Type mismatch in cast operation
- IndexOutOfBoundsException: Array/list access out of range
- SecurityException: Missing required permission

**Fix Suggestions Template:**
1. Check stack trace for exact line number in your code
2. Verify object initialization before use
3. Add null checks or use Kotlin safe call operators (?. and ?:)
4. Review activity/fragment lifecycle state before UI operations
5. Review: [Android Exception Handling](https://developer.android.com/guide/components/activities/activity-lifecycle)

---

## Memory (Out of Memory / Excessive GC)

**Patterns:**
- `OutOfMemoryError`
- `GC_FOR_ALLOC`
- `Clamp target GC heap`
- `Low on memory`
- `Failed to allocate`
- `Could not allocate`

**Severity:**
- `OutOfMemoryError`, `Failed to allocate`, `Could not allocate` → CRITICAL
- `GC_FOR_ALLOC`, `Clamp target GC heap`, `Low on memory` → INFO

**Common Causes:**
- Bitmap/image loading without proper scaling or caching
- Memory leaks from unregistered listeners or retained references
- Large data structures held in memory unnecessarily
- Fragment/activity leaks from static references
- Excessive object allocation in tight loops

**Fix Suggestions Template:**
1. Profile memory usage with Android Studio Memory Profiler
2. Use image loading libraries (Coil, Glide) with proper caching and downsampling
3. Check for memory leaks with LeakCanary
4. Release resources in onDestroy/onStop lifecycle callbacks
5. Review: [Android Memory Management](https://developer.android.com/topic/performance/memory)

---

## Permissions (Security / Access Denied)

**Patterns:**
- `SecurityException`
- `Permission denied`
- `requires .* permission`
- `PERMISSION_DENIED`

**Severity:** WARNING

**Common Causes:**
- Runtime permission not requested before API call
- Permission declared in manifest but not granted by user
- Permission revoked by user in system settings
- Targeting higher SDK requiring runtime permission that was previously auto-granted
- Accessing protected content provider without proper permission

**Fix Suggestions Template:**
1. Check if permission is declared in AndroidManifest.xml
2. Request runtime permission before accessing protected API
3. Handle permission denial gracefully with fallback behavior
4. Verify targetSdkVersion requirements for the permission
5. Review: [Android Permissions Guide](https://developer.android.com/training/permissions/requesting)

---

## Network (Connection Failures)

**Patterns:**
- `UnknownHostException`
- `SocketTimeoutException`
- `ConnectException`
- `ConnectionRefused`
- `NetworkOnMainThreadException`

**Severity:**
- `NetworkOnMainThreadException` → CRITICAL
- `UnknownHostException`, `SocketTimeoutException`, `ConnectException`, `ConnectionRefused` → WARNING

**Common Causes:**
- No internet connectivity on device
- Server endpoint unreachable or misconfigured
- DNS resolution failure
- Network call on main thread (NetworkOnMainThreadException)
- Timeout due to slow server response or large payload

**Fix Suggestions Template:**
1. Verify device has active network connection before making requests
2. Check server endpoint URL and availability
3. Move all network operations off the main thread (use coroutines, Retrofit with suspend)
4. Add proper timeout configuration and retry logic
5. Review: [Android Network Operations](https://developer.android.com/develop/connectivity)

---

## Device (Hardware / Sensor Failures)

**Patterns:**
- `Camera error`
- `Camera service died`
- `SensorManager.*failed`
- `AudioFlinger died`
- `Unable to open camera`
- `Microphone.*failed`

**Severity:** WARNING

**Common Causes:**
- Camera in use by another app or process
- Hardware sensor not available on device
- Audio service crashed or resource exhausted
- Insufficient permissions for hardware access
- Device-specific hardware incompatibility

**Fix Suggestions Template:**
1. Check hardware availability with CameraManager or SensorManager before use
2. Handle CameraAccessException and provide user-friendly error message
3. Release camera/audio resources properly in lifecycle callbacks
4. Test on multiple devices for hardware compatibility
5. Review: [Android Camera Guide](https://developer.android.com/media/camera)
