---
layout: default
title: Saraff.Twain.Extensions — Image Transfers
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Image transfers

`XDs` provides four transfer helpers. Each helper selects the TWAIN transfer mechanism, registers
callbacks on the owning `XDsm`, and calls `Twain32.Acquire()`.

| Method | TWAIN mechanism | Main callback | Payload |
|---|---|---|---|
| `NativeTransfer` | `TwSX.Native` | `EndXfer` | A ready `System.Drawing.Image` / WPF `ImageSource` |
| `MemoryTransfer` | `TwSX.Memory` | `MemXferEvent` | Raw image chunks (`ImageMemXfer.ImageData`) |
| `MemFileTransfer` | `TwSX.MemFile` | `MemXferEvent` | Image data encoded in a file format |
| `FileTransfer` | `TwSX.File` | `FileXferEvent` | A file written by the data source |

## Common behavior

All four helpers:

1. open the data source if needed;
2. set `ICAP_XFERMECH`;
3. store the callbacks on the owning `XDsm`;
4. start acquisition with `Twain32.Acquire()`.

On a UI thread that already has a message loop, the call returns after acquisition has been
started; image data and completion then arrive through the callbacks. In a console or other
application without a message loop, `Twain32.Acquire()` runs a modal message loop and the helper
blocks until acquisition completes.

> Callbacks are stored on `XDsm`, not on `XDs`. Do not start two acquisitions on the same `XDsm`
> at the same time: the second call replaces the first one's callbacks.

Required callbacks are validated. Passing `null` for the main callback throws
`ArgumentNullException`.

## Native transfer

Native transfer is the simplest mode and returns a decoded image.

```csharp
using System.Drawing.Imaging;

source.NativeTransfer(
    result: e =>
    {
        using (var image = e.Image)
        {
            image.Save("scan.png", ImageFormat.Png);
        }
    },
    imageInfoCallback: e =>
    {
        var info = e.GetImageInfo();
        Console.WriteLine($"{info.ImageWidth}x{info.ImageLength} @ {info.XResolution} dpi");
    },
    completeCallback: () => Console.WriteLine("Acquisition completed"),
    errorCallback: e => Console.Error.WriteLine(e.Exception));
```

`EndXferEventArgs` exposes:

| Member | Description |
|---|---|
| `Image` | `System.Drawing.Image` |
| `ImageSource` | WPF `System.Windows.Media.ImageSource` |
| `CreateImage<T>(IImageFactory<T>)` | Convert through the core image pipeline |
| `Cancel` | Cancel the transfer |

`XferDoneEventArgs` exposes `GetImageInfo()` and `GetExtImageInfo(params TwEI[])`.

## Buffered memory transfer

Memory transfer delivers raw image fragments. `SetupMemXferEvent` describes the image and the
source's buffer size; `MemXferEvent` delivers each chunk.

```csharp
using System.IO;

var buffer = new MemoryStream();
try
{
    source.MemoryTransfer(
        setupCallback: e =>
        {
            Console.WriteLine(
                $"Buffer: {e.BufferSize} bytes, " +
                $"{e.ImageInfo.ImageWidth}x{e.ImageInfo.ImageLength}, " +
                $"{e.ImageInfo.PixelType}, {e.ImageInfo.Compression}");
        },
        transferCallback: e =>
        {
            var chunk = e.ImageMemXfer;
            buffer.Write(chunk.ImageData, 0, chunk.ImageData.Length);
        },
        completeCallback: () =>
        {
            // The payload is raw image data described by ImageInfo.
            // Decode it with the core IImageHandler/IImageFactory<T> pipeline
            // (see Saraff.Twain.NET Image Pipeline) or write it as a raw file.
            File.WriteAllBytes("scan.raw", buffer.ToArray());
            buffer.Dispose();
        },
        errorCallback: e =>
        {
            buffer.Dispose();
            Console.Error.WriteLine(e.Exception);
        });
}
catch
{
    // Synchronous failure before the callbacks were registered.
    buffer.Dispose();
    throw;
}
```

The stream must stay alive until `completeCallback` or `errorCallback` runs, so it is not
disposed with a `using` block around the call.

`MemXferEventArgs.ImageMemXfer` exposes `ImageData`, `BytesPerRow`, `Columns`, `Rows`,
`XOffset`, `YOffset` and `Compression`. Use these fields to place each fragment in the final
buffer.

## Memory file transfer

`MemFileTransfer` uses the same callbacks as `MemoryTransfer`, but the source sends its image in a
file format (for example JPEG or PDF) through memory. Set the desired format with
`ICAP_IMAGEFILEFORMAT` when the source supports it:

