# tzbar

A minimal, TrafficMonitor-style two-line multiple timezone widget for the **Windows 11/10 taskbar**, written in **100% Blood** (zero C source files, no WebView2, no Electron, no background services).

**Version:** `1.0.3` · **Vibe Coded by: Sitzetzu** · **Blood Language** (Blood `0.0.28`)

## Why tzbar?

- **Ultra-lightweight & standalone:** Uses **~0.2 MB idle (0.2–0.7 MB active)** in Task Manager (vs. ~2.8 MB for TrafficMonitor and ~44+ MB for WebView2-based widgets) with a single executable and zero helper processes or network calls.
- **TrafficMonitor-aware docking:** Automatically anchors to the left of TrafficMonitor (when running) or directly left of the Windows system tray chevron (`^`), vertically aligned to the taskbar.
- **Seamless ClearType look & full clickability:** Samples the exact taskbar pixel color beside the widget so `Segoe UI` 9pt ClearType text blends cleanly with the taskbar while keeping the entire widget rectangle reliably clickable.
- **All 38 standard UTC offsets:** Includes every offset from `UTC-12:00` to `UTC+14:00` (including `:30` and `:45` zones), organized into 4 regional submenus.
- **Automatic DST switching:** Built-in US, EU, and Australia DST rules in pure Blood using `std.time` (zero external tzdata files).
- **Saved settings & auto-start:** Persists all preferences in `HKCU\Software\tzbar` and includes a **Start with Windows** toggle (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, no admin rights needed).
- **Defaults:** `MNL` (UTC+8) on top, `CA` (California, UTC-8 with auto DST) on bottom, 12-hour format.

## Controls

| Action | Behavior |
|---|---|
| **Left-click** | Cycle bottom timezone |
| **Right-click** | Open menu (`tzbar v1.0.3`, Top/Bottom timezones, 24-hour format, Bold labels, Bold time, Show date, Show hour diff, Dark taskbar theme, Refresh rate: 500 ms / 1000 ms, Start with Windows, About..., Exit) |
| **Middle-click** | Toggle light / dark taskbar theme |
| **Esc** | Close widget |

## Requirements (Windows Build)

1. **Blood `0.0.28+`**
   ```powershell
   Invoke-WebRequest -Uri "https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1" -OutFile "$env:TEMP\install-blood.ps1"
   pwsh -File "$env:TEMP\install-blood.ps1"   # or: powershell -File "$env:TEMP\install-blood.ps1"
   ```
   Close and reopen PowerShell, then verify with `blood --version`.

2. **LLVM 16+ (`clang.exe` and `lld-link.exe`)**
   ```powershell
   winget install LLVM.LLVM
   ```
   If `clang --version` is not recognized after reopening PowerShell, add `C:\Program Files\LLVM\bin` to your user `PATH`:
   ```powershell
   $llvm = "C:\Program Files\LLVM\bin"
   $userPath = [Environment]::GetEnvironmentVariable("Path", "User")
   if ($userPath -notlike "*$llvm*") {
       [Environment]::SetEnvironmentVariable("Path", "$userPath;$llvm", "User")
   }
   ```

3. **MSVC C++ Build Tools & Windows SDK** (standard Visual Studio Build Tools with C++ workload).

## Build & Run (Windows Taskbar Widget)

```powershell
cd windows
blood build --release -o tzbar-widget.exe
.\tzbar-widget.exe
```

> **Tip:** Keep the executable named `tzbar-widget.exe` and put the version number in the folder name (for example, `tzbar-v1.0.3\tzbar-widget.exe`) so Windows **Start with Windows** stays linked properly.


To stop the widget, right-click it and choose **Exit**, or press **Esc** while focused.

### Optional: Start Automatically with Windows

1. Press `Win + R`, type `shell:startup`, and press Enter.
2. Create a shortcut to `tzbar-widget.exe` inside that Startup folder.

## CLI Preview & Tests (Linux / macOS / Windows)

The root package contains the pure-Blood timezone engine, DST calculator, CLI preview, and unit tests:

```sh
blood check
blood test
blood lint
blood run                    # prints 2-line MNL / UTC preview
blood run -- --list          # lists all preset pairs
blood run -- --pair 1 --24h  # pick a pair index, 24-hour format
blood run -- --seconds       # include seconds
blood run -- --version       # prints tzbar 1.0.0
```

## Project Structure

```text
tzbar/
├── package.blood              # Core CLI & test package manifest (v1.0.3)
├── main.blood                 # Terminal preview entry point
├── tz.blood                   # Pure-Blood timezone, DST, and 2-line formatter
├── tz_tests.blood             # Unit tests for DST, rollovers, and 12h/24h formatting
├── windows/
│   ├── package.blood          # Windows GUI FFI manifest (user32, gdi32, kernel32, advapi32)
│   └── win32_taskbar.blood    # Standalone Win32 taskbar overlay widget (100% Blood)
├── CHANGELOG.md
├── LICENSE                    # MIT
└── README.md
```

## Resource Usage & Privacy

`tzbar-widget.exe` loads only standard Windows OS DLLs (`user32.dll`, `gdi32.dll`, `kernel32.dll`) directly in-process:

- **Memory:** ~0.2 MB idle, 0.2–0.7 MB during redraws/menu (re-trimmed after startup, context menu close, and minute rollovers)
- **CPU:** ~0%–0.3% idle (selectable refresh rate: **500 ms default** or **1000 ms**)
- **Network:** None (100% offline)
- **Processes / Services:** Single standalone `.exe` (no child processes or Windows services)

## Troubleshooting

- **`blood` or `clang` is not recognized:** Close and reopen PowerShell after installing, and verify `%LOCALAPPDATA%\Programs\Blood\bin` and `C:\Program Files\LLVM\bin` are in your user `PATH`.
- **`ffi.symbols does not admit C symbol ...`:** Ensure both `windows/package.blood` and `windows/win32_taskbar.blood` are updated together.
- **Widget sits behind the taskbar after clicking blank taskbar space:** `tzbar` sets `Shell_TrayWnd` as the popup owner and re-asserts `HWND_TOPMOST` every second; make sure you are running `v1.0.3`.
- **Rebuilding while running:** Close the running `tzbar-widget.exe` (right-click → **Exit** or Task Manager) before running `blood build` so the output binary isn't locked.

## License

MIT — see [LICENSE](LICENSE).
