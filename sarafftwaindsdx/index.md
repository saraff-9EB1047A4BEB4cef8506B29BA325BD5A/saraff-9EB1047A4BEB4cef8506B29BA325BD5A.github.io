[All products](../)
# Saraff DirectX DS (Saraff.Twain.DS.DirectX)
Saraff DirectX DS is a TWAIN Data Source that captures video from a USB web camera and makes snapshots using its shutter button.

Latest release: [1.0.31](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/releases/tag/1.0.31)

## Features:
* TWAIN 2.4 compatible
* [TWAIN Certified Driver](https://resource.twain.org/twain-certified-drivers/entry/1649/)
* Programming environments: .NET Framework 4.8 (`net48`) and .NET 8 (`net8.0-windows`)
* Full support for x86 and x64 platforms
* Fully-managed .NET implementation for fast operation
* Supports Native, Buffered Memory, Disk File and Memory File image transfer modes
* Supports selection of video capture devices and video settings
* Supports independent frame-size selection for Snapshot and Video modes through
  mode-scoped custom capabilities (`0x9002`–`0x9004`)
* Supports UI and non-UI modes
* Supports custom capabilities for non-UI mode — see [Saraff.Twain.CapSample](./capsample.md)
## System requirements:
* .NET Framework 4.8 for `net48` builds or .NET 8 Desktop Runtime for `net8` builds
* TWAIN Data Source Manager 2.x (`twain_32` or `twain_64` matching the client bitness)
## Supported platforms:
* Windows 10 / 11, 32-bit and 64-bit
## Saraff.Twain.CapSample
[Saraff.Twain.CapSample](./capsample.md) is a WinForms sample for the custom capabilities of the DS.
It is available as a source and binary package:

* [Download Saraff.Twain.CapSample.zip](./Saraff.Twain.CapSample.zip) — sources and binaries for `net48`/`net8` and `x86`/`x64`

The package contains:

* `src/` — SDK-style project sources
* `bin/net48/x86`, `bin/net48/x64` — net48 binaries
* `bin/net8/x86`, `bin/net8/x64` — net8 binaries
* `PACKAGE.txt` — package layout and build/run matrix
* `README.md` — package overview, run matrix and build commands

Use the client variant that matches the installed DS architecture and runtime:
`net48 x86` with the net48 x86 DS, `net48 x64` with the net48 x64 DS,
`net8 x86` with the net8 x86 DS and `net8 x64` with the net8 x64 DS.

## Saraff.Twain.FsSample
[Saraff.Twain.FsSample](./fssample.md) is a WinForms sample for the standard TWAIN
`DAT_FILESYSTEM` API. It lists the cameras and Snapshot/Video modes exposed by a data
source and, for the DirectX DS, also exposes the mode-scoped `Frame` selector. It is
available as a source and binary package:

* [Download Saraff.Twain.FsSample.zip](./Saraff.Twain.FsSample.zip) — sources and binaries for `net48`/`net8` and `x86`/`x64`

The package contains:

* `src/` — SDK-style project sources
* `bin/net48/x86`, `bin/net48/x64` — net48 binaries
* `bin/net8/x86`, `bin/net8/x64` — net8 binaries
* `PACKAGE.txt` — package layout and run matrix
* `README.md` — package overview, run matrix and build commands

## See also
* [Saraff DirectX DS](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX) Project Page
* [Custom capabilities](./capsample.md) of Saraff DirectX DS
* [Saraff.Twain.CapSample](./capsample.md) — custom-capability sample
* [Saraff.Twain.FsSample](./fssample.md) — `DAT_FILESYSTEM` sample
* [Saraff.Twain.CapSample sources](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/tree/master/Saraff.Twain.CapSample)
* [Saraff.Twain.FsSample sources](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/tree/master/Saraff.Twain.FsSample)

![](./content/wnd1.jpg)

**Figure 1 - Saraff DirectX DS on Windows 10 x64**

# TWAIN Specification
Saraff.Twain.DS implements the [TWAIN 2.4 Specification](http://twain.org/specification). Explanation of [specification](http://twain.org/specification) is not the purpose of this project. Here will be explained features of the implementation of TWAIN specification.


_If you notice an error, please let me know about it._