```csharp
source.GetCapability<TwFF>(TwCap.ImageFileFormat).Set(TwFF.Jfif);
```

```csharp
var file = File.Create("scan.jpg");
try
{
    source.MemFileTransfer(
        setupCallback: e => Console.WriteLine($"{e.ImageInfo.ImageWidth}x{e.ImageInfo.ImageLength}"),
        transferCallback: e => file.Write(e.ImageMemXfer.ImageData, 0, e.ImageMemXfer.ImageData.Length),
        completeCallback: () => file.Dispose(),
        errorCallback: e =>
        {
            file.Dispose();
            Console.Error.WriteLine(e.Exception);
        });
}
catch
{
    file.Dispose();
    throw;
}
```

The file stream must stay open until the transfer completes; it is disposed by the callbacks, not
by a `using` block around the call.

The bytes are already encoded, so they can be written to a file without decoding.

## Disk file transfer

`FileTransfer` lets the data source write the file itself. Choose the file name in
`SetupFileXferEvent`; the source reports the produced file in `FileXferEvent`.

```csharp
using System.IO;

var directory = Path.Combine(Path.GetTempPath(), "twain-scans");
Directory.CreateDirectory(directory);

source.FileTransfer(
    setupCallback: e =>
    {
        e.FileName = Path.Combine(directory, $"scan-{Guid.NewGuid():N}.jpg");
    },
    transferCallback: e =>
    {
        Console.WriteLine(
            $"Saved {e.ImageFileXfer.FileName} ({e.ImageFileXfer.Format})");
    },
    completeCallback: () => Console.WriteLine("Acquisition completed"),
    errorCallback: e => Console.Error.WriteLine(e.Exception));
```

`SetupFileXferEventArgs.FileName` is writable. `FileXferEventArgs.ImageFileXfer` exposes the final
`FileName` and `Format`.

## Callback reference

| Helper | Setup callback | Transfer callback | Image info | Complete | Error |
|---|---|---|---|---|---|
| `NativeTransfer` | — | `EndXferEventArgs` | `XferDoneEventArgs` | `Action` | `AcquireErrorEventArgs` |
| `MemoryTransfer` | `SetupMemXferEventArgs` | `MemXferEventArgs` | `XferDoneEventArgs` | `Action` | `AcquireErrorEventArgs` |
| `MemFileTransfer` | `SetupMemXferEventArgs` | `MemXferEventArgs` | `XferDoneEventArgs` | `Action` | `AcquireErrorEventArgs` |
| `FileTransfer` | `SetupFileXferEventArgs` | `FileXferEventArgs` | `XferDoneEventArgs` | `Action` | `AcquireErrorEventArgs` |

All callbacks except the main result/setup/transfer callback are optional.

## Acquisition lifecycle

```mermaid
sequenceDiagram
    participant App as Application
    participant Ds as XDs
    participant Dsm as XDsm
    participant T as Twain32
    participant DS as Data Source

    App->>Ds: NativeTransfer(result, ...)
    Ds->>T: OpenDataSource()
    Ds->>T: Capabilities.XferMech.Set(Native)
    Ds->>Dsm: store callbacks
    Ds->>T: Acquire()
    T->>DS: EnableDS
    DS-->>T: XferReady
    T-->>Dsm: EndXfer
    Dsm-->>App: result callback
    T-->>Dsm: XferDone
    Dsm-->>App: imageInfo callback
    T-->>Dsm: AcquireCompleted
    Dsm-->>App: complete callback
```

## Multi-page and ADF

For an automatic document feeder, enable the feeder and let the source deliver several transfers:

```csharp
source
    .GetCapability<bool>(TwCap.FeederEnabled).Set(_ => true).DataSource
    .GetCapability<bool>(TwCap.AutoFeed).Set(_ => true).DataSource;
```

Whether the source sends one `EndXfer` per page or a single multi-page file depends on the
source, the transfer mode and `ICAP_XFERCOUNT`. For multi-page TIFF or PDF, `FileTransfer` or
`MemFileTransfer` is usually the better choice.

## Threading and lifetime

* Run acquisition on the same thread that owns the TWAIN session (normally the UI/STA thread).
* Do not dispose the owning `XDsm` until the callbacks have completed.
* In a WinForms/WPF application, keep `XDsm` in a field for the form lifetime. Do not wrap the
  transfer call in a `using` block that disposes the manager immediately after the helper returns.
* The transfer helpers do not implement cancellation themselves; the source UI and the
  `Cancel` property on the event arguments control cancellation.
* TWAIN errors are delivered through `AcquireErrorEventArgs.Exception` and through
  `TwainException` thrown by `Open()` in some failure cases.
