---
layout: default
title: Saraff.Twain.Mcp - Tools
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# MCP tools

The server exposes six tools and one resource pattern. Every tool returns an MCP content list that
starts with a JSON text block; image and video payloads follow as inline image blocks or resource
links.

The exact JSON property casing matches the server. Most tool results use PascalCase for the summary
fields, while `capture_list_devices` devices, `camera_record_video` results and `capture_get_file`
errors use lowercase fields. Null fields are omitted.

## `capture_list_devices`

Lists TWAIN scanners and cameras. Cameras are discovered through `DAT_FILESYSTEM`; video support is
reported separately.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `kind` | string | `all` | `all`, `scanner` or `camera`. Any other value matches nothing. |
| `backend` | string | `auto` | Lowercase `auto` or `all` queries every available provider. Any other value selects exactly one backend and fails if it is unavailable. |

`auto` and `all` behave the same here: both query every available provider. Duplicate devices are
removed by kind, name, source index and camera path. For a camera the surviving entry prefers
`win32`; for a scanner it prefers `aux`; `twainx` is the fallback.

Result:

```json
{
  "devices": [
    {
      "Id": "scanner:aux:0",
      "kind": "scanner",
      "Backend": "aux",
      "Name": "Epson Perfection V39",
      "SourceIndex": 0,
      "HasPreview": false,
      "VideoSupported": false,
      "Bitness": "x64",
      "IsTwain2Compatible": true
    },
    {
      "Id": "camera:win32:0:1",
      "kind": "camera",
      "Backend": "win32",
      "Name": "Saraff DirectX DS",
      "SourceIndex": 0,
      "HasPreview": true,
      "VideoSupported": true,
      "IsTwain2Compatible": false
    }
  ]
}
```

`CameraPath` and `PreviewPath` are included for cameras when the driver reports them.
`VideoSupported` is true only for a camera with a preview entry.

## `scanner_scan`

Acquires one or more pages from a TWAIN scanner and returns PNG/JPEG images or a TIFF file.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `deviceId` | string | first scanner | A device id such as `scanner:aux:0`. The prefix selects the provider. |
| `dpi` | number | `300` | Requested X/Y resolution. Ignored by `win32`. |
| `colorMode` | string | `color` | `color`, `gray`/`grayscale` or `bw`/`blackandwhite`/`black-white`. Ignored by `win32`. |
| `duplex` | bool | `false` | Requests duplex acquisition. Ignored by `win32`. |
| `feeder` | bool | `false` | Enables the automatic document feeder. Ignored by `win32`. |
| `maxPages` | int | `1` | Clamped to 1-100 by the server. |
| `format` | string | `png` | `png`, `jpeg`/`jpg`, or `tiff`/`tif`. |
| `transfer` | string | `native` | `native`, `memory`, `memtiff`/`memorytiff`, or `multipagetiff`/`memorymultipagetiff`. Applied by `aux`; `win32` and `twainx` capture through their own event pipelines. |
| `tiffCompression` | string | none | TIFF compression name passed to `aux` native TIFF transfers. |
| `showUi` | bool | `false` | Shows the driver UI where the backend supports it. Ignored by `win32`, which always acquires without UI. |
| `saveToDisk` | bool | `true` | Saves capture files and enables resource links and later `capture_get_file` calls. |

Response summary:

| Field | Meaning |
|---|---|
| `Success` | `true` when at least one page was delivered to the client. |
| `Backend` | `aux`, `win32` or `twainx`. |
| `PageCount` | Pages reported by the provider. |
| `ElapsedMs` | Acquisition time in milliseconds. |
| `TiffFileId` | Saved multi-page TIFF id when the provider returned one. |
| `Warning` | Capability or cleanup warnings; not fatal. |
| `ErrorCode`, `ErrorMessage` | Failure details when no page is available. |
| `undeliveredPageCount` | Pages that could not be inlined or linked. |
| `pages` | Per-page metadata, see below. |

Page metadata:

| Field | Meaning |
|---|---|
| `PageIndex` | Zero-based delivered page index. |
| `Width`, `Height` | Pixel dimensions after encoding. |
| `MimeType` | `image/png`, `image/jpeg` or `image/tiff`. |
| `FileId` | Saved file id when `saveToDisk=true`, otherwise absent. |
| `delivery` | `inline`, `resource` or `unavailable`. |

Delivery rules:

1. PNG and JPEG pages are inlined while the total inline budget for the response is not exceeded.
2. A page that does not fit the inline budget is returned as a `capture://artifact/<id>` resource
   link when it was saved and is at most 32 MiB.
3. TIFF is never inlined; it is delivered as a resource link.
4. If no content can be delivered, the tool returns `Success: false` with
   `ErrorCode: "capture_not_delivered"` and `IsError: true`.

The inline budget defaults to 8 MiB and is configured by `SARAFF_TWAIN_MCP_MAX_INLINE_MB` in the
range 1-128 MiB. It applies to the original encoded bytes in one response.

## `camera_capture_photo`

Captures a single image from a TWAIN camera. Cameras are selected through the TWAIN file system.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `deviceId` | string | first camera | A device id such as `camera:win32:0:1`. |
| `format` | string | `png` | `png`, `jpeg`/`jpg`, or `tiff`/`tif`. |
| `saveToDisk` | bool | `true` | Saves the image and enables resource delivery. |

