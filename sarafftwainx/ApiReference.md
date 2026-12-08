---
layout: default
title: Saraff.TwainX — API Reference
---
[All products](../) / [Saraff.TwainX](./index.md)
# API Reference

Namespace: `Saraff.TwainX`

## `TwainX`

### Session

| Member | Description |
|---|---|
| `OpenDSM()` / `CloseDSM()` | Open/close the TWAIN 2.x DSM |
| `SelectSource()` | Source selection dialog |
| `OpenDataSource()` / `CloseDataSource()` | Open/close the selected source |
| `Acquire()` | Synchronous acquisition |
| `SourceIndex` / `SourcesCount` | Source information |
| `GetSourceProductName(int)` / `GetSourceIdentity(int)` | Source details |
| `GetIsSourceTwain2Compatible(int)` | `true` when the source advertises TWAIN 2.x / DS2 |
| `SetDefaultSource(int)` / `GetDefaultSource()` | Select or query the default source |
| `AppProductName` / `Language` / `Country` | Application identity used by the DSM |

### Settings

| Member | Description |
|---|---|
| `ShowUI` | Show source UI; default `false` |
| `ModalUI` | Request a modal source UI |
| `Parent` | `IntPtr` parent window for `EnableDS` |
| `DisableAfterAcquire` | Disable after first transfer; default `true` |
| `DsmPath` | Explicit DSM library path |
| `ImageLayout` | Image layout rectangle |
| `Capabilities` | Strongly typed capabilities |
| `Palette` | Current palette |
| `CustomDSData` | Source-specific custom data |

### Capability operations

| Member | Description |
|---|---|
| `IsCapSupported(TwCap)` | Supported actions (`TwQC` flags) |
| `GetCap` / `GetCurrentCap` / `GetDefaultCap` | Read capability values |
| `SetCap` / `SetConstraintCap` | Set values or constraints |
| `ResetCap` / `ResetAllCap` | Reset one or all capabilities |

### File system

`FileSystem` exposes `DG_CONTROL / DAT_FILESYSTEM` while the data source is open.

| Member | Description |
|---|---|
| `FileSystem` | Access to `DG_CONTROL / DAT_FILESYSTEM` |
| `TwainFileSystem` | File-system operations for the open source |
| `FileSystem.IsSupported` | `true` when the open source supports `DAT_FILESYSTEM` |
| `ChangeDirectory(string)` | Change the current directory; returns its canonical name |
| `GetInfo(string path = null)` | Entry information; `null` or empty queries the active browse context |
| `GetFirstFile()` / `GetNextFile()` | Manual enumeration; `null` when empty or exhausted |
| `CloseContext()` | Close the browse context |
| `GetEntries()` / `GetCameras()` | Enumerate the current directory and close the context |
| `TwainFileSystemEntry` | Path, type, size, free space, counters and timestamps |
| `TwainFileType` | `Camera`, `CameraTop`, `CameraBottom`, `CameraPreview`, `Domain`, `Host`, `Directory`, `Image`, `Unknown` |

See [File System](./FileSystem.md).

### Events

| Event | Description |
|---|---|
| `EndXfer` | Image is available as `EndXferEventArgs.Stream` |
| `XferDone` | Metadata and cancellation |
| `MemXferEvent` / `SetupMemXferEvent` | Memory transfer |
| `FileXferEvent` / `SetupFileXferEvent` | Disk-file transfer |
| `AcquireCompleted` | A `XFerReady` cycle completed |
| `AcquireError` | TWAIN error |
| `DeviceEvent` | Device event |
| `TwainStateChanged` | State flags changed |

## Async API

### `TwainXAcquisitionSession`

| Member | Description |
|---|---|
| `TwainXAcquisitionSession()` | Create a session with default options |
| `TwainXAcquisitionSession(TwainXAcquireOptions)` | Create a configured session |
| `AcquireAsync(CancellationToken)` | Run one acquisition |
| `AcquireAsync(Action<TwainX>, CancellationToken)` | Run one acquisition and invoke the callback after the source is opened and before it is enabled |
| `Dispose()` | Stop the session thread |

`AcquireAsync(Action<TwainX>, CancellationToken)` is the supported way to configure capabilities
and image layout before the source is enabled; the internal `TwainX` instance is not exposed
otherwise.

### `TwainXAcquireOptions`

| Member | Default | Description |
|---|---|---|
| `ShowUI` | `false` | Show source UI |
| `ModalUI` | `false` | Request modal UI |
| `Parent` | `IntPtr.Zero` | Parent window handle |
| `DsmPath` | `null` | Explicit DSM path |
| `MaxImages` | `null` | Page limit |
| `DisableAfterAcquire` | `true` | Disable after first transfer |
| `Progress` | `null` | `IProgress<TwainXAcquisitionProgress>` |

### `TwainXAcquisitionProgress`

| Member | Description |
|---|---|
| `PageNumber` | 1-based number of the transferred page |
| `ImageInfo` | Metadata captured for the page, or `null` |

### `TwainXAcquisitionResult`

| Member | Description |
|---|---|
| `Streams` | Result-owned image streams |
| `ImageInfos` | Metadata per page |
| `Dispose()` | Dispose all result streams |

## Image extension points

| Interface | Description |
|---|---|
| `IStreamProvider` | Provides a stream for native image data |
| `IImageHandler` | Converts native memory to a stream |
| `IImageFactory<T>` | Converts a stream to a custom image type |

See [Image Pipeline](./ImagePipeline.md).

## Types

| Type | Description |
|---|---|
| `TwainX.Range` | Capability range |
| `TwainX.Enumeration` | Capability enumeration |
| `TwainX.ImageInfo` | Width, height, resolution, bits, compression |
| `TwainX.ExtImageInfo` | Extended image information |
| `TwainX.ImageMemXfer` | Memory transfer chunk |
| `TwainX.ImageFileXfer` | File transfer description |
| `TwainX.ColorPalette` / `TwainX.TwainPalette` | Palette data |
| `TwainX.Identity` | Source identity |
| `TwainX.TwainStateFlag` | Session state flags |
| `TwainException` | TWAIN error with status and return code |

## Transfer values

| Value | Meaning |
|---|---|
| `TwSX.Native` | Native bitmap |
| `TwSX.Memory` | Buffered memory |
| `TwSX.File` | Disk file |
| `TwSX.MemFile` | Encoded memory file |

See [Images and Transfer](./TransferAndImages.md) for examples.
See [Samples](./Samples.md) for runnable examples for each tier.
