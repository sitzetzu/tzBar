# Changelog

All notable changes to **tzbar** are documented in this file.

## [1.0.3] - 2027-01-01

### Added
- Automatic **Start with Windows** path verification on startup: compares the stored `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` entry against the current quoted executable path (`GetModuleFileNameA`) and updates it automatically if the folder or binary was moved or upgraded.

## [1.0.2] - 2027-01-01

### Fixed
- Quoted the executable path written to `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` so **Start with Windows** works reliably even when paths contain spaces.
- Waited up to 30 seconds for `Shell_TrayWnd` (`explorer.exe`) on Windows login before creating the owned popup window and docking beside TrafficMonitor.

### Changed
- Adopted folder-based semantic versioning (`tzbar-v1.0.2\tzbar-widget.exe`) while keeping the executable filename stable (`tzbar-widget.exe`).

## [1.0.1] - 2027-01-01

### Fixed
- Prevented dark blue/black background after waking from sleep by adding a luminance sanity check in `sample_taskbar_bg`, handling `WM_POWERBROADCAST`, and re-verifying the taskbar color on timer ticks.

## [1.0.0] - 2026-12-31

### Added
- Standalone Windows 11/10 taskbar overlay widget (`windows/win32_taskbar.blood`) written in 100% Blood with zero C source files.
- Pure-Blood timezone engine, DST calculator (US, EU, Australia), CLI preview, and unit tests (`tz.blood`, `tz_tests.blood`, `main.blood`).
- All **38 standard UTC offsets** (`UTC-12:00` through `UTC+14:00`, including `:30` and `:45` offsets) in the right-click menu, grouped into 4 regional submenus.
- Defaults set to **MNL** (`UTC+8`) on top and **CA** (California, `UTC-8` with automatic US DST) on bottom in 12-hour format.
- Right-click context menu with version header (`tzbar v1.0.0`), independent **Top timezone** / **Bottom timezone** pickers, **24-hour format**, **Bold labels**, **Bold time**, **Show date**, **Show hour diff**, **Dark taskbar theme**, and **Exit**.
- Automatic taskbar docking to the left of TrafficMonitor (when present) or `TrayNotifyWnd`, vertically centered on the taskbar.
- Automatic settings persistence in `HKCU\Software\tzbar` (top/bottom timezones, 12h/24h, bold labels/time, show date/diff, dark theme, refresh rate).
- **Start with Windows** toggle in the right-click menu (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).
- **About...** dialog (`Vibe Coded by: Sitzetzu`, `Built with Blood Language.`).
- `--version` / `-v` flag in the CLI preview.

### Fixed
- Resolved `DefWindowProcA` dynamically via `GetProcAddress` so `RegisterClassExA` and `CreateWindowExA` succeed under `/SUBSYSTEM:WINDOWS`, with `MessageBoxA` error reporting using `GetLastError`.
- Fixed widget hiding behind the taskbar when clicking blank taskbar space by setting `Shell_TrayWnd` as the `WS_POPUP` owner and re-asserting `HWND_TOPMOST` on timer ticks.
- Fixed jagged font rendering and intermittent click-through misses by replacing `LWA_COLORKEY` with sampled taskbar background color (`GetPixel`) and `CLEARTYPE_QUALITY` `Segoe UI` 9pt rendering.

### Performance
- Scoped `std.mem.Arena` inside `draw_line`, reused GDI font and background brushes, repainted only on minute rollovers or user interaction, and trimmed idle working-set pages via `SetProcessWorkingSetSize` (~23 MB down to ~0.6 MB resident).
- Selectable refresh rate submenu (**500 ms default** / **1000 ms**) in the right-click menu to balance responsiveness and idle CPU wake-ups.