The response uses the same summary and delivery rules as `scanner_scan`. With `aux`, a camera that
has a preview entry is captured from the preview first and falls back to the still camera path if
preview capture fails.

## `camera_record_video`

Records a short MP4 from the TWAIN camera preview stream. A camera without a preview entry fails
with `camera_preview_not_supported`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `deviceId` | string | first camera | A device id such as `camera:win32:0:1`. |
| `seconds` | int | `5` | Clamped to 1-60 seconds. |
| `fps` | int | `10` | Clamped to 1-30 frames per second. |
| `saveToDisk` | bool | `true` | Must be `true`; a request with `false` returns `video_save_to_disk_required` before the camera is opened. |

The recording is capped at 300 frames. `aux` and `win32` collect a preview series in one acquisition;
`twainx` performs repeated single-frame preview acquisitions with a delay derived from `fps`.

Result:

```json
{
  "success": true,
  "backend": "win32",
  "frameCount": 50,
  "actualFps": 10,
  "durationMs": 5000,
  "videoFileId": "2c7a4f0b9d8e4a1c6b3d5e7f90123456",
  "warning": null
}
```

On success the result text block is followed by a video resource link with MIME type `video/mp4`.
The MP4 is encoded by FFmpeg with `libx264`, `yuv420p` and `+faststart`.

## `capture_get_file`

Returns a previously saved capture by its file id. The id is 32 lowercase hex characters and is
valid until the server restarts. It is not a path on disk.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | A `FileId`, `TiffFileId` or `VideoFileId` returned by a capture tool. |

Delivery:

* PNG and JPEG up to the inline budget are returned as inline images.
* A saved file up to 32 MiB is returned as a `capture://artifact/<id>` resource link.
* Larger files fail with `capture_too_large`.
* Unknown, expired or modified files fail with `capture_not_found`.

The response text block contains:

```json
{
  "id": "8f3c9e2a7b1d4c6e9a0f2b3c4d5e6f70",
  "mimeType": "image/png",
  "size": 483920
}
```

## `capture_doctor`

Reports the active backend, DSM path, available devices and camera preview support.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `backend` | string | `auto` | `auto` uses the configured provider, including the automatic selection rules. Any other value selects that backend explicitly. |

In `auto` mode, `capture_doctor` inspects the configured provider. On Windows the automatic choice
prefers `aux` when its host is available, then `twainx`, then any available provider. Use an explicit
`backend` value to inspect `win32` or another provider.

Result:

```json
{
  "Platform": "windows",
  "Backend": "aux",
  "BackendAvailable": true,
  "HostPath": "C:\\tools\\saraff-twain\\hosts\\x64\\Saraff.Twain.Mcp.Host.exe",
  "DsmPath": "C:\\Windows\\system32\\TWAINDSM.dll",
  "FileSystemSupported": true,
  "devices": [
    {
      "Id": "camera:aux:0:1",
      "kind": "camera",
      "Backend": "aux",
      "Name": "Saraff DirectX DS",
      "HasPreview": true,
      "VideoSupported": true
    }
  ],
  "Warnings": []
}
```

`HostPath` is set for `aux`; `DsmPath` is reported by the provider when known. `Warnings` contains
host, DSM, camera discovery, or capability problems that did not abort the inspection.

## MCP resources

Capture links use the URI pattern:

```text
capture://artifact/<32 hex id>
```

A client can call MCP `resources/read` for that URI. The server returns one blob with the original
MIME type and bytes, up to 32 MiB. Larger artifacts are rejected with an invalid-params protocol
error; an unknown id returns resource-not-found. The tools themselves produce the links, so a client
does not need to enumerate resources.

## Error handling

Capture tools return `IsError: true` and a JSON text block when the operation fails. Error codes are
stable strings suitable for client logic:

| Error code | Tool | Meaning |
|---|---|---|
| `video_save_to_disk_required` | `camera_record_video` | Recording requires `saveToDisk=true`. |
| `camera_preview_not_supported` | `camera_record_video` | The camera has no TWAIN preview entry. |
| `preview_capture_failed` | `camera_record_video` | The preview stream produced no frames. |
| `video_encoding_failed` | `camera_record_video` | FFmpeg did not produce an MP4. |
| `ffmpeg_not_found` | `camera_record_video` | FFmpeg is not on `PATH` and `SARAFF_TWAIN_MCP_FFMPEG` is unset or invalid. |
| `ffmpeg_failed` | `camera_record_video` | FFmpeg exited with an error. |
| `capture_not_delivered` | scan, photo | No page could be inlined or linked. |
| `capture_not_found` | `capture_get_file` | The id is unknown, expired or the file changed. |
| `capture_too_large` | `capture_get_file` | The file exceeds the 32 MiB resource limit. |
| `no_images` | scan, photo | The source returned no image. |
| `camera_capture_failed` | photo (`aux`) | The camera returned no image. |

Exceptions that do not have a dedicated code are returned as:

```json
{
  "success": false,
  "error": "The scanner returned no readable image data."
}
```

The same `backend` string is accepted by `capture_list_devices`, `capture_doctor` and implicitly by
device ids. A device id always takes precedence over the configured backend.
