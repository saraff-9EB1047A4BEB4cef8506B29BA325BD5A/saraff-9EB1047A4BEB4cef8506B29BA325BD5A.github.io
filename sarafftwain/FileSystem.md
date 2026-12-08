---
layout: default
title: Saraff.Twain.NET — File System (DAT_FILESYSTEM)
---
[All products](../) / [Saraff.Twain.NET](./index.md)
# File System (DAT_FILESYSTEM)

Some TWAIN data sources, typically cameras, publish their storage through
`DG_CONTROL / DAT_FILESYSTEM`. `Twain32` exposes those operations through the `FileSystem` property.

`FileSystem` works only while the data source is open. Call it after `OpenDataSource()` and finish
all operations before `CloseDataSource()` or `CloseDSM()`.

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
| `GetInfo(string path = null)` | Entry information; `null` queries the active browse context |
| `GetFirstFile()` / `GetNextFile()` | Low-level enumeration; `null` when empty or exhausted |
| `CloseContext()` | Close the browse context (idempotent) |
| `GetEntries()` | Enumerate the current directory and close the context |
| `GetCameras()` | Return only camera entries and close the context |

## Browse directories and select a camera

```csharp
using (var twain = new Twain32()) {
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

`GetFirstFile()` / `GetNextFile()` return `null` when the directory is empty or the enumeration is
exhausted. `CloseContext()` is idempotent, and the browse context is also reset when the data source
or DSM is closed.

## Entry data

`TwainFileSystemEntry` describes one file-system entry:

| Member | Description |
|---|---|
| `Path` | TWAIN `OutputName` |
| `FileType` | `TwainFileType` value |
| `IsCamera` | `true` for `Camera`, `CameraTop` and `CameraBottom` |
| `Size` | Entry size in bytes |
| `FreeSpace` | Free space reported by the device |
| `NewImageSize` | Size of a new image |
| `NumberOfFiles` / `NumberOfSnippets` | File and snippet counters |
| `DeviceGroupMask` | Device group mask |
| `CreateTimeDate` / `ModifiedTimeDate` | Creation and modification timestamps |

`TwainFileType` values: `Camera`, `CameraTop`, `CameraBottom`, `CameraPreview`, `Domain`, `Host`,
`Directory`, `Image` and `Unknown`.

`GetInfo(path)` reads a specific entry without touching the browse context. `GetInfo()` without a
path requires an active context created by `GetFirstFile()`.

## Errors

* Operations on a closed source throw `InvalidOperationException`.
* `GetInfo()` without a path and `GetNextFile()` without an active context throw `TwainException`
  with `TwCC.SeqError`.
* Starting a second enumeration while a context is active throws `TwCC.SeqError`; finish or close
  the previous context first.
* TWAIN failures are surfaced as `TwainException` with the `TwCC` status and `TwRC` return code.

## Next

* [Scanning](./Scanning.md) — acquisition, transfer modes and capabilities
* [API Reference](./ApiReference.md) — public types at a glance
* [Getting Started](./GettingStarted.md) — a complete WinForms example
