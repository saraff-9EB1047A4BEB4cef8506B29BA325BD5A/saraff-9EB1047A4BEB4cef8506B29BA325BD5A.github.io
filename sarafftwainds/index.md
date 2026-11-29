[All products](../)
# Saraff.Twain.DS
Saraff.Twain.DS is the skillful class library which allows you to design drivers (a Data Source) of flatbed scanner, web and digital camera and any other TWAIN device from .NET environment. You can use this library in your programs written in any programming languages compatible with .NET technology.

## Features:
* TWAIN specification 1.x / 2.x compatible
* Programming environments: .NET Framework 4.8 and .NET 8 (Windows)
* Full support for x86 and x64 platforms
* This is a fully-managed .NET library
* Supports Native, Buffered Memory, Disk File and Memory File image transfer mode
* Localization: English (neutral) and Russian (`ru` satellite resources)
* Dependency: [Saraff.IoC](https://www.nuget.org/packages/Saraff.IoC/) 2.0.0

## Current release: 1.2.0
* [NuGet package](https://www.nuget.org/packages/Saraff.Twain.DS/1.2.0)
* [GitHub Release](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS/releases/tag/v1.2.0)
* The package contains both `net48` and `net8.0-windows7.0` assemblies; NuGet selects the appropriate target framework.

### What's new in 1.2.0
* Correct handling of `ICAP_XFERCOUNT = -1` (an indeterminate number of pending transfers): the Source stays in State 6, `DAT_PENDINGXFERS` reports `0xFFFF`, and `MSG_ENDXFER` does not decrement the count.
* New `XferEnvironment.PendingXfersIndeterminate` property and `DataSource.EndOfXfers()` method.
* `ICAP_XFERCOUNT` now defaults to `1`; `0` and values below `-1` are rejected with `TWCC_BADVALUE`.

## Supported frameworks:
* **.NET Framework 4.8** (`net48`)
* **.NET 8** (`net8.0-windows`)

## System requirements:
* .NET Framework 4.8 (for the `net48` build) or the .NET 8 Desktop Runtime (for the `net8.0-windows` build)
* Windows 10 / 11, 32-bit / 64-bit (the `net48` build may also run on Windows 7 SP1+ with .NET Framework 4.8; not covered by CI)
* To build from source: Visual Studio 2022 (17.x, MSVC v143) and the .NET 8 SDK

## Tested with:
* Microsoft Visual Studio 2022
* Windows 10 / 11 x64 (x86 builds are also produced)

## Build, CI and publishing:
* `Saraff.Twain.DS.sln` builds the managed `net48`/`net8` libraries and the native `x86`/`x64` `.ds` entry points.
* GitHub Actions: **CI** (build + tests) and **Publish** (NuGet.org via Trusted Publishing + GitHub Release).
* Release assets: a combined NuGet package and `net48`/`net8` `x86`/`x64` `.ds` archives.

## [NuGet package](https://www.nuget.org/packages/Saraff.Twain.DS/)
## [Documentation](./wiki/)

## [&nbsp;](#samples)Samples:
* [Saraff Screen DS](./download/Saraff.Twain.DS.Screen_1.0.2.690.zip) **(UPDATED. 22.12.2019)** ([TWAIN Certified Driver](https://resource.twain.org/twain-certified-drivers/entry/1650/))
* [Saraff DirectX DS](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX) **(UPDATED. 07.03.2020)** ([TWAIN Certified Driver](https://resource.twain.org/twain-certified-drivers/entry/1649/))

> The samples were built against earlier versions of the library; update the `Saraff.Twain.DS` package reference to 1.2.0.

![](./content/Home_Saraff.Twain.DS.Screen.jpg)

**Figure 1 - Saraff.Twain.DS.Screen on Windows 10 x64**

# TWAIN Specification
Saraff.Twain.DS implements [TWAIN 2.3 Specification](http://twain.org/specification). Explanation of [specification](http://twain.org/specification) is not the purpose of this project. Here will be explained features of the implementation of TWAIN specification.

_If you notice an error, please let me know about it._
