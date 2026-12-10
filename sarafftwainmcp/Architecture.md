---
layout: default
title: Saraff.Twain.Mcp - Architecture
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# Architecture

The server is a small host around three TWAIN providers. MCP tools do not talk to a driver
directly: they resolve a provider and a device, call the provider, then turn the result into MCP
content and saved files.

## Projects

| Project | Target frameworks | Role |
|---|---|---|
| `Saraff.Twain.Mcp` | `net8.0`, `net8.0-windows` | MCP stdio server, tools, resource handler, DI composition. |
| `Saraff.Twain.Mcp.Core` | `net8.0` | Models, provider contract, backend manager, image pipeline, output store, FFmpeg encoder, camera preview matcher. |
| `Saraff.Twain.Mcp.Twain.Aux` | `net8.0-windows` | Out-of-process provider built on `Saraff.Twain.Aux`. |
| `Saraff.Twain.Mcp.Twain.Win32` | `net8.0-windows` | In-process provider built on `Saraff.Twain`. |
| `Saraff.Twain.Mcp.Twain.TwainX` | `net8.0` | In-process provider built on `Saraff.TwainX`. |
| `Saraff.Twain.Mcp.Host` | `net48`, `net8.0-windows` | Aux host executable, x86 and x64. |
| `Saraff.Twain.Mcp.Tool` | `net8.0`, `net10.0` | .NET tool launcher `saraff-twain-mcp` and NuGet packaging. |
| `Saraff.Twain.Mcp.Tests` | test project | xUnit tests for core behavior and backend resolution. |

`Saraff.Twain.Mcp.csproj` references the Core and TwainX projects always, and the Aux and Win32
projects only for `net8.0-windows` under the `TWAIN_AUX` constant. This is why the Linux build has
only the `twainx` provider.

## Composition

`Program.cs` creates a `HostApplicationBuilder`, configures logging to stderr and registers:

* `OutputStore` and `ImagePipeline` as singletons;
* `FfmpegVideoEncoder` as `IVideoEncoder`;
* `TwainXProviderOptions` from `SARAFF_TWAINX_DSM_PATH`;
* `TwainXDeviceProvider`;
* on Windows: `AuxProviderOptions` and `AuxTwainProvider`, plus `Win32ProviderOptions` and
  `Win32DeviceProvider`;
* `CaptureBackendManager`;
* the MCP server with stdio transport, the `resources/read` handler and tools from the assembly.

Provider registration order is `twainx`, `aux`, `win32`, but selection is explicit as described in
[Backends](./Backends.md). `auto` prefers `aux` on Windows when a host exists.

## Request flow

```mermaid
sequenceDiagram
    participant C as MCP client
    participant S as stdio server
    participant T as CaptureTools
    participant B as CaptureBackendManager
    participant P as Provider
    participant D as TWAIN DS
    participant O as OutputStore

    C->>S: tools/call scanner_scan
    S->>T: ScanAsync(request)
    T->>B: ResolveDeviceAsync(deviceId, Scanner)
    B->>P: ListDevicesAsync
    P->>D: open source / enumerate
    D-->>P: devices
    B-->>T: provider + device
    T->>P: ScanAsync(ScanRequest)
    P->>D: capabilities + acquire
    D-->>P: image bytes
    P->>O: Save encoded page
    O-->>P: file id
    P-->>T: ScanResult
    T-->>S: text + inline images / resource links
    S-->>C: CallToolResult
```

For every capture tool:

1. The tool validates parameters and resolves a provider and device.
2. A provider performs acquisition and returns encoded pages, a video result or a doctor report.
3. The tool applies response-level delivery rules. Provider results never contain MCP content blocks.
4. `OutputStore` is used only when `saveToDisk=true`; it assigns ids and validates files later.

## Provider contract

Every provider implements `ITwainDeviceProvider`:

```csharp
public interface ITwainDeviceProvider : IAsyncDisposable
{
    string Backend { get; }
    bool IsAvailable { get; }

    Task<IReadOnlyList<CaptureDeviceInfo>> ListDevicesAsync(
        bool includeCameras,
        CancellationToken cancellationToken = default);

    Task<ScanResult> ScanAsync(
        ScanRequest request,
        CancellationToken cancellationToken = default);

    Task<ScanResult> CapturePhotoAsync(
        ScanRequest request,
        CancellationToken cancellationToken = default);

    Task<CameraRecordResult> RecordPreviewAsync(
        CameraRecordRequest request,
        CancellationToken cancellationToken = default);

    Task<DoctorInfo> GetDoctorInfoAsync(
        CancellationToken cancellationToken = default);
}
```

The provider owns TWAIN details. It may apply capabilities, choose a transfer mode, discover
cameras, encode frames and save files, but it does not decide how MCP content is delivered.

## The three providers

### `aux`

`AuxTwainProvider` keeps one `TwainAuxClient` and serializes operations with a semaphore. It opens
the DSM on demand, selects a source by index, opens it, applies scanner capabilities, then calls
`AcquireAsync` with the requested transfer mode. Native and TIFF results arrive through
`TransferCompleted`; a result can expose bytes directly, a `System.Drawing.Image` or a file path.
The provider prefers `result.Data`, then a PNG-encoded image, then the file contents.

Only one operation runs at a time. Preview capture uses a single acquisition with
`XferCount = -1`, collects frames until the requested count or a deadline, then cancels the
transfer. Cleanup has a short timeout; if the host cannot cancel or close a stuck driver, the
provider kills the transport and recreates the client on the next call.

