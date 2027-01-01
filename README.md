<div align="center">

<img src="windows/tzbar-widget-taskbar.png" alt="tzbar running in the Windows taskbar next to TrafficMonitor" width="100%" />

<br />

<h1><strong>tzbar</strong></h1>

<h3><strong>A minimal, TrafficMonitor-style multi-timezone widget for the Windows taskbar.</strong></h3>
<p>
  Two-line live clock, date, and hour difference right beside the system tray — cycle zones with <kbd>Left-click</kbd> or configure with <kbd>Right-click</kbd>.<br />
  Written in <strong>100% Blood</strong> (<code>0.0.28</code>): zero C source files, no Electron, no background services.
</p>

<br />

<table>
  <tr>
    <td align="center" width="25%">
      <h2><strong>~0.2 MB</strong></h2>
      <p>idle memory<br />footprint in<br />Task Manager</p>
      <sub>TrafficMonitor:<br />2.8 MB</sub>
    </td>
    <td align="center" width="25%">
      <h2><strong>38</strong></h2>
      <p>standard UTC<br />offsets from<br />−12:00 to +14:00</p>
      <sub>incl. :30 & :45 zones<br />in 4 regional menus</sub>
    </td>
    <td align="center" width="25%">
      <h2><strong>Auto DST</strong></h2>
      <p>built-in US,<br />EU & Australia<br />DST rules</p>
      <sub>pure Blood <code>std.time</code><br />zero tzdata files</sub>
    </td>
    <td align="center" width="25%">
      <h2><strong>0% CPU</strong></h2>
      <p>single standalone<br /><code>.exe</code> with zero<br />network calls</p>
      <sub>500 ms or 1000 ms<br />refresh rate</sub>
    </td>
  </tr>
</table>

<br />

<p>
  <a href="https://github.com/sitzetzu/tzBar/releases/latest">
    <img src="https://img.shields.io/github/v/release/sitzetzu/tzBar?label=download&color=ff6b2b&style=flat-square" alt="Latest Release" />
  </a>
  <a href="https://github.com/sitzetzu/tzBar/releases">
    <img src="https://img.shields.io/github/downloads/sitzetzu/tzBar/total?label=downloads&color=555555&style=flat-square" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows%2011%20%2F%2010-x64-333333?style=flat-square" alt="Windows 11 / 10" />
  <br />
  <img src="https://img.shields.io/badge/Blood-0.0.28-8b0000?style=flat-square" alt="Blood 0.0.28" />
  <img src="https://img.shields.io/badge/network-100%25%20offline-555555?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/license-MIT-555555?style=flat-square" alt="License MIT" />
</p>

<br />

<p>
  <a href="https://github.com/sitzetzu/tzBar/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD%20FOR%20WINDOWS-ff6b2b?style=for-the-badge" alt="Download for Windows" height="36" />
  </a>
</p>

<p>
  <a href="https://github.com/sitzetzu/tzBar">
    <img src="https://img.shields.io/badge/GitHub-Repository-24292e?style=flat-square&logo=github" alt="GitHub" />
  </a>
  <a href="https://github.com/sitzetzu/tzBar/issues">
    <img src="https://img.shields.io/badge/Report-Issue-d93f0b?style=flat-square&logo=github" alt="Report Issue" />
  </a>
</p>

<p><sub><strong>Version:</strong> <code>1.0.3</code> · <strong>Vibe Coded by:</strong> Sitzetzu · <strong>Blood Language</strong> (Blood <code>0.0.28</code>)</sub></p>

</div>

---

## Why tzbar?

