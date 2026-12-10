---
layout: default
title: Saraff.Twain.Mcp - Troubleshooting
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# Troubleshooting

Start with `capture_doctor`, then `capture_list_devices`. They separate a missing backend from a
missing DSM, a missing host and a driver that does not enumerate devices.

## Diagnostic sequence

1. Call `capture_doctor` with `backend: "auto"`. Read `BackendAvailable`, `HostPath`, `DsmPath`,
   `FileSystemSupported` and `Warnings`.
2. Call `capture_doctor` with the backend you intend to use, for example `"win32"`. This bypasses the
   automatic choice.
3. Call `capture_list_devices` with `backend: "all"` to see every provider's devices and their ids.
4. Use the full device id in the capture call so the provider is unambiguous.
5. Check the MCP client's stderr log for server logs; the protocol itself uses stdout.

## Backend and provider errors

| Symptom | Likely cause | Fix |
|---|---|---|
| `TWAIN backend is not available: aux` | The Linux build has only `twainx`, or the backend name is wrong. | Use `twainx` on Linux. Use `auto`, `aux`, `win32` or `twainx` exactly. |
| `No TWAIN provider is available.` | No provider is registered for the platform. | Run the Windows build for `aux`/`win32`; run the `net8.0` build with a DSM for `twainx`. |
| `win32` works but `auto` uses another backend | `auto` prefers `aux` when a host exists. | Set `SARAFF_TWAIN_MCP_SCANNER_BACKEND=win32`. |
| Device id from a list is rejected | The id belongs to another backend or has an invalid index. | Use the id exactly as returned; the `:aux:`, `:win32:` or `:twainx:` segment selects the provider. |
| `Device was not found: ...` | The device disappeared, the id is stale, or enumeration failed. | List devices again and use the new id. |
| `No device of kind Scanner was found.` | The provider reports only cameras or no devices. | Try `capture_list_devices` with `kind: "all"` and inspect `backend`. |
| `The selected device is not a scanner.` | A camera id was passed to `scanner_scan`. | Use `camera_capture_photo` for cameras. |
| `The selected device is not a camera.` | A scanner id was passed to a camera tool. | Use `scanner_scan` for scanners. |

Explicit backend names are matched case-insensitively, but the merge modes `auto` and `all` must be
lowercase. Device ids are matched case-insensitively for lookup, but the backend segment must still
be one of the known names.

## Aux host problems

| Symptom | Cause | Fix |
|---|---|---|
| `Aux host was not found...` | No host executable under the configured directories. | Run `scripts/build-hosts.ps1`, or point `SARAFF_TWAIN_MCP_HOST` / `SARAFF_TWAIN_MCP_HOST_DIR` at a host. |
| `No Aux host could be started.` | Every candidate failed to launch. | Check the inner exceptions, the host bitness and the runtime. |
| Host starts but the device is missing | The host bitness does not match the source bitness. | Set `SARAFF_TWAIN_MCP_HOST_BITNESS=x86` or `x64`, or install both hosts. |
| `net8` host fails to start | .NET 8 Desktop Runtime is missing. | Install the Desktop Runtime or use the `net48` fallback. |
| `net48` host is used unexpectedly | `hosts` is missing or empty. | Build the `net8` hosts and keep them in `hosts`; it is searched before `hosts-net48`. |
| DirectX camera raises `AcquireError` without an image | The `net48` host delivered callbacks from another thread. | Use the `net8` host, or use the `win32` backend. |
| Aux hangs after a driver fault | A stuck driver cannot service Cancel/Close on its STA. | The provider kills the transport after its cleanup timeout and recreates the client on the next call. Restart the MCP server if the process remains stuck. |

The host search order is `SARAFF_TWAIN_MCP_HOST`, then `SARAFF_TWAIN_MCP_HOST_DIR`
(`<server>/hosts`), then `SARAFF_TWAIN_MCP_HOST_DIR_NET48` (`<server>/hosts-net48`). Setting
`SARAFF_TWAIN_MCP_HOST` disables the other directories.

## No devices at all

* Confirm that the driver is installed and visible in a normal TWAIN application.
* Confirm the server bitness matches the data source, or use `aux` with a matching host bitness.
* On Windows, check `SARAFF_TWAIN_DSM_PATH` when the DSM is not in the default location.
* On Linux, check `SARAFF_TWAINX_DSM_PATH` and confirm that a TWAIN data source exists.
* Run from an interactive desktop session. A service in Session 0 without impersonation cannot use
  most TWAIN drivers.
* Some drivers open a selection dialog or fail when no device is connected. `capture_doctor` usually
  reports the resulting warning.

`FileSystemSupported: false` means camera discovery did not confirm the TWAIN file system. The
`win32` backend reports it only when it actually finds a camera; `aux` and `twainx` report whether
the source exposes the file system. Scanners can still work when this value is false; cameras will
not be discovered.

## Camera discovery problems

