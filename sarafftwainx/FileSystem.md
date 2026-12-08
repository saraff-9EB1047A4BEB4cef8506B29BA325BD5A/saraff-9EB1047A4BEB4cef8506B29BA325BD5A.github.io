---
layout: default
title: Saraff.TwainX — File System (DAT_FILESYSTEM)
---
[All products](../) / [Saraff.TwainX](./index.md)
# File System (DAT_FILESYSTEM)

> **New in 1.1.0:** `TwainX.FileSystem` exposes the TWAIN `DG_CONTROL / DAT_FILESYSTEM` operations.

Some TWAIN 2.x data sources, typically cameras, publish their storage through
`DG_CONTROL / DAT_FILESYSTEM`. `TwainX` exposes those operations through the `FileSystem` property.

`FileSystem` works only while the data source is open. Use it after `OpenDataSource()` and finish
all operations before `CloseDataSource()` or `CloseDSM()`. Like the rest of the component, it uses
the thread-bound TWAIN session, so call it on the thread that owns `TwainX`. For asynchronous
acquisition, use the `AcquireAsync(Action<TwainX>)` callback: it runs after the source is opened and
before it is enabled.

## Support check

`FileSystem.IsSupported` returns `true` when the open source lists `DAT_FILESYSTEM` in
`CAP_SUPPORTEDDATS`. It returns `false` when the source is not open or does not support the data group;
a missing capability does not throw.

```csharp
twain.OpenDSM();
twain.SelectSource();
twain.OpenDataSource();

if (twain.FileSystem.IsSupported) {
    // browse the source file system
}
```

## API

| Member | Description |
|---|---|
| `FileSystem` | Access to `DG_CONTROL / DAT_FILESYSTEM` |
| `IsSupported` | `true` when the open source supports `DAT_FILESYSTEM` |
| `ChangeDirectory(string path)` | Change the current directory; returns its canonical name |
| `GetInfo(string path = null)` | Entry information; `null` or empty queries the active browse context |
| `GetFirstFile()` / `GetNextFile()` | Low-level enumeration; `null` when empty or exhausted |
| `CloseContext()` | Close the browse context (idempotent) |
| `GetEntries()` | Enumerate the current directory and close the context |
| `GetCameras()` | Return only camera entries of the current directory and close the context |

Enumeration is not recursive. Change to each directory with `ChangeDirectory()` and enumerate it
separately.

## Browse directories and select a camera

```csharp
using (var twain = new TwainX()) {
    twain.OpenDSM();
    twain.SelectSource();
    twain.OpenDataSource();

    var fileSystem = twain.FileSystem;
    if (fileSystem.IsSupported) {
        fileSystem.ChangeDirectory("/");

        var cameras = fileSystem.GetCameras();
        foreach (var camera in cameras) {
            Console.WriteLine(
                $"{camera.Path} (type {camera.FileType}, mask 0x{camera.DeviceGroupMask:X})");
        }

        if (cameras.Count > 0) {
            fileSystem.ChangeDirectory(cameras[0].Path);
            var info = fileSystem.GetInfo();
        }

        twain.Acquire();
    }
}
```

## Select a camera for asynchronous acquisition

The configure callback is the supported place to reach the `TwainX` instance for async acquisition:

```csharp
using (var session = new TwainXAcquisitionSession(new TwainXAcquireOptions {
    ShowUI = true,
    DisableAfterAcquire = true,
    MaxImages = 1
})) {
    using (var result = await session.AcquireAsync(twain => {
        if (twain.FileSystem.IsSupported) {
            twain.FileSystem.ChangeDirectory("/");

            var cameras = twain.FileSystem.GetCameras();
            if (cameras.Count > 0) {
                twain.FileSystem.ChangeDirectory(cameras[0].Path);
            }
        }
    })) {
        // result.Streams
    }
}
```

See [Async Acquisition](./AsyncAcquisition.md) for the callback rules and session lifetime.

## Enumerate entries

`GetEntries()` enumerates the current directory, returns a read-only list and closes the browse
context in a `finally` block:

```csharp
foreach (var entry in twain.FileSystem.GetEntries()) {
    Console.WriteLine($"{entry.FileType,-14} {entry.Path}");
}
```

For manual control use `GetFirstFile()` / `GetNextFile()` and finish with `CloseContext()`:

```csharp
var fileSystem = twain.FileSystem;
try {
    var entry = fileSystem.GetFirstFile();
    while (entry != null) {
        Console.WriteLine(entry.Path);
        entry = fileSystem.GetNextFile();
    }
} finally {
    fileSystem.CloseContext();
}
```

`GetFirstFile()` returns `null` when the directory is empty; `GetNextFile()` returns `null` when the
enumeration is exhausted. `CloseContext()` is idempotent, and the browse context is also reset when
the data source or DSM is closed.

## Entry data

`TwainFileSystemEntry` describes one file-system entry:

| Member | Description |
|---|---|
| `Path` | TWAIN `OutputName` |
| `FileType` | `TwainFileType` value |
| `IsCamera` | `true` for `Camera`, `CameraTop` and `CameraBottom`; `false` for `CameraPreview` and non-camera entries |
| `Size` | Entry size in bytes |
| `FreeSpace` | Free space reported by the device |
| `NewImageSize` | Size of a new image |
| `NumberOfFiles` / `NumberOfSnippets` | File and snippet counters |
| `DeviceGroupMask` | Device group mask |
| `CreateTimeDate` / `ModifiedTimeDate` | Creation and modification timestamps |

`TwainFileType` values: `Camera`, `CameraTop`, `CameraBottom`, `CameraPreview`, `Domain`, `Host`,
`Directory`, `Image` and `Unknown`.

`GetInfo(path)` reads a specific entry without touching the browse context. `GetInfo()` without a
path (or with an empty path) requires an active context created by `GetFirstFile()`.

## Errors

* Operations that call the data source while it is closed throw `InvalidOperationException`;
  `IsSupported` instead returns `false`, and `CloseContext()` clears the state without a call.
* `GetInfo()` without a path and `GetNextFile()` without an active context throw `TwainException`
  with `TwCC.SeqError`.
* Starting a second enumeration while a context is active throws `TwCC.SeqError`; finish or close
  the previous context first.
* TWAIN failures are surfaced as `TwainException` with the `TwCC` status and `TwRC` return code.

## Next

* [Images and Transfer](./TransferAndImages.md) — streams, ownership and transfer modes
* [Async Acquisition](./AsyncAcquisition.md) — dedicated session thread and configure callback
* [API Reference](./ApiReference.md) — public types at a glance