- **Ultra-lightweight & standalone:** Uses **~0.2 MB idle (0.2–0.7 MB active)** in Task Manager (vs. ~2.8 MB for TrafficMonitor) with a single executable and zero helper processes or network calls.
- **TrafficMonitor-aware docking:** Automatically anchors to the left of TrafficMonitor (when running) or directly left of the Windows system tray chevron (`^`), vertically aligned to the taskbar.
- **Seamless ClearType look & full clickability:** Samples the exact taskbar pixel color beside the widget (with sleep/wake luminance guards) so `Segoe UI` 9pt ClearType text blends cleanly with the taskbar while keeping the entire widget rectangle reliably clickable.
- **All 38 standard UTC offsets:** Includes every offset from `UTC-12:00` to `UTC+14:00` (including `:30` and `:45` zones), organized into 4 regional submenus.
- **Automatic DST switching:** Built-in US, EU, and Australia DST rules in pure Blood using `std.time` (zero external tzdata files).
- **Saved settings & reliable auto-start:** Persists all preferences in `HKCU\Software\tzbar` and includes a **Start with Windows** toggle (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, no admin rights needed) that quotes paths with spaces, waits for `Shell_TrayWnd` on login, and automatically verifies/updates the stored path on every startup.
- **Defaults:** `MNL` (UTC+8) on top, `CA` (California, UTC-8 with auto DST) on bottom, 12-hour format.

<div align="center">
  <img src="windows/tzbar-widget-processes.png" alt="Task Manager showing tzbar-widget at 0.2 MB memory and 0% CPU" width="85%" />
  <br />
  <sub><code>tzbar-widget.exe</code> running at <strong>0% CPU</strong> and <strong>0.2 MB</strong> memory alongside Traffic Monitor (2.8 MB).</sub>
</div>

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

> **Tip:** Keep the executable named `tzbar-widget.exe` and put the version number in the folder name (for example, `tzbar-v1.0.3\tzbar-widget.exe`) so Windows **Start with Windows** stays cleanly linked across updates.

To stop the widget, right-click it and choose **Exit**, or press **Esc** while focused.

### Optional: Start Automatically with Windows

- **Built-in (recommended):** Right-click the widget and check **Start with Windows**. `tzbar` saves the quoted path to `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and automatically checks/updates it on every launch.
- **Manual:** Press `Win + R`, type `shell:startup`, press Enter, and place a shortcut to `tzbar-widget.exe` inside that folder.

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
blood run -- --version       # prints tzbar 1.0.3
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
│   ├── win32_taskbar.blood    # Standalone Win32 taskbar overlay widget (100% Blood)
│   ├── tzbar-widget-taskbar.png
│   └── tzbar-widget-processes.png
├── CHANGELOG.md
├── LICENSE                    # MIT
└── README.md
```

## Resource Usage & Privacy

`tzbar-widget.exe` loads only standard Windows OS DLLs (`user32.dll`, `gdi32.dll`, `kernel32.dll`, `advapi32.dll`) directly in-process:

- **Memory:** ~0.2 MB idle, 0.2–0.7 MB during redraws/menu (re-trimmed after startup, context menu close, and minute rollovers)
- **CPU:** ~0%–0.3% idle (selectable refresh rate: **500 ms default** or **1000 ms**)
- **Network:** None (100% offline)
- **Processes / Services:** Single standalone `.exe` (no child processes or Windows services)

## Troubleshooting

- **`blood` or `clang` is not recognized:** Close and reopen PowerShell after installing, and verify `%LOCALAPPDATA%\Programs\Blood\bin` and `C:\Program Files\LLVM\bin` are in your user `PATH`.
- **`ffi.symbols does not admit C symbol ...`:** Ensure both `windows/package.blood` and `windows/win32_taskbar.blood` are updated together.
- **Widget sits behind the taskbar after clicking blank taskbar space:** `tzbar` sets `Shell_TrayWnd` as the popup owner and re-asserts `HWND_TOPMOST` on timer ticks; make sure you are running `v1.0.3`.
- **Start with Windows didn't launch after moving/renaming:** Keep the binary named `tzbar-widget.exe`, launch it once from its new folder (so `sync_autostart_path()` updates the `Run` key), or toggle **Start with Windows** off and back on.
- **Rebuilding while running:** Close the running `tzbar-widget.exe` (right-click → **Exit** or Task Manager) before running `blood build` so the output binary isn't locked.

## License

MIT — see [LICENSE](LICENSE).
