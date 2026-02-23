# crash-investigator

A Claude Code skill for investigating iOS, macOS, watchOS, tvOS, and visionOS crash reports.

Built on Apple's official crash report documentation. Provides systematic crash analysis with a decision tree for exception types, field-by-field crash report interpretation, and actionable fix guidance.

## Install

### Via `npx skills` (recommended)

```bash
# Install globally (available in all projects)
npx skills add spqw/crash-investigator -g

# Install for current project only
npx skills add spqw/crash-investigator
```

### Manual install

```bash
# Global
git clone https://github.com/spqw/crash-investigator.git ~/.claude/skills/crash-investigator

# Project-level
git clone https://github.com/spqw/crash-investigator.git .claude/skills/crash-investigator
```

## Usage

In Claude Code, use the slash command:

```
/crash-investigator <paste crash report or path to .crash/.ips file>
```

Or just paste a crash report into your conversation — the skill auto-activates when it detects crash report patterns like `Exception Type:`, `EXC_BAD_ACCESS`, `SIGABRT`, etc.

## What It Analyzes

- **Crash reports** (.crash files, pasted text)
- **JSON crash reports** (.ips files, iOS 15+ / macOS 12+)
- **Jetsam event reports** (memory pressure terminations)
- **Exception messages** (Xcode console output)
- **Crash descriptions** (user-described symptoms)

## Crash Types Covered

| Exception | Cause |
|---|---|
| `EXC_BREAKPOINT (SIGTRAP)` | Swift runtime error (force unwrap, forced downcast) |
| `EXC_BAD_INSTRUCTION (SIGILL)` | Swift runtime error on Intel/Simulator |
| `EXC_CRASH (SIGABRT)` | Language exception (ObjC/C++) |
| `EXC_CRASH (SIGKILL)` + `0x8badf00d` | Watchdog termination (blocked main thread) |
| `EXC_BAD_ACCESS (SIGSEGV)` | Memory access issue, zombie object, NULL dereference |
| `EXC_BAD_ACCESS (SIGBUS)` | Bus error, pointer authentication failure |
| `EXC_CRASH (SIGABRT)` + `DYLD` | Missing framework |
| `EXC_ARITHMETIC` | Division by zero |
| `EXC_GUARD` | Guarded resource violation |
| `EXC_RESOURCE` | Resource limit exceeded |
| Jetsam report | High memory use termination |

## Sources

All crash investigation knowledge is sourced from Apple's official documentation:

- [Analyzing a Crash Report](https://developer.apple.com/documentation/xcode/analyzing-a-crash-report)
- [Examining the Fields in a Crash Report](https://developer.apple.com/documentation/xcode/examining-the-fields-in-a-crash-report)
- [Understanding the Exception Types in a Crash Report](https://developer.apple.com/documentation/xcode/understanding-the-exception-types-in-a-crash-report)
- [Identifying the Cause of Common Crashes](https://developer.apple.com/documentation/xcode/identifying-the-cause-of-common-crashes)
- [Addressing Crashes from Swift Runtime Errors](https://developer.apple.com/documentation/xcode/addressing-crashes-from-swift-runtime-errors)
- [Addressing Language Exception Crashes](https://developer.apple.com/documentation/xcode/addressing-language-exception-crashes)
- [Reading an Exception Message](https://developer.apple.com/documentation/xcode/reading-an-exception-message)
- [Addressing Watchdog Terminations](https://developer.apple.com/documentation/xcode/addressing-watchdog-terminations)
- [Investigating Crashes for Zombie Objects](https://developer.apple.com/documentation/xcode/investigating-crashes-for-zombie-objects)
- [Investigating Memory Access Crashes](https://developer.apple.com/documentation/xcode/investigating-memory-access-crashes)
- [Addressing Missing Framework Crashes](https://developer.apple.com/documentation/xcode/addressing-missing-framework-crashes)
- [Interpreting the JSON Format of a Crash Report](https://developer.apple.com/documentation/xcode/interpreting-the-json-format-of-a-crash-report)
- [Identifying High-Memory Use with Jetsam Event Reports](https://developer.apple.com/documentation/xcode/identifying-high-memory-use-with-jetsam-event-reports)

## License

MIT
