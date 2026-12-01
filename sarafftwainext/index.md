---
layout: default
title: Saraff.Twain.Extensions
---
[All products](../)
# Saraff.Twain.Extensions

**Saraff.Twain.Extensions** is a small, strongly typed, LINQ-style layer on top of
[`Saraff.Twain.NET`](../sarafftwain/index.md). It wraps the TWAIN Data Source Manager and data
sources in `XDsm` / `XDs`, exposes capabilities as `XCapability<T>`, and represents capability
values as `XCapabilityValue<T>` objects that can be inspected and selected.

| | |
|---|---|
| **Package** | [`Saraff.Twain.Extensions`](https://www.nuget.org/packages/Saraff.Twain.Extensions/) |
| **Namespace** | `Saraff.Twain.Extensions` |
| **Target frameworks** | `net462`, `net8.0-windows` |
| **Depends on** | [`Saraff.Twain`](https://www.nuget.org/packages/Saraff.Twain/) 1.0.35 or later |
| **License** | LGPL-3.0-or-later |
| **Current version** | `1.0.3` |

> This package is an add-on. It does not replace `Saraff.Twain.NET`: the TWAIN session, image
> decoding and WinForms/WPF integration live in `Saraff.Twain.Twain32`. The extensions project
> only makes the session and capability API more convenient.
>
> This documentation covers `Saraff.Twain.Extensions` for the `Twain32` product. The separate
> [`Saraff.TwainX.Extensions`](../sarafftwainxext/index.md) package mirrors the same ideas for
> `Saraff.TwainX`; its types and package are not interchangeable with the ones on this page.

## What it adds

| Type | Purpose |
|---|---|
| `XDsm` | Data Source Manager wrapper; enumerates sources and owns the TWAIN session |
| `XDs` | A single data source; identity, default/TWAIN 2 checks, explicit `Open`/`Close`, transfer helpers |
| `XCapability<T>` | Strongly typed capability: `Set`, `Reset`, `Values`, `IsSupported` |
| `XCapabilityValue<T>` | One allowed capability value: `Value`, `Set()`, `IsCurrent`, `IsDefault` |
| `XCapabilityExtension` | Fluent `Set(...)` helpers for capability chains |

## Quick start

```csharp
using System;
using System.Drawing.Imaging;
using System.Linq;
using Saraff.Twain;
using Saraff.Twain.Extensions;

using (var dsm = XDsm.Create(isShowUI: true))
{
    var source = dsm.DataSources.ElementAtOrDefault(0);
    if (source == null)
    {
        Console.WriteLine("No TWAIN data sources found.");
        return;
    }

    source
        .GetCapability<float>(TwCap.XResolution).Set(_ => 300f).DataSource
        .GetCapability<float>(TwCap.YResolution).Set(_ => 300f).DataSource
        .GetCapability<TwPixelType>(TwCap.IPixelType).Set(_ => TwPixelType.RGB).DataSource
        .NativeTransfer(
            e =>
            {
                using (var image = e.Image)
                {
                    image.Save("scan.png", ImageFormat.Png);
                }
            },
            errorCallback: e => Console.Error.WriteLine(e.Exception));
}
```

`NativeTransfer` opens the selected data source, sets `ICAP_XFERMECH` to `SX_NATIVE`, starts
acquisition and delivers the image through the `EndXfer` callback. `XDsm.Dispose()` clears the
callbacks, unsubscribes from `Twain32` events and disposes the owned TWAIN session.

This snippet is a console-style session: without an existing message loop, `Acquire()` runs a
modal loop and blocks until acquisition completes. In a WinForms/WPF application the call returns
after acquisition starts, so keep `XDsm` in a field for the form lifetime instead of wrapping it in
a `using` block that ends immediately.

Install:

```powershell
dotnet add package Saraff.Twain.Extensions --version 1.0.3
```

## Documentation map

### Start here

* [Getting Started](./GettingStarted.md) — install, enumerate sources, configure and scan
* [Architecture](./Architecture.md) — layers, ownership and session lifecycle
* [Capabilities](./Capabilities.md) — typed values, support flags, current/default values

### Everyday use

* [Image transfers](./Transfers.md) — native, memory, memory-file and disk-file modes
* [Samples](./Samples.md) — source list, resolution picker, fluent scan and file transfer
* [API Reference](./ApiReference.md) — public types at a glance
* [Troubleshooting](./Troubleshooting.md) — DSM, bitness, threading and capability errors

### Migration and maintainers

* [Migration from 1.0.2](./Migration.md) — explicit `Open`/`Close`, `CapabilityId`, locale defaults
* [Building and publishing](./Building.md) — build, test, pack and NuGet Trusted Publishing

## Requirements

* Windows with .NET Framework 4.6.2+ or .NET 8+
* A TWAIN Data Source Manager and at least one TWAIN data source installed
* A process bitness that matches the installed DSM/data source (x86 or x64)

The package contains both `net462` and `net8.0-windows` assemblies. Keep the WinForms/WPF
integration, the `Parent` window and the message loop in the host application, as described in
[Saraff.Twain.NET](../sarafftwain/index.md).

## Features

* Typed capability access: `GetCapability<float>`, `GetCapability<TwPixelType>`, and so on
* Enumerating allowed capability values with `Values`, `IsCurrent` and `IsDefault`
* Fluent capability chains with `Set(...).DataSource`
* Source enumeration and identity through `XDsm.DataSources` and `XDs.Identity`
* Explicit data source lifecycle with `XDs.Open()` and `XDs.Close()`
* Helpers for Native, Buffered Memory, Memory File and Disk File transfer modes
* Idempotent `XDsm.Dispose()` with event unsubscription
* `net462` and `net8.0-windows` targets in one package

## Related products

* [Saraff.Twain.NET](../sarafftwain/index.md) — the core Windows TWAIN component (`Twain32`)
* [Saraff.TwainX](../sarafftwainx/index.md) — the separate .NET Standard TWAIN 2.x product
* [Legacy extensions samples](../sarafftwain/samples/cs-extensions.md)

`Saraff.Twain.Extensions` is built for `Saraff.Twain` (`Twain32`). The `Saraff.TwainX` product
has its own `Saraff.TwainX.Extensions` package and is not interchangeable with this one.

## License

Saraff.Twain.Extensions is distributed under the
[GNU Lesser General Public License v3.0 or later](https://www.gnu.org/licenses/lgpl-3.0.html).