* A camera that does not expose `Camera`, `CameraTop` or `CameraBottom` entries is reported as a
  scanner.
* A camera without a `CameraPreview` entry has `videoSupported: false` and can only take photos.
* Preview matching is strict: ambiguous device group masks or conflicting path/mask metadata leave
  the preview unassigned. This is deliberate and prevents the wrong preview from being used.
* On Windows, prefer `win32` for the Saraff DirectX DS. On Linux, camera support depends on the DSM
  and data source; scanner-only SANE setups are common.
* With `backend=auto`, a camera from the merged list may have a `:win32:` id. That id selects
  `win32` even when the configured provider is `aux`.

## Camera photo and video problems

| Error or symptom | Cause | Fix |
|---|---|---|
| `camera_preview_not_supported` | No preview entry was matched to the camera. | Use `camera_capture_photo`, or install a driver that exposes a preview stream. |
| `preview_capture_failed` | The preview stream produced no frames. | Check the driver, close other applications using the camera and retry. |
| `video_save_to_disk_required` | `saveToDisk` was false. | Pass `saveToDisk: true`. |
| `ffmpeg_not_found` | FFmpeg is not on `PATH` and `SARAFF_TWAIN_MCP_FFMPEG` is invalid. | Install FFmpeg or set the full executable path. |
| `ffmpeg_failed` | FFmpeg rejected the frames or the output path. | Read the error text; verify FFmpeg works with PNG input and `libx264`. |
| Recording is shorter than requested | The driver delivered fewer preview frames than `seconds * fps`. | Reduce `fps` or `seconds`; check the warning in the result. |
| Video is not returned inline | MP4 is always a resource link. | Read `capture://artifact/<id>` with `resources/read`. |
| Camera error on `twainx` with DirectX DS | The DirectX DS camera callback is unreliable through `Saraff.TwainX`. | Use `win32` or `aux` with the `net8` host. |

The recording is capped at 300 frames and `fps` is clamped to 1-30. The real frame rate is limited by
the driver and by how fast preview frames arrive.

## Delivery and storage problems

| Symptom | Cause | Fix |
|---|---|---|
| `capture_not_delivered` | No page fit the inline budget and no saved resource was available. | Set `saveToDisk=true`, reduce pages or raise `SARAFF_TWAIN_MCP_MAX_INLINE_MB`. |
| `capture_too_large` | The file exceeds the 32 MiB resource read limit. | Scan at a lower DPI, use JPEG, or reduce the page size. |
| `capture_not_found` | The id expired after a restart, or the file was changed or removed. | Capture again in the current server session. |
| An old file id stops working | Ids live in server memory only. | Start a new capture; the file on disk is not re-registered automatically. |
| `Capture file was not found or has changed.` | Size or SHA-256 no longer match. | Do not modify capture files; capture again. |
| Output directory error at startup | The path is a file, a link or a reparse point. | Use an ordinary directory or remove the link. |
| Permission denied writing captures | The server user cannot write the root directory. | Change `SARAFF_TWAIN_MCP_OUTPUT_DIR` or fix permissions. |

The inline budget applies to original encoded bytes in one tool response. It is not a per-image
limit and it does not affect resource reads.

## Linux problems

* `SARAFF_TWAINX_DSM_PATH` must point to a loadable TWAIN 2.x DSM. A missing or wrong-architecture
  library prevents `twainx` from opening the DSM.
* A DSM alone is not enough: at least one TWAIN data source is required. A SANE bridge is a common
  way to provide one.
* `Saraff.TwainX` does not support `SelectSource()` on Linux. The provider selects by source index;
  do not expect a source selection dialog.
* The Linux build does not contain `aux` or `win32`. A Windows-only scanner must be accessed from a
  Windows machine.
* If the process cannot open the DSM, `capture_doctor` with `backend: "twainx"` reports the error in
  `Warnings`.

## MCP client problems

* The server must speak MCP on stdout. A wrapper that prints a banner, a shell prompt or FFmpeg output
  to stdout corrupts the protocol. Server logs already go to stderr.
* Use an absolute path to the server executable, or make sure `saraff-twain-mcp` is on the client's
  `PATH`.
* Environment variables are read by the server process. Restart the MCP server after changing any
  variable.
* `dnx` needs the .NET 10 SDK. If `dnx` is unavailable, install the .NET 10 SDK or use the .NET tool
  or a release archive.
* When the client reports a tool timeout, check whether the driver is showing a modal UI or waiting
  for a user action. `win32` always hides the UI; `aux` and `twainx` honor `showUi`.
* `twainx` uses a five-minute acquisition deadline. A source that never completes produces
  `Timed out waiting for TWAIN acquisition to finish.`

## What to include in a bug report

* The server version and how it was installed (tool, `dnx`, archive or source).
* The operating system, process bitness and the selected backend.
* The full `capture_doctor` output, including `Warnings`.
* The device list entry and the exact tool arguments.
* The complete error text and the relevant stderr lines.
* Whether the same device works in a normal TWAIN application.
