---
layout: default
title: Saraff.Twain.Extensions — API Reference
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# API Reference

All types are in the `Saraff.Twain.Extensions` namespace. TWAIN enums and the core session types
come from `Saraff.Twain`.

## `XDsm`

Data Source Manager wrapper. Inherits `System.ComponentModel.Component`.

| Member | Description |
|---|---|
| `static Create(bool isTwain2Enable = false, bool isShowUI = true, TwLanguage language = ENGLISH_USA, TwCountry country = USA)` | Creates a `Twain32`, adopts it and returns a manager that owns it |
| `static Create(Twain32 twain32, bool isOwns = false)` | Adopts an existing session, optionally taking ownership |
| `IEnumerable<XDs> DataSources` | One `XDs` wrapper per installed data source |
| `bool IsTwain2Supported` | Whether the DSM supports TWAIN 2.x |
| `Twain32 Twain32` | The underlying session; opens the DSM on access |
| `void Dispose()` | Clears callbacks, unsubscribes and disposes the owned session |

`XDsm.Twain32` throws `InvalidOperationException` when the DSM cannot be opened and
`ObjectDisposedException` after the manager has been disposed.

## `XDs`

A lightweight wrapper for one data source.

| Member | Description |
|---|---|
| `static XDs Create(XDsm dsm, int index)` | Creates a wrapper; normally obtained from `XDsm.DataSources` |
| `XCapability<T> GetCapability<T>(TwCap capability)` | Creates a typed capability wrapper |
| `void Open()` | Selects and opens this source; throws `InvalidOperationException` on failure |
| `void Close()` | Closes this source if it is the current one |
| `bool IsDefault` | Whether this is the default source |
| `bool IsTwain2Compatible` | Whether this source supports TWAIN 2.x |
| `Twain32.Identity Identity` | Source identity (`Manufacturer`, `Family`, `Name`, versions) |
| `XDsm Dsm` | The owning manager |
| `Twain32 Twain32` | The underlying session; **does not** open or switch sources |

### Transfer methods

| Method | Required callback | Optional callbacks |
|---|---|---|
| `NativeTransfer(Action<Twain32.EndXferEventArgs> result, ...)` | `result` | image info, complete, error |
| `MemoryTransfer(Action<Twain32.SetupMemXferEventArgs> setup, Action<Twain32.MemXferEventArgs> transfer, ...)` | `setup`, `transfer` | image info, complete, error |
| `MemFileTransfer(Action<Twain32.SetupMemXferEventArgs> setup, Action<Twain32.MemXferEventArgs> transfer, ...)` | `setup`, `transfer` | image info, complete, error |
| `FileTransfer(Action<Twain32.SetupFileXferEventArgs> setup, Action<Twain32.FileXferEventArgs> transfer, ...)` | `setup`, `transfer` | image info, complete, error |

Each method opens the source, sets `ICAP_XFERMECH`, stores callbacks on `XDsm` and calls
`Twain32.Acquire()`.

## `XCapability<T>`

Typed view of one `TwCap`.

| Member | Description |
|---|---|
| `static XCapability<T> Create(XDs ds, TwCap cap)` | Creates a wrapper; normally use `XDs.GetCapability<T>` |
| `void Set(T value)` | Set the current value |
| `void Reset()` | Reset to the TWAIN default |
| `TwCap CapabilityId` | Capability identifier |
| `TwCap Id` | Obsolete alias of `CapabilityId` |
| `IEnumerable<XCapabilityValue<T>> Values` | Allowed values |
| `TwQC IsSupported` | Support flags |
| `XDs DataSource` | The owning source |

## `XCapabilityValue<T>`

One allowed value of a capability.

| Member | Description |
|---|---|
| `static XCapabilityValue<T> Create(XCapability<T> cap, T value)` | Creates a value; normally obtained from `Values` |
| `T Value` | The typed value |
| `XCapability<T> Capability` | The owning capability |
| `void Set()` | Make this the current value |
| `bool IsCurrent` | Equal to `GetCurrentCap` |
| `bool IsDefault` | Equal to `GetDefaultCap` |

## `XCapabilityExtension`

Fluent helpers for `XCapability<T>`.

| Method | Description |
|---|---|
| `Set<T>(this XCapability<T> capability, Func<XCapability<T>, T> callback)` | Compute and set a typed value; returns the capability |
| `Set<T>(this XCapability<T> capability, Func<XCapability<T>, XCapabilityValue<T>> callback)` | Select an allowed value and set it; returns the capability |

```csharp
source.GetCapability<float>(TwCap.XResolution).Set(x => 300f).DataSource;
source.GetCapability<float>(TwCap.XResolution).Set(x => x.Values.First()).DataSource;
```

## Core types used by the API

| Type | Use |
|---|---|
| `TwCap` | Capability identifier |
| `TwQC` | Capability support flags |
| `TwSX` | Transfer mechanism (`Native`, `Memory`, `MemFile`, `File`) |
| `TwPixelType` | Pixel type (`RGB`, `Gray`, `BW`, …) |
| `TwCompression` | Compression |
| `TwUnits` | Measurement units |
| `TwFF` | File format |
| `TwLanguage` / `TwCountry` | DSM language and country |
| `Twain32.EndXferEventArgs` | Native transfer result (`Image`, `ImageSource`, `Cancel`) |
| `Twain32.XferDoneEventArgs` | `GetImageInfo()`, `GetExtImageInfo(...)` |
| `Twain32.SetupMemXferEventArgs` | Memory setup (`ImageInfo`, `BufferSize`) |
| `Twain32.MemXferEventArgs` | Memory chunk (`ImageMemXfer`) |
| `Twain32.SetupFileXferEventArgs` | File setup (`FileName` setter) |
| `Twain32.FileXferEventArgs` | File result (`ImageFileXfer`) |
| `Twain32.AcquireErrorEventArgs` | `Exception` (a `TwainException`) |
| `Twain32.ImageInfo` | Width, height, resolution, bits, compression |
| `Twain32.ImageMemXfer` | `ImageData`, `BytesPerRow`, `Columns`, `Rows`, `XOffset`, `YOffset`, `Compression` |
| `Twain32.ImageFileXfer` | `FileName`, `Format` |
| `Twain32.Identity` | `Manufacturer`, `Family`, `Name`, `Version`, `ProtocolVersion` |

## Exceptions

| Exception | When |
|---|---|
| `ArgumentNullException` | A factory or callback argument is `null` |
| `ObjectDisposedException` | `XDsm.Twain32` is accessed after `Dispose` |
| `InvalidOperationException` | DSM cannot be opened, source cannot be opened, or a TWAIN call runs on the wrong thread |
| `TwainException` | The core TWAIN layer reports a TWAIN status/return code |
| `InvalidCastException` / `FormatException` / `OverflowException` | A capability value cannot be converted to the requested `T` |

## Obsolete members

| Member | Replacement |
|---|---|
| `XCapability<T>.Id` | `XCapability<T>.CapabilityId` |

The obsolete member remains for source compatibility and produces a compiler warning.
