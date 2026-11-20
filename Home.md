# QuadClicker Wiki

**A fast, native, open-source auto-clicker for Windows, macOS, and Linux.**

QuadClicker is three separate native apps — WPF/C# on Windows, SwiftUI/Swift on macOS, Qt6/C++ on Linux — sharing a common design, CLI interface, and settings format. No cross-platform frameworks, ever.

---

## Platform status (as of v0.1.1)

| Platform | Status |
|---|---|
| **Windows** | Shipped — v0.1.1 self-contained EXE, all features working |
| **macOS** | Code-complete; compiles and passes its unit tests in CI. **Never run on a real Mac**; no binary released |
| **Linux** | Build verified on Ubuntu 24.04 (Qt 6.4.2, GCC 13.3); no package published yet |

---

## Wiki pages

- [[Installation]] — Download, run, package manager status, SmartScreen note
- [[Usage]] — GUI walkthrough: click rate, buttons, location, stop conditions, hotkeys, tray
- [[CLI-Reference]] — Every flag, accepted values, exit codes, examples
- [[Click-Rate-Formats]] — The full list of accepted rate strings for `--rate`
- [[Hotkeys-and-Platform-Notes]] — Hotkey setup, Wayland caveat, macOS Accessibility permission
- [[Building-from-Source]] — Build instructions for all three platforms
- [[Troubleshooting]] — SmartScreen, Accessibility permission, X11/Wayland issues, picker failures

---

## Quick start

**Windows:** Download `QuadClicker.exe` from [Releases](https://github.com/Quadstronaut/QuadClicker/releases/latest) and run it. No installer, no .NET required. Windows SmartScreen will warn on first launch — see [[Troubleshooting]].

**CLI (Windows):**

```
quadclicker --rate 10/s
quadclicker --rate 100ms --stop-after-clicks 200 --location 500,300
```

**Source:** [github.com/Quadstronaut/QuadClicker](https://github.com/Quadstronaut/QuadClicker) · MIT license
