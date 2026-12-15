---
layout: default
title: "DxTools — free DisplayFusion alternative for Windows 11"
lang: en
description: "DxTools is a free open-source Windows 11 utility: monitor and window profiles, taskbars on secondary monitors, title-bar buttons, hotkeys, wallpapers, triggers and scripts."
image: /dxtool/content/social-card.jpg
translations:
  - lang: ru
    url: /dxtool/
  - lang: en
    url: /dxtool/en/
  - lang: x-default
    url: /dxtool/
schema:
  - "@context": "https://schema.org"
    "@type": "SoftwareApplication"
    name: "DxTools"
    applicationCategory: "UtilitiesApplication"
    operatingSystem: "Windows 11 22H2+ x64"
    inLanguage: "en"
    description: "Free open-source DisplayFusion alternative for Windows 11: monitor and window position profiles, taskbars on secondary monitors, title-bar buttons, hotkeys, wallpapers, screensaver, triggers and C# scripts."
    url: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dxtool/en/"
    downloadUrl: "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest"
    license: "https://www.gnu.org/licenses/old-licenses/gpl-2.0.html"
    isAccessibleForFree: true
    screenshot: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dxtool/content/settings-monitors-ru.png"
    image: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dxtool/content/social-card.jpg"
    featureList:
      - "Monitor profiles with confirmation and automatic rollback"
      - "Taskbars on secondary monitors"
      - "Window position profiles and moving windows between monitors"
      - "Title-bar buttons to move to the next monitor and toggle always-on-top"
      - "Hotkeys with multi-step chains and per-application binding"
      - "Per-monitor wallpapers, slideshow and DxTools.scr screensaver"
      - "Triggers and C# scripts"
      - "Monitor splits up to 3×3"
    offers:
      "@type": "Offer"
      price: "0"
      priceCurrency: "USD"
    sameAs:
      - "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools"
  - "@context": "https://schema.org"
    "@type": "FAQPage"
    mainEntity:
      - "@type": "Question"
        name: "Is DxTools really free?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Yes. The Community build is distributed under GNU GPL v2 and may be used for any purpose, including commercial use. Pro Support is a support services contract, not a paid software license."
      - "@type": "Question"
        name: "How is DxTools different from DisplayFusion?"
        acceptedAnswer:
          "@type": "Answer"
          text: "DxTools reproduces the key multi-monitor capabilities of DisplayFusion for Windows 11 and is distributed free of charge with open source code under GPLv2. DisplayFusion is a commercial product with a longer development history."
      - "@type": "Question"
        name: "Why does Windows show a SmartScreen warning?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Releases are published unsigned because code signing is currently suspended. Verify the download using the DxTools-<version>-x64.msi.sha256 file from GitHub Releases."
      - "@type": "Question"
        name: "Do I need to install .NET separately?"
        acceptedAnswer:
          "@type": "Answer"
          text: "No. The MSI installer contains a self-contained application build, so the .NET 10 runtime does not need to be installed separately."
      - "@type": "Question"
        name: "Is there an ARM64 build?"
        acceptedAnswer:
          "@type": "Answer"
          text: "The source code has an ARM64 cross-build, but the current public release ships only the x64 MSI; ARM64 runtime testing is deferred."
      - "@type": "Question"
        name: "Do title-bar buttons work for elevated windows?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Only with a signed DxTools.Helper.exe using UIAccess. Code signing is currently suspended, so public builds run in normal mode without UIAccess."
---

[All products](../../) | [Русский](../) | **English**

# DxTools

