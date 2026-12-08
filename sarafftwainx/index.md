---
layout: default
title: Saraff.TwainX
#permalink: /about/
---
[All products](../)
# Saraff.TwainX

**Saraff.TwainX** is a fully managed, stream-based TWAIN 2.x component for .NET Standard. It is the
cross-platform counterpart of [Saraff.Twain.NET](../sarafftwain/index.md).

| | |
|---|---|
| **Package** | [`Saraff.TwainX`](https://www.nuget.org/packages/Saraff.TwainX/) |
| **Main class** | `Saraff.TwainX.TwainX` |
| **Target framework** | `netstandard2.0` |
| **TWAIN** | 2.x / DS2 data sources only |
| **Images** | `Stream` (no `System.Drawing.Image` dependency) |
| **UI** | No WinForms/WPF dependency; `Parent` is `IntPtr` |
| **File system** | `DG_CONTROL / DAT_FILESYSTEM` via `TwainX.FileSystem` (1.1.0+) |
| **Async** | `TwainXAcquisitionSession.AcquireAsync()` |
| **License** | LGPL-3.0-or-later |

> **Important:** `Saraff.TwainX` and `Saraff.Twain` are different products. They have different
> package ids, assembly names, namespaces and image models. Do not mix their types.

## The model in one picture

```mermaid
flowchart LR
    subgraph App["Application"]
        UI["UI / service / console"]
        SYNC["Synchronous Acquire()"]
        ASYNC["AcquireAsync()"]
    end

    subgraph X["Saraff.TwainX"]
        T["TwainX component"]
        THR["Dedicated session thread<br/>STA + Win32 pump on Windows"]
        SINK["Stream capture"]
    end

    subgraph TWAIN["TWAIN 2.x"]
        DSM["TWAINDSM"]
        DS["DS2 data source"]
    end

    UI --> SYNC --> T
    UI --> ASYNC --> THR --> T
    T --> DSM --> DS
    T --> SINK --> UI
```

`TwainX` opens the DSM and the source, enables the source and raises events when image data arrives.
The synchronous API uses the caller's thread; the asynchronous API creates a dedicated session
thread and returns a result object.

## Quick start: synchronous

```csharp
using Saraff.TwainX;

IntPtr parentHandle = GetMainWindowHandle();

using (var twain = new TwainX()) {
    twain.ShowUI = true;
    twain.DisableAfterAcquire = true;
    twain.Parent = parentHandle;

    twain.EndXfer += (sender, e) => {
        using (var stream = e.Stream) {
            // Copy or save the image before the session is closed.
            using (var file = File.Create($"scan-{Guid.NewGuid():N}.png")) {
                stream.CopyTo(file);
            }
        }
    };
    twain.AcquireError += (sender, e) => {
        Console.WriteLine(e.Exception.Message);
    };

    twain.Acquire();
}
```

`Acquire()` requires a TWAIN 2.x/DS2 source and a TWAIN 2.x DSM.

## Quick start: asynchronous

```csharp
using Saraff.TwainX;

using (var session = new TwainXAcquisitionSession(new TwainXAcquireOptions {
    ShowUI = true,
    DisableAfterAcquire = true,
    MaxImages = 1
})) {
    using (var result = await session.AcquireAsync()) {
        foreach (var stream in result.Streams) {
            using (var file = File.Create($"scan-{Guid.NewGuid():N}.png")) {
                stream.CopyTo(file);
            }
        }
    }
}
```

The result owns its streams; they are copies and remain valid after the TWAIN session is closed.
Use the `AcquireAsync(twain => { ... })` overload to set capabilities or image layout before the
source is enabled.
See [Async Acquisition](./AsyncAcquisition.md) for completion rules, cancellation and platform details.

Install:

```powershell
dotnet add package Saraff.TwainX
```

## Documentation map

### Start here

* [Getting Started](./GettingStarted.md) — sync and async first scan
* [Async Acquisition](./AsyncAcquisition.md) — dedicated STA thread, `MaxImages`, cancellation
* [Architecture](./Architecture.md) — components, session thread and event flow
* [Samples](./Samples.md) — example archives (built for 1.0.34, API-compatible with 1.1.0)

### Everyday use

* [Threading and UI](./Threading.md) — `Acquire()` vs `AcquireAsync()`, `Parent`, event threads
* [Images and Transfer](./TransferAndImages.md) — streams, ownership, transfer modes, progress
* [File System](./FileSystem.md) — `DAT_FILESYSTEM` browsing and camera selection
* [Image Pipeline](./ImagePipeline.md) — `IStreamProvider`, `IImageHandler`, `IImageFactory<T>`
* [API Reference](./ApiReference.md) — public types at a glance

### Migration and support

* [Migration from Saraff.TwainX.NET](./Migration.md)
* [Troubleshooting](./Troubleshooting.md)

## Features

* TWAIN 2.x / DS2 only
* `netstandard2.0`; usable from .NET Framework 4.6.1+, .NET Core/.NET 5+ and Mono (a native TWAIN DSM is required for the target platform)
* No WinForms, WPF or `System.Drawing.Common` dependency
* Native, Buffered Memory, Disk File and Memory File transfer modes
* Stream-based image access with explicit ownership
* Source enumeration and selection
* File system access (`DG_CONTROL / DAT_FILESYSTEM`) for camera and file enumeration
* ADF and duplex control through TWAIN capabilities
* Extended image information
* Synchronous `Acquire()` and asynchronous `AcquireAsync()`
* Optional `AcquireAsync` configure callback for capabilities and image layout
* Dedicated STA thread with a Win32 message pump on Windows for async acquisition

## Supported platforms

| Platform | Synchronous `Acquire()` | Asynchronous `AcquireAsync()` |
|---|---|---|
| Windows | Yes, on an application message-loop thread | Yes, dedicated STA thread + Win32 pump |
| Linux | Yes, depending on DSM | Dedicated thread without Win32 pump; best effort |
| macOS | Yes, depending on DSM | Dedicated thread without Win32 pump; best effort |

`Saraff.TwainX` requires a TWAIN 2.x DSM and a DS2 source. TWAIN 1.x sources are supported only by
the Windows `Saraff.Twain` product.

## Samples

The downloadable examples (source and published binaries) were built for `Saraff.TwainX 1.0.34`;
the APIs they demonstrate are unchanged in `1.1.0`:

* [Minimal CLI]({% link download/Saraff.TwainX.Minimal.Cli.zip %})
* [Minimal WinForms]({% link download/Saraff.TwainX.Minimal.WinForms.zip %})
* [Minimal WPF]({% link download/Saraff.TwainX.Minimal.Wpf.zip %})
* [Advanced CLI]({% link download/Saraff.TwainX.Advanced.Cli.zip %})
* [Advanced WinForms]({% link download/Saraff.TwainX.Advanced.WinForms.zip %})
* [Advanced WPF]({% link download/Saraff.TwainX.Advanced.Wpf.zip %})
* [DI CLI]({% link download/Saraff.TwainX.Di.Cli.zip %})
* [DI WinForms]({% link download/Saraff.TwainX.Di.WinForms.zip %})
* [DI WPF]({% link download/Saraff.TwainX.Di.Wpf.zip %})

See [Samples](./Samples.md) for the feature matrix, run commands and the
`net48` platform note. The archives predate `TwainX.FileSystem`; see
[File System](./FileSystem.md) for the `1.1.0` `DAT_FILESYSTEM` API.

### Legacy archives

The 2018 archives target older package names; the API shape is still useful:

* [Saraff.TwainX.NET Core Sample1]({% link download/Saraff.TwainX.NETCoreSample1.zip %})
* [Saraff.TwainX.NET Core Sample2]({% link download/Saraff.TwainX.NETCoreSample2.zip %})
* [Saraff.TwainX.NET Core Sample3]({% link download/Saraff.TwainX.NETCoreSample3.zip %})
* [Saraff.TwainX.NET WinForms Sample1]({% link download/Saraff.TwainX.WinFormsSample1.zip %})
* [Saraff.TwainX.NET WinForms Sample2]({% link download/Saraff.TwainX.WinFormsSample2.zip %})
* [Saraff.TwainX.NET WPF Sample1]({% link download/Saraff.TwainX.WPFSample1.zip %})

### Legacy screenshots

![]({% link sarafftwainx/content/coresample2.jpg%})

**Figure 1 - Saraff.TwainX Core Sample2 on Windows 10**

![]({% link sarafftwainx/content/winformssample2.jpg%})

**Figure 2 - Saraff.TwainX WinForms Sample2 on Windows 10**

![]({% link sarafftwainx/content/wpfsample1.jpg%})

**Figure 3 - Saraff.TwainX WPF Sample1 on Windows 10**

_If you notice an error, please let me know about it._