The host is a separate process built on `Saraff.Twain.Aux.Host`. It owns the STA thread, the DSM and
the `Twain32` object. This isolates driver faults from the MCP process and, when an x86 host is
selected, allows an x86 source to be used from an x64 server.

### `win32`

`Win32DeviceProvider` owns a `Twain32Worker` with a dedicated STA thread and a queue. Every TWAIN
call runs on that thread. `Acquire()` starts a WinForms message loop, so the worker processes
messages and raises transfer events on the same thread. The provider collects `EndXfer` images,
converts them to PNG, and stops when the page limit is reached, an error occurs, the source is
disabled or cancellation is requested.

The session is disposed after each acquisition instead of being reused. This avoids carrying a
legacy message filter or a WinForms loop into the next call. Device enumeration is a separate
operation on the same worker.

`win32` is intentionally minimal: it does not apply DPI, color, feeder or duplex capabilities and
always acquires without the driver UI. Use it for cameras and DirectX data sources where direct
in-process access is more reliable.

### `twainx`

`TwainXDeviceProvider` uses a worker thread with a `TwainX` session. On Windows the thread is STA and
a Win32 message pump runs when the queue is idle; on other platforms the queue runs without a pump.
Acquisition uses the synchronous `Acquire()` API plus the library events `EndXfer`,
`AcquireCompleted`, `AcquireError` and `TwainStateChanged`. The provider waits for completion with a
deadline (`AcquisitionTimeoutMs`, five minutes by default) while pumping messages and checking
cancellation.

`twainx` applies capabilities only when the source reports `Set` support, and reports other
capability failures as warnings. Camera preview recording is deliberately different: it performs one
single-frame acquisition per frame with a delay of `1000 / fps` milliseconds, because a continuous
preview transfer is not reliable through this provider.

## Camera discovery and preview matching

Camera discovery is provider-independent in concept:

1. Open the source and check `FileSystem.IsSupported`.
2. Change to `/` and enumerate entries.
3. Keep `Camera`, `CameraTop` and `CameraBottom` entries.
4. Collect `CameraPreview` entries.
5. Match previews to cameras by device group mask and path.

`CameraPreviewMatcher` is conservative. A preview is assigned only when the mask identifies exactly
one camera. Ambiguous masks are not assigned, and a preview whose path and mask point to different
cameras is not assigned. This prevents a camera from being marked as having video when the driver's
file system metadata is inconsistent.

If a source has at least one camera entry, it is reported as a camera rather than a scanner. A
source without camera entries is reported as a scanner even if its name suggests a camera.

## Image pipeline

`ImagePipeline` uses ImageSharp 2.1.13:

* decode the source bytes;
* if TIFF output is requested and the source is already TIFF, pass the original bytes through;
* otherwise re-encode as PNG, JPEG or TIFF;
* return bytes, MIME type, width and height.

`DownscaleToFit` exists in the core library and is covered by tests, but the public MCP tools do not
resize images. Inline delivery is bounded by bytes, not by dimensions, so the capture keeps its
original resolution.

## Output store

`OutputStore` is the security boundary for saved artifacts:

* ids are random 128-bit values, not paths;
* only ids issued by this process are valid;
* the store re-checks size and SHA-256 before serving bytes;
* paths are sanitized and must stay inside the root directory;
* symlinks, reparse points and non-regular directories are rejected;
* reads are bounded by a caller-supplied byte limit.

The store intentionally does not scan the output directory on startup. Old files remain, but old ids
do not survive a restart. This keeps id lookup deterministic and prevents a local file from becoming
a valid artifact just because it has a matching file name.

## MCP delivery

`CaptureTools` is the only place that creates MCP content blocks:

* a JSON text block with the summary;
* inline `ImageContentBlock` for small PNG/JPEG pages;
* `ResourceLinkBlock` for saved artifacts;
* `IsError = true` for failures.

`CaptureResources` implements `resources/read` for `capture://artifact/<id>`. It validates the URI
shape, checks the 32 MiB limit and returns a blob with the original MIME type. The server does not
need a resource list: tools return links, and clients read those links.

## Threading and lifecycle

| Component | Threading |
|---|---|
| MCP server and tools | Async task pool; no TWAIN calls. |
| `aux` client | Serialized calls under a semaphore; host owns STA. |
| `win32` | Single STA worker thread with a WinForms message loop. |
| `twainx` | Single worker thread; STA and message pump on Windows. |
| `OutputStore` | Thread-safe dictionary and asynchronous file reads. |
| FFmpeg | External process; waits asynchronously and kills the process tree on cancellation. |

Cancellation flows from the MCP request to the provider. Provider cleanup uses short timeouts so a
stuck driver does not block server shutdown. On disposal, providers stop their worker, close sources
and dispose the DSM on the owning thread.

## Tests

The test project covers:

* backend selection by device id and missing-backend errors;
* output store round-trips, path traversal rejection and replaced-file rejection;
* PNG/JPEG encoding, TIFF re-encoding and TIFF pass-through;
* `DownscaleToFit`;
* camera preview matching, including ambiguous and conflicting metadata;
* FFmpeg's empty-frame error path.

Hardware-dependent presentation and vendor-driver behavior are not covered by unit tests; use
`capture_doctor` and a real device for those.