[![Download latest DxTools release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest)
[![license: GPL-2.0-only](https://img.shields.io/badge/license-GPL--2.0--only-blue?style=flat&logo=gnu)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/LICENSE)
[![platform: Windows 11 22H2+ x64](https://img.shields.io/badge/platform-Windows%2011%2022H2%2B%20x64-0078D4?style=flat)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools#readme)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat&logo=dotnet)](https://dotnet.microsoft.com/)

<p align="center">
  <img src="../content/DxTools.png" alt="DxTools" width="128" height="128">
</p>

**DxTools** is a free open-source Windows 11 utility that brings multi-monitor
desktop features back: monitor and window profiles, taskbars on secondary
monitors, window management, wallpapers, hotkeys, triggers and scripts. An open
alternative to DisplayFusion under the GNU GPL v2 license.

<p align="center">
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20x64%20MSI-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Download DxTools for Windows x64"></a>
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools"><img src="https://img.shields.io/badge/GitHub-DxTools-181717?style=for-the-badge&logo=github&logoColor=white" alt="DxTools on GitHub"></a>
</p>

<p align="center">
  <img src="../content/settings-monitors-ru.png" alt="DxTools Monitors tab with current configuration, splits and monitor profiles" width="1226" height="953" loading="eager" fetchpriority="high">
</p>

[Open full-size screenshot](../content/settings-monitors-ru.png)

| | |
|---|---|
| **Product** | DxTools |
| **Latest release** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest) |
| **Platform** | Windows 11 22H2+ x64 |
| **Stack** | .NET 10, WPF, C++ (`DxTools.Native.dll`) |
| **License** | GNU GPL v2 (`GPL-2.0-only`) |
| **Repository** | [DxTools](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools) |
| **Support** | Community (GitHub Issues/Discussions), Pro Support (annual subscription) |

## Quick start in one minute

1. Download `DxTools-<version>-x64.msi` from the [latest release](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest).
2. Run the installer and accept the GNU GPL v2 license.
3. Confirm the UAC prompt: the installer is per-machine and installs to
   `Program Files\DxTools` for all users.
4. Launch DxTools from the Start menu. The app runs in the system tray;
   double-click the tray icon to open settings.

Silent install:

```powershell
msiexec /i DxTools-<version>-x64.msi /qn /l*v install.log
```

Uninstall from Settings → Apps → Installed apps → DxTools. User settings in
`%AppData%\DxTools` are preserved on uninstall.

## Download

[![Latest DxTools release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest)

The badge always opens the latest published GitHub Release. Each release
contains:

| Platform | Asset | Purpose |
|---|---|---|
| Windows x64 | `DxTools-<version>-x64.msi` | Per-machine MSI installer with a GPLv2 license dialog |
| Windows x64 | `DxTools-<version>-x64.msi.sha256` | SHA-256 checksum to verify the download |

Verify the checksum in PowerShell:

```powershell
Get-FileHash .\DxTools-<version>-x64.msi -Algorithm SHA256
```

> **Code signing.** Code signing is currently suspended, so builds are published
> unsigned and Windows SmartScreen may warn about an unknown publisher. Verify
> the download using the `.sha256` file from the release. The UIAccess helper
> (`DxTools.Helper.exe`) is enabled only with a valid signature, so unsigned
> builds run in normal mode.

## Features

### Monitors, windows and desktops

- monitor profiles: save the current configuration, apply with confirmation and
  automatic rollback on cancel or timeout, auto-apply when the same monitor set
  is connected;
- monitor splits: grid up to 3×3, snap windows to the first four cells with
  `Ctrl+Alt+1..4`, and optional overlay taskbars for each split cell;
- window position profiles: save, apply and delete;
- move the active window between monitors with DPI and always-on-top awareness;
- caption-style buttons in the active window title bar: move to the next monitor
  and toggle always-on-top, active-state highlight, and per-mode position memory
  for normal, maximized and fullscreen modes;
- configurable hotkeys through a low-level keyboard hook, including `Win`
  combinations, chains of up to four steps, per-application binding and a capture
  dialog;
- hotkeys for navigating virtual desktops and moving windows between them;
- desktop icon position profiles;
- default audio device switching.

### Taskbars and system tray

- taskbar on every secondary monitor: AppBar, grouping windows by application,
  icon buttons, activate and minimize, clock, pinned applications, auto-hide and
  hiding in fullscreen apps;
- DWM live window preview on taskbar button hover;
- replacement of the Windows taskbar on secondary monitors, restoring the
  original taskbar when DxTools exits;
- system tray mirror in a taskbar popup with live updates and icon context menus
  on right-click;
- taskbar button context menus: move a window to any monitor, return it to the
  current monitor, choose a window in a group;
- DxTools commands on `Ctrl+right-click` over buttons of the Windows primary
  taskbar.

### Wallpapers, screensaver and automation

- per-monitor wallpapers: composite canvas with Fill, Fit, Stretch, Center and
  Tile modes;
- wallpaper slideshow from a folder with a configurable interval;
- multi-monitor `DxTools.scr` screensaver with images and video from the
  slideshow folder, including preview in lock screen settings;
- triggers: startup, display change, window or process creation → apply a
  profile, wallpapers, launch a program or run a C# script;
- Explorer context menu: open settings, apply wallpapers, and set the selected
  image as the wallpaper of the monitor under the cursor;
- command line: apply display, window and wallpaper profiles, plus `--safe-mode`,
  `--exit`, `--autostart`, `--show`, `--wallpaper`, `--monitor` and other
  options.

### Application

- system tray app, settings window and a single application instance;
- autostart at sign-in and start minimized;
- Russian and English UI, light, dark and system themes;
- export and import of a settings and profiles backup with rollback of original
  files on import failure;
- JSON settings with atomic writes and recovery from corruption;
- file logs, crash handler and safe mode (`--safe-mode`);
- native `DxTools.Native.dll` library with C ABI v6, DisplayConfig, low-level
  hook and handshake.

## Use cases

- **Second and third monitor.** DxTools creates a taskbar on every non-primary
  screen with pinned applications, live window previews, clock, auto-hide and a
  system tray mirror.
- **Mixed DPI and resolutions.** A monitor profile saves the current layout and
  auto-applies when the same monitor set is connected. Manual apply asks for
  confirmation and restores the previous configuration on cancel or timeout.
- **Fast window management.** Title-bar buttons, `Ctrl+Alt+arrows`, monitor
  splits up to 3×3 with `Ctrl+Alt+1..4`, and virtual desktop hotkeys.
- **Custom wallpapers and screensaver.** One image per monitor, folder
  slideshow, and multi-monitor `DxTools.scr` screensaver with images and video.
- **Automation.** Triggers on DxTools startup, display change, window or process
  creation can apply a profile, set wallpapers, launch a program or run a C#
  script.

## Comparison

| Feature | DxTools | DisplayFusion | Microsoft PowerToys |
|---|---|---|---|
| Monitor configuration profiles | Yes, with confirmation and rollback | Yes | No |
| Window position profiles | Yes | Yes | Partial (FancyZones) |
| Taskbars on secondary monitors | Yes | Yes | No |
| Next-monitor and always-on-top title-bar buttons | Yes | Yes | No |
| Monitor splits and grid | Yes, up to 3×3 | Yes | Yes (FancyZones) |
| Configurable hotkeys | Yes, including 4-step chains and per-app binding | Yes | Partial (predefined shortcuts) |
| Per-monitor wallpapers and slideshow | Yes | Yes | No |
| Triggers and C# scripts | Yes | Yes | No |
| Open source | Yes (`GPL-2.0-only`) | No, proprietary | Yes (MIT) |
| Price | Free | Paid Pro edition | Free |

This comparison is for reference only and reflects capabilities at the time of
publication. DisplayFusion and Microsoft PowerToys are trademarks of their
respective owners.

## Screenshots

<p align="center">
  <img src="../content/titlebar-overlay-ru.png" alt="DxTools: next-monitor and always-on-top buttons in a window title bar" width="546" height="80" loading="lazy">
</p>

![DxTools, window position profiles](../content/settings-windows-ru.png)

![DxTools, hotkeys with chains and per-application binding](../content/settings-hotkeys-ru.png)

![DxTools, wallpapers and video in the screensaver](../content/settings-wallpaper-ru.png)

<p align="center">
  <img src="../content/taskbar.png" alt="DxTools taskbar on a secondary monitor with the Dx button, pinned apps and clock" width="2112" height="48" loading="lazy">
</p>

## Requirements

- Windows 11 22H2 or newer, x64;
- administrator rights for MSI installation (per-machine, to
  `Program Files\DxTools`);
- .NET 10 runtime does not need to be installed separately: the installer
  contains a self-contained build;
- building from source requires .NET SDK 10, the C++ toolchain, Windows 11 SDK,
  CMake and WiX (see the repository README for details).

ARM64: the source code has a cross-build, but the current public release ships
only the x64 MSI; ARM64 runtime testing is deferred.

## FAQ

**Is DxTools really free?**
Yes. The Community build is distributed under GNU GPL v2 and may be used for any
purpose, including commercial use. Pro Support is a support services contract,
not a paid software license; the software itself remains under GPL.

**How is DxTools different from DisplayFusion?**
DxTools reproduces the key multi-monitor capabilities of DisplayFusion for
Windows 11 and is distributed free of charge with open source code under GPLv2.
DisplayFusion is a commercial product with a longer development history.

**Why does Windows show a SmartScreen warning?**
Releases are published unsigned because code signing is currently suspended.
Verify the download using the `DxTools-<version>-x64.msi.sha256` file from
GitHub Releases.

**Do I need to install .NET separately?**
No. The MSI installer contains a self-contained application build, so the .NET
10 runtime does not need to be installed separately.

**Is there an ARM64 build?**
The source code has an ARM64 cross-build, but the current public release ships
only the x64 MSI; ARM64 runtime testing is deferred.

**Do title-bar buttons work for elevated windows?**
Only with a signed `DxTools.Helper.exe` using UIAccess. Code signing is
currently suspended, so public builds run in normal mode without UIAccess.

## Documentation

- [README (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/README.en.md)
- [README (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/README.md)
- [User manual (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/USER_MANUAL.md)
- [Specification and plan](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/spec.md)
- [Changelog](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/CHANGELOG.md)
- [Editions and Pro Support (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.en.md)
- [Editions and Pro Support (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.md)
- [Support policy](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/SUPPORT.md)
- [Security policy](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/SECURITY.md)
- [Code signing policy](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/CODE_SIGNING.md)
- [Third-party notices](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/THIRD-PARTY-NOTICES.md)
- [Issue tracker](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/issues)
- [Discussions](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/discussions)

## Editions and support

- **Community** — free full-featured build under GNU GPL v2. The license permits
  use for any purpose, including commercial use; support is provided through
  GitHub Issues and Discussions with no guaranteed response time.
- **Pro Support** — annual support subscription for organizations: SLA,
  prioritized fixes, security fixes, deployment artifacts and invoicing
  documents. It is a services contract; the software itself remains under
  GPLv2, and fixes are merged into public releases.

Terms, SLA and pricing: [docs/commercial.en.md](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.en.md).
Pro Support contact: [support.dxtools@saraff.ru](mailto:support.dxtools@saraff.ru).
Donations are welcome: [paypal.me/paysecam](https://paypal.me/paysecam).

## Limitations

- the current public release ships only the x64 MSI; ARM64 has a cross-build
  without a runtime test;
- builds are unsigned, so the UIAccess helper is not enabled and SmartScreen may
  show a warning;
- title-bar buttons support standard windows; they are hidden for fullscreen and
  non-standard windows;
- Windows 11 has no supported API to extend the native taskbar menu, so DxTools
  commands are available via `Ctrl+right-click` or DxTools taskbars;
- desktop icon positions are matched by index, and Windows automatic icon
  arrangement may change the result.
