---
layout: default
title: Saraff.Twain.Mcp
---
[All products](../)
# Saraff.Twain.Mcp

**Saraff.Twain.Mcp** is a Model Context Protocol (MCP) server for TWAIN devices. It lets an MCP
client discover scanners and cameras, scan one or more pages, take still photos and record short
MP4 clips from a camera preview stream.

The server runs as a stdio MCP server, uses the [Saraff.Twain.NET](../sarafftwain/index.md),
[Saraff.TwainX](../sarafftwainx/index.md) and [Saraff.Twain.Aux](../sarafftwainaux/index.md)
components, and ships as a NuGet .NET tool (installable with `dotnet tool` or runnable with `dnx`)
and as self-contained platform archives.

| | |
|---|---|
| **Package** | [`Saraff.Twain.Mcp`](https://www.nuget.org/packages/Saraff.Twain.Mcp/) (`DotnetTool`, `McpServer`) |
| **Version** | 0.2.0 |
| **Repository** | [Saraff.Twain.Mcp](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.Mcp) |
| **Server target frameworks** | `net8.0`, `net8.0-windows` |
| **Tool launcher** | `net8.0`, `net10.0`; command `saraff-twain-mcp` |
| **Transport** | MCP over stdio |
| **Scanner backends** | `aux`, `win32` (Windows); `twainx` (Windows/Linux) |
| **Packages** | `ModelContextProtocol` 2.4.1, `Saraff.Twain` 1.1.0, `Saraff.TwainX` 1.1.0, `Saraff.Twain.Aux` 2.1.1 |
| **Image codecs** | `SixLabors.ImageSharp` 2.1.13 |
| **Video** | External FFmpeg (H.264 MP4) |
| **License** | LGPL-3.0-or-later |

> **A camera is not a separate backend.** Cameras are discovered through the TWAIN
> `DG_CONTROL / DAT_FILESYSTEM` interface and are captured through the same provider that
> owns the data source. A camera without a `CameraPreview` entry can only produce still images.

## The model in one picture

```mermaid
flowchart LR
    subgraph Client["MCP client"]
        LLM["Assistant / agent"]
        CFG["mcp.json"]
    end

    subgraph Server["Saraff.Twain.Mcp"]
        STDIO["stdio transport"]
        TOOLS["CaptureTools<br/>6 MCP tools"]
        RES["capture://artifact/{id}<br/>resources/read"]
        MGR["CaptureBackendManager"]
        STORE["OutputStore"]
        IMG["ImagePipeline"]
        FFMPEG["FfmpegVideoEncoder"]
    end

    subgraph Providers["TWAIN providers"]
        AUX["aux<br/>out-of-proc host"]
        WIN32["win32<br/>in-proc Windows"]
        TX["twainx<br/>in-proc"]
    end

    subgraph TWAIN["TWAIN"]
        DSM["Data Source Manager"]
        DS["Scanner / camera DS"]
    end

    LLM --> CFG --> STDIO
    STDIO --> TOOLS --> MGR
    MGR --> AUX
    MGR --> WIN32
    MGR --> TX
    AUX --> DSM
    WIN32 --> DSM
    TX --> DSM
    DSM --> DS
    TOOLS --> IMG
    TOOLS --> STORE
    TOOLS --> FFMPEG
    RES --> STORE
```

`CaptureBackendManager` chooses a provider by the device id or by the configured backend.
`OutputStore` keeps every delivered file and its hash, so an MCP client can fetch the same capture
again by id while the server is running.

## Quick start

Install and run the .NET tool:

```powershell
dotnet tool install --global Saraff.Twain.Mcp
saraff-twain-mcp
```

Run without installing through `dnx` (requires the .NET 10 SDK):

```powershell
dnx Saraff.Twain.Mcp --yes
```

A typical Windows client configuration:

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "C:\\path\\to\\Saraff.Twain.Mcp.exe",
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto"
      }
    }
  }
}
```

Then ask the client to call `capture_doctor` and `capture_list_devices` before the first capture.
See [Getting Started](./GettingStarted.md) for all installation and connection options.

## MCP tools

| Tool | Purpose |
|---|---|
| `capture_list_devices` | Lists scanners and cameras, including `hasPreview` and `videoSupported`. |
| `scanner_scan` | Acquires one or more pages as PNG, JPEG or TIFF. |
| `camera_capture_photo` | Captures one still image from a camera. |
| `camera_record_video` | Records an MP4 from the TWAIN camera preview stream. |
| `capture_get_file` | Returns a saved capture by id as inline image or MCP resource link. |
| `capture_doctor` | Reports the active backend, DSM path, devices and warnings. |

Full parameter and response documentation is in [Tools](./Tools.md).

## Documentation map

### Start here

* [Getting Started](./GettingStarted.md) — install, connect, list devices, first scan
* [Tools](./Tools.md) — every tool, parameter, result field and error code
* [Backends](./Backends.md) — `aux`, `win32`, `twainx`, device ids and host discovery
* [Configuration](./Configuration.md) — environment variables, output storage and delivery limits

### Internals and maintenance

* [Architecture](./Architecture.md) — projects, request flow, threading, camera discovery and storage
* [Building and Releasing](./Building.md) — build, test, publish, package and release workflow
* [Troubleshooting](./Troubleshooting.md) — common errors and diagnostic steps

## Features

* 6 MCP tools over a stdio transport
* Scanner acquisition with DPI, color mode, ADF/feeder, duplex and page limits
* PNG, JPEG and TIFF output, including multi-page TIFF where the source provides it
* Native, memory, memory TIFF and memory multi-page TIFF transfers through `aux`
* Camera discovery through TWAIN `DAT_FILESYSTEM`
* Still photos and MP4 recording from `CameraPreview`
* Device ids that select the provider and TWAIN source explicitly
* Inline image delivery or MCP resource links, bounded by size
* Persistent capture files with SHA-256 validation and opaque ids
* `capture_doctor` for backend, DSM, host and device diagnostics
* Windows x86/x64 host selection for `aux`; Linux support through `twainx`

## Supported platforms

* **Windows**: `aux` and `win32` in a `net8.0-windows` build; `twainx` is also available.
  The `aux` host is built for x86 and x64, with `net8.0-windows` and `net48` variants.
* **Linux x64**: `twainx` only, using a TWAIN 2.x DSM such as `libtwaindsm.so`, usually with a
  SANE bridge that provides TWAIN data sources.
* **Interactive desktop**: TWAIN driver UI requires an interactive user session. A Windows
  service or Session 0 without impersonation cannot show the driver UI.
* **FFmpeg**: required only for `camera_record_video`; locate it through `PATH` or
  `SARAFF_TWAIN_MCP_FFMPEG`.

## Limitations

* `scanner_get_capabilities` and `scanner_set_capability` are not implemented; basic settings are
  passed directly to `scanner_scan`.
* Some drivers ignore `showUi=false`.
* `win32` uses source defaults for scanner capabilities and always hides the driver UI.
* `Saraff.TwainX` does not support `SelectSource()` on Linux; the provider selects the source by index.
* Video recording is a series of preview frames, so the real frame rate depends on the driver.
* A camera without a preview entry returns `camera_preview_not_supported` for video.
* Captures are stored in ordinary directories; reparse points and links are rejected.
* MCP resource reads are capped at 32 MiB; inline image delivery is capped at 8 MiB by default.
* For `aux`, use the `net8.0` host with the Saraff DirectX DS; the `net48` host can deliver TWAIN
  callbacks from another thread and produce `AcquireError` without an image.
* `Saraff.Twain`, `Saraff.TwainX` and `Saraff.Twain.Aux` are LGPL-3.0-or-later. ImageSharp 2.x is
  Apache-2.0; moving to ImageSharp 3/4 requires a commercial Six Labors license.

_If you notice an error, please let me know about it._
