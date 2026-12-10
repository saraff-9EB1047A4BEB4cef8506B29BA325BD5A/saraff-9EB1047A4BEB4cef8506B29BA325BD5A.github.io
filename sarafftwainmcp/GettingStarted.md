---
layout: default
title: Saraff.Twain.Mcp - Getting Started
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# Getting Started

This page takes you from installation to the first scan, photo and video.

## Prerequisites

* An MCP client that can start a stdio server (Claude Desktop, VS Code, Kilo, Cursor or another
  MCP-compatible host).
* A TWAIN data source manager and at least one TWAIN data source (scanner or camera driver).
* **Windows**: the `aux` host needs the .NET 8 Desktop Runtime for the `net8.0-windows` variant,
  or .NET Framework 4.8 for the `net48` fallback. The `win32` backend runs in the server process.
* **Linux**: a TWAIN 2.x DSM such as `libtwaindsm.so` plus a TWAIN data source, commonly provided
  by a SANE bridge. Linux uses the `twainx` backend only.
* **.NET runtime**: .NET 8 or later for the tool launcher. `dnx` requires the .NET 10 SDK.
* **FFmpeg**: required only for `camera_record_video`. Put `ffmpeg` on `PATH` or set
  `SARAFF_TWAIN_MCP_FFMPEG`.

## Install

### .NET tool

```powershell
dotnet tool install --global Saraff.Twain.Mcp
saraff-twain-mcp
```

Update later with:

```powershell
dotnet tool update --global Saraff.Twain.Mcp
```

### dnx (no installation)

```powershell
dnx Saraff.Twain.Mcp --yes
```

Pin a version when the client should not follow the latest package:

```powershell
dnx Saraff.Twain.Mcp@0.2.0 --yes
```

### Release archive

Download `saraff-twain-mcp-<version>-win-x64.zip` or
`saraff-twain-mcp-<version>-linux-x64.tar.gz` from the GitHub release. The Windows archive contains
the self-contained server and the `hosts` and `hosts-net48` directories for the `aux` backend.

### From source

```powershell
dotnet restore Saraff.Twain.Mcp.slnx
dotnet build Saraff.Twain.Mcp.slnx
powershell -ExecutionPolicy Bypass -File .\scripts\build-hosts.ps1
```

Use the .NET 10 SDK to build the `.slnx` solution. See [Building and Releasing](./Building.md).

## Connect the MCP client

### Windows executable

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "C:\\path\\to\\Saraff.Twain.Mcp.exe",
      "env": {
        "SARAFF_TWAIN_MCP_HOST_DIR": "C:\\path\\to\\hosts",
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto"
      }
    }
  }
}
```

When the executable sits next to `hosts` or `hosts-net48`, the host directories are found
automatically and `SARAFF_TWAIN_MCP_HOST_DIR` can be omitted.

### .NET tool

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "saraff-twain-mcp",
      "args": [],
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto"
      }
    }
  }
}
```

### dnx

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "dnx",
      "args": ["Saraff.Twain.Mcp", "--yes"],
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto"
      }
    }
  }
}
```

### Linux

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "/opt/saraff-twain/Saraff.Twain.Mcp",
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "twainx",
        "SARAFF_TWAINX_DSM_PATH": "/usr/lib/x86_64-linux-gnu/libtwaindsm.so"
      }
    }
  }
}
```

The server writes logs to stderr. Keep stdout for the MCP protocol; do not wrap the command in a
shell that prints a banner to stdout.

## First session

### 1. Check the backend

Call `capture_doctor` with no arguments. The result reports the configured backend, whether it is
available, the DSM path, the host path, camera preview support and any warnings.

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

### 2. List devices

Call `capture_list_devices`:

```json
{
  "kind": "all",
  "backend": "auto"
}
```

`backend: "auto"` merges the devices of every available provider and removes duplicates. For
cameras the deduplicated entry prefers `win32`, for scanners it prefers `aux`.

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

Use the exact `id` in later calls. The id prefix selects the provider.

### 3. Scan a page

```json
{
  "deviceId": "scanner:aux:0",
  "dpi": 300,
  "colorMode": "color",
  "feeder": false,
  "duplex": false,
  "maxPages": 1,
  "format": "png",
  "transfer": "native",
  "showUi": false,
  "saveToDisk": true
}
```

A successful response starts with a text block containing the result summary and is followed by
inline PNG/JPEG images and/or resource links. Null fields are omitted.

```json
{
  "Success": true,
  "Backend": "aux",
  "PageCount": 1,
  "ElapsedMs": 4210,
  "undeliveredPageCount": 0,
  "pages": [
    {
      "PageIndex": 0,
      "Width": 2480,
      "Height": 3508,
      "MimeType": "image/png",
      "FileId": "8f3c9e2a7b1d4c6e9a0f2b3c4d5e6f70",
      "delivery": "inline"
    }
  ]
}
```

### 4. Capture a camera photo

```json
{
  "deviceId": "camera:win32:0:1",
  "format": "png",
  "saveToDisk": true
}
```

The response has the same shape as `scanner_scan`. With `aux`, a camera that has a preview entry is
captured from the preview first and falls back to the still camera path if preview capture fails.

### 5. Record a video

```json
{
  "deviceId": "camera:win32:0:1",
  "seconds": 5,
  "fps": 10,
  "saveToDisk": true
}
```

`camera_record_video` requires `saveToDisk=true`. It records 1-60 seconds at 1-30 fps, capped at
300 frames, encodes the frames with FFmpeg into H.264 MP4 and returns a `videoFileId`. A camera
without a preview entry returns `camera_preview_not_supported`.

### 6. Fetch a capture again

Call `capture_get_file` with a `FileId` or `VideoFileId`:

```json
{
  "id": "8f3c9e2a7b1d4c6e9a0f2b3c4d5e6f70"
}
```

The id is valid until the server restarts. It is not a file path and it is not stable across
processes. PNG and JPEG images are inlined when they fit the inline limit; TIFF, MP4 and large
images are returned as `capture://artifact/<id>` resource links.

## Where captures are stored

By default, files are written under:

```text
%LOCALAPPDATA%\Saraff.Twain.Mcp\captures\<yyyyMMdd>\
```

On Linux the same layout uses the local application data directory. Set
`SARAFF_TWAIN_MCP_OUTPUT_DIR` to choose another root. Each file name has the form
`<prefix>-<guid><extension>`; the server records its size and SHA-256 hash and rejects files that
were changed or replaced.

## Next steps

* [Tools](./Tools.md) — all parameters, result fields and error codes
* [Backends](./Backends.md) — choose `aux`, `win32` or `twainx` and control host discovery
* [Configuration](./Configuration.md) — environment variables and delivery limits
* [Troubleshooting](./Troubleshooting.md) — when a driver or backend does not cooperate
