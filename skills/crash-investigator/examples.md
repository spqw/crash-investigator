# Crash Investigation Examples

## Example 1: Swift Force Unwrap Crash (ARM)

### Input
```
Exception Type:  EXC_BREAKPOINT (SIGTRAP)
Exception Codes: 0x0000000000000001, 0x0000000102afb3d0
Termination Signal: Trace/BPT trap: 5
Termination Reason: Namespace SIGNAL, Code 0x5

Thread 0 Crashed:
0   MyCoolApp    0x0000000100a71a88 ViewController.viewDidLoad() (ViewController.swift:18)
1   UIKitCore    0x00000001c569e920 -[UIViewController _sendViewDidLoadWithAppearanceProxyObjectTaggingEnabled] + 100
```

### Analysis
- **Category**: Swift runtime error on ARM processor
- **Root cause**: Line 18 of ViewController.swift contains a force unwrap (`!`) or forced downcast (`as!`) that failed at runtime
- **Fix**: Replace `!` with `if let` optional binding, or `as!` with `as?` conditional downcast
- **Tool**: Set a Swift Error Breakpoint in Xcode to catch it in the debugger

---

## Example 2: Language Exception — IBOutlet Connection Failure

### Input
```
Exception Type:  EXC_CRASH (SIGABRT)
Exception Note:  EXC_CORPSE_NOTIFY

Application Specific Information:
*** Terminating app due to uncaught exception 'NSUnknownKeyException',
    reason: '[<MyCoolApp.MyViewController 0x105510d50> setValue:forUndefinedKey:]:
    this class is not key value coding-compliant for the key refreshButton.'

Last Exception Backtrace:
0   CoreFoundation    0x1bf596a48 __exceptionPreprocess + 220
1   libobjc.A.dylib   0x1bf2bdfa4 objc_exception_throw + 55
2   CoreFoundation    0x1bf49b0ec -[NSException raise] + 11
3   Foundation        0x1bf879170 -[NSObject setValue:forKey:] + 311
4   UIKitCore         0x1c2ffa0b4 -[UIViewController setValue:forKey:] + 99
5   UIKitCore         0x1c32c1234 -[UIRuntimeOutletConnection connect] + 123
```

### Analysis
- **Category**: Language exception (Objective-C NSUnknownKeyException)
- **Root cause**: Interface Builder file references an outlet named `refreshButton`, but the `MyViewController` class doesn't have an `@IBOutlet` property by that name
- **Fix**: Either add `@IBOutlet weak var refreshButton: UIButton!` to MyViewController, or remove the stale outlet connection in Interface Builder
- **Evidence**: Frame 5 (`UIRuntimeOutletConnection connect`) confirms this is an IB outlet connection issue

---

## Example 3: Watchdog Termination (0x8badf00d)

### Input
```
Exception Type:  EXC_CRASH (SIGKILL)
Termination Reason: Namespace SPRINGBOARD, Code 0x8badf00d
Termination Description: SPRINGBOARD,
    scene-create watchdog transgression: application<com.example.MyCoolApp>:667
    exhausted real (wall clock) time allowance of 19.97 seconds
    | WatchdogCPUStatistics: (
    |  "Elapsed total CPU time (seconds): 15.290 (user 15.290, system 0.000), 28% CPU",
    |  "Elapsed application CPU time (seconds): 0.367, 1% CPU"
    | )

Thread 0 name: Dispatch queue: com.apple.main-thread
Thread 0 Crashed:
0   libsystem_kernel.dylib    0x1c22f8670 semaphore_wait_trap + 8
1   libdispatch.dylib         0x1c2195890 _dispatch_sema4_wait + 24
2   CFNetwork                 0x1c57d9d34 CFURLConnectionSendSynchronousRequest + 388
3   CFNetwork                 0x1c5753988 +[NSURLConnection sendSynchronousRequest:returningResponse:error:] + 116
4   Foundation                0x1c287821c -[NSString initWithContentsOfURL:usedEncoding:error:] + 256
5   MyCoolApp                 0x1009d31e0 ViewController.loadData() (ViewController.swift:21)
```

### Analysis
- **Category**: Watchdog termination — app failed to render first frame within 20 seconds
- **Root cause**: `scene-create` watchdog = the app didn't complete launch in time. Line 21 of ViewController.swift calls `String(contentsOf:)` with a URL, which makes a **synchronous network request** on the main thread
- **CPU stats**: App used only 1% CPU (0.367s) — it was mostly idle, waiting for the network response
- **Fix**: Replace synchronous networking with `URLSession.shared.dataTask` or Swift concurrency `URLSession.shared.data(from:)`
- **Tool**: Profile with Time Profiler to find main thread blocking

---

## Example 4: Zombie Object Crash

### Input
```
Exception Type:  EXC_BAD_ACCESS (SIGSEGV)
Exception Subtype: KERN_INVALID_ADDRESS at 0x6000025a8fc0

Thread 0 Crashed:
0   libobjc.A.dylib    0x1a186d190 objc_msgSend + 16
1   Foundation         0x1a1f31238 __NSThreadPerformPerform + 232
2   CoreFoundation     0x1a1ac67e0 __CFRUNLOOP_IS_CALLING_OUT_TO_A_SOURCE0_PERFORM_FUNCTION__ + 24
```

### Analysis
- **Category**: Zombie object (use-after-free)
- **Root cause**: `objc_msgSend` at frame 0 with EXC_BAD_ACCESS = a message was sent to a deallocated object. The Objective-C runtime tried to look up the method in the object's class, but the memory was already freed
- **Fix**: Use Xcode's Zombies instrument (Product > Scheme > Edit Scheme > Diagnostics > Zombie Objects) to identify which object was deallocated too early
- **Prevention**: Review object ownership — ensure strong references keep objects alive for their entire needed lifetime. Check for `unowned` references that should be `weak`

---

## Example 5: Jetsam Event Report

### Input
```json
{
  "memoryStatus": { "pageSize": 16384 },
  "largestProcess": "MyCoolApp",
  "processes": [
    {
      "name": "MyCoolApp",
      "rpages": 92802,
      "reason": "per-process-limit",
      "states": ["frontmost"],
      "lifetimeMax": 92802
    }
  ]
}
```

### Analysis
- **Category**: Jetsam termination due to high memory use
- **Memory**: 92,802 pages x 16,384 bytes/page = 1,520,467,968 bytes (~1.52 GB)
- **Reason**: `per-process-limit` — the app exceeded the per-process memory limit
- **Fix**: Profile memory with Xcode's Memory Graph Debugger and Instruments Allocations tool. Look for image caching, large data buffers, or leaked objects
- **If this is an extension**: Extensions have much lower memory limits. Avoid SpriteKit, MKMapView. Use MKMapSnapshotter for maps.
