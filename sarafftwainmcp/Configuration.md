---
layout: default
title: Saraff.Twain.Mcp - Configuration
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# Configuration

The server is configured entirely through environment variables passed by the MCP client. There is
no configuration file, no listening socket and no authentication layer; the client owns the process
and the stdio channel.

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `SARAFF_TWAIN_MCP_SCANNER_BACKEND` | `auto` | `auto`, `aux`, `win32` or `twainx`. |
| `SARAFF_TWAIN_MCP_HOST` | unset | Explicit `aux` host executable or directory. When set, other host directories are ignored. |
| `SARAFF_TWAIN_MCP_HOST_DIR` | `<server>/hosts` | Directory with `x86`/`x64` net8 hosts. |
| `SARAFF_TWAIN_MCP_HOST_DIR_NET48` | `<server>/hosts-net48` | Fallback directory with net48 hosts. |
| `SARAFF_TWAIN_MCP_HOST_BITNESS` | `auto` | `auto`, `x86` or `x64` host selection inside a host directory. |
| `SARAFF_TWAIN_DSM_PATH` | unset | DSM path for the in-process `win32` backend. |
| `SARAFF_TWAINX_DSM_PATH` | unset | DSM path for `twainx`, especially on Linux. |
| `SARAFF_TWAIN_MCP_OUTPUT_DIR` | `%LOCALAPPDATA%\Saraff.Twain.Mcp\captures` | Root directory for saved captures. |
| `SARAFF_TWAIN_MCP_MAX_INLINE_MB` | `8` | Inline image budget per tool response, clamped to 1-128 MiB. |
| `SARAFF_TWAIN_MCP_FFMPEG` | unset | Full path to the FFmpeg executable. |

All variables are read by the server process at startup or on first use. A change requires an MCP
server restart.

## Client configurations

### Windows with explicit paths

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "C:\\Program Files\\Saraff\\TwainMcp\\Saraff.Twain.Mcp.exe",
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto",
        "SARAFF_TWAIN_MCP_HOST_DIR": "C:\\Program Files\\Saraff\\TwainMcp\\hosts",
        "SARAFF_TWAIN_MCP_HOST_DIR_NET48": "C:\\Program Files\\Saraff\\TwainMcp\\hosts-net48",
        "SARAFF_TWAIN_MCP_OUTPUT_DIR": "D:\\Scans\\Mcp",
        "SARAFF_TWAIN_MCP_MAX_INLINE_MB": "16",
        "SARAFF_TWAIN_MCP_FFMPEG": "C:\\Tools\\ffmpeg\\bin\\ffmpeg.exe"
      }
    }
  }
}
```

### Windows camera workflow

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "saraff-twain-mcp",
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "win32"
      }
    }
  }
}
```

Use `win32` explicitly for the Saraff DirectX DS. `auto` does not select `win32`; it prefers `aux`
when a host is available.

### Linux

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "/opt/saraff-twain/Saraff.Twain.Mcp",
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "twainx",
        "SARAFF_TWAINX_DSM_PATH": "/usr/lib/x86_64-linux-gnu/libtwaindsm.so",
        "SARAFF_TWAIN_MCP_OUTPUT_DIR": "/var/tmp/saraff-twain-captures"
      }
    }
  }
}
```

### Version-pinned dnx

```json
{
  "mcpServers": {
    "saraff-twain": {
      "command": "dnx",
      "args": ["Saraff.Twain.Mcp@0.2.0", "--yes"],
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto"
      }
    }
  }
}
```

## Capture storage

`OutputStore` writes files under a root directory:

```text
<root>/<yyyyMMdd>/<prefix>-<guid><extension>
```

The default prefix is `scan`, `camera` or `preview-video`, depending on the operation. The default
root is the local application data directory:

```text
Windows: %LOCALAPPDATA%\Saraff.Twain.Mcp\captures
Linux:   ~/.local/share/Saraff.Twain.Mcp/captures (or the platform equivalent)
```

Only `SARAFF_TWAIN_MCP_OUTPUT_DIR` is exposed through the MCP tools. Internal request models have an
optional subdirectory, but the public tools do not pass one.

Storage rules:

* every file gets a random 128-bit id encoded as 32 lowercase hex characters;
* the size and SHA-256 hash are kept in memory for the lifetime of the server;
* a file whose size, path or hash changed is no longer served;
* capture directories must be ordinary directories; symbolic links and reparse points are rejected;
* ids exist only in the server process. Files remain on disk after a restart, but their ids are no
  longer valid, so `capture_get_file` cannot reach them through an old id.

The tool that produced the capture returns the id. Keep the response if you need to fetch the file
again later in the same server session.

## Delivery limits

The server has three different limits:

| Limit | Default | Scope |
|---|---|---|
| Inline response budget | 8 MiB | Sum of PNG/JPEG bytes inlined in one tool response. |
| MCP resource read | 32 MiB | One `resources/read` call for `capture://artifact/<id>`. |
| Inline `capture_get_file` budget | 8 MiB | One `capture_get_file` call. |

`SARAFF_TWAIN_MCP_MAX_INLINE_MB` changes the two inline budgets and is clamped to 1-128 MiB. It does
not change the 32 MiB resource read limit.

Behavior:

* PNG and JPEG are candidates for inline delivery.
* TIFF and MP4 are always delivered as resource links; they are never inlined.
* A saved file that is too large for a resource link cannot be delivered at all.
* A scan that produces no deliverable content returns `capture_not_delivered` instead of a silent
  empty result.
* `capture_get_file` returns `capture_too_large` when a file exceeds the resource limit.

## FFmpeg

`camera_record_video` needs an FFmpeg executable:

1. `SARAFF_TWAIN_MCP_FFMPEG` when it points to an existing file;
2. otherwise `ffmpeg.exe` on Windows or `ffmpeg` on other platforms, searched in `PATH`.

If FFmpeg is missing, the tool returns `ffmpeg_not_found`. If it fails, the tool returns
`ffmpeg_failed` with the process exit code and stderr text. FFmpeg is invoked with `libx264`,
`yuv420p`, `+faststart` and a fixed input frame pattern. The encoded MP4 is saved through the output
store and returned as a video resource link.

Video recording requires `saveToDisk=true`, because the MP4 must exist as a file before it can be
linked.

## Logging and stdout

The server clears the default logging providers and adds a console logger that writes to stderr at
`Trace` level. stdout is reserved for the MCP protocol. Do not wrap the server in a script that
prints to stdout, and do not redirect stderr into stdout.

## Security notes

* The server runs with the privileges of the MCP client process and can open TWAIN devices that the
  current interactive user can access.
* Captures are written with normal file-system permissions. Protect the output directory if scans
  contain sensitive data.
* Artifact ids are random and opaque, and reads verify the original SHA-256 hash. They are not
  authentication tokens: anyone with the id and access to the server process can request the file.
* There is no network listener. The attack surface is the stdio channel and the local TWAIN driver.
* Driver UI requires an interactive desktop. Do not expect UI prompts from a non-interactive service
  session without impersonation.
