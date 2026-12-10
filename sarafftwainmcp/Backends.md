---
layout: default
title: Saraff.Twain.Mcp - Backends
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# Backends and device selection

A backend is a TWAIN provider that lists devices and performs acquisition. A camera is not a
backend: every provider discovers cameras through the TWAIN file system and captures them through
the same data source that owns the camera.

| Backend | Process model | Platform | TWAIN component | Best for |
|---|---|---|---|---|
| `aux` | Separate x86/x64 host over JSON-RPC | Windows | `Saraff.Twain.Aux` 2.1.1, `Saraff.Twain` 1.1.0 | Isolation from the server process, x86 sources, driver faults |
| `win32` | In-process | Windows | `Saraff.Twain` 1.1.0 | Cameras and the Saraff DirectX DS, direct Windows integration |
| `twainx` | In-process | Windows, Linux | `Saraff.TwainX` 1.1.0 | Cross-platform TWAIN 2.x and Linux through a DSM |

The server targets `net8.0` and `net8.0-windows`. The Windows target defines `TWAIN_AUX` and
registers `aux`, `win32` and `twainx`. The plain `net8.0` target, used for Linux, registers only
`twainx`.

## Choosing a backend

Set `SARAFF_TWAIN_MCP_SCANNER_BACKEND`:

```json
{
  "env": {
    "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "win32"
  }
}
```

Accepted values are `auto`, `aux`, `win32` and `twainx`.

With `auto`:

1. On Windows, use `aux` when a host executable can be found.
2. Otherwise use `twainx` when it is available.
3. Otherwise use the first available provider.

`win32` is never selected by `auto`; choose it explicitly with the environment variable or through
a device id that contains `:win32:`. `twainx` reports itself available in a running server even when
the DSM cannot be opened, so `capture_doctor` is the reliable place to see actual DSM errors.

`capture_list_devices` with `backend: "auto"` or `"all"` is different from configured-provider
selection: it queries every available provider and merges the results. For duplicate cameras the
merged entry prefers `win32`; for duplicate scanners it prefers `aux`; `twainx` is the fallback.
This is why a camera listed with `backend=auto` may have a `:win32:` id even when the configured
provider is `aux`.

## Device ids

A device id contains the kind, the backend and the TWAIN source index:

```text
scanner:<backend>:<sourceIndex>
camera:<backend>:<sourceIndex>:<entryIndex>
```

Examples:

```text
scanner:aux:0
scanner:win32:1
camera:win32:0:1
camera:twainx:2:0
```

The backend segment selects the provider for that call. A device id always wins over the configured
backend. If no id is passed, the tool uses the configured provider and picks the first device of the
requested kind.

The `entryIndex` is the index of the camera entry in the TWAIN file system listing, not a camera
number reported by the driver.

## Backend behavior

| Behavior | `aux` | `win32` | `twainx` |
|---|---|---|---|
| Driver UI (`showUi`) | Supported | Always hidden | Supported |
| DPI, color mode, feeder, duplex | Applied as capabilities; unsupported capabilities add a warning | Uses source defaults | Applied when the capability supports `Set`; unsupported capabilities add a warning |
| Transfer selection | `native`, `memory`, `memtiff`, `multipagetiff` | Ignores the `transfer` parameter | Uses its stream pipeline |
| Multi-page TIFF | Returned by TIFF transfers when the source provides multiple pages | Not exposed as a TIFF id | Not exposed as a TIFF id |
| Scanner acquisition | One acquisition for the page batch | One acquisition for the page batch | One acquisition with a page limit |
| Camera preview recording | One preview acquisition, up to 300 frames | One preview acquisition, up to 300 frames | Repeated single-frame acquisitions with an FPS delay |
| Threading | Host owns an STA TWAIN thread | Dedicated STA thread with a WinForms message loop | Dedicated thread, STA and Win32 pump on Windows |

`win32` deliberately keeps acquisition close to the source defaults. If you need DPI, color mode,
ADF or duplex control, use `aux` or `twainx`. If you need a camera on Windows, especially the Saraff
DirectX DS, `win32` is the recommended in-process choice.

## Aux host discovery

The `aux` provider needs a `Saraff.Twain.Mcp.Host.exe` built for the correct bitness. Discovery runs
in this order:

1. `SARAFF_TWAIN_MCP_HOST` — an explicit executable or a directory. When set, only this path is
   considered.
2. `SARAFF_TWAIN_MCP_HOST_DIR` — a directory, normally containing `x86` and `x64` subdirectories.
   Defaults to `<server directory>/hosts`.
3. `SARAFF_TWAIN_MCP_HOST_DIR_NET48` — the fallback directory. Defaults to
   `<server directory>/hosts-net48`.

Inside a directory, the provider selects:

* the directory named by `SARAFF_TWAIN_MCP_HOST_BITNESS` when it is `x86` or `x64`;
* otherwise the bitness of the server process;
* otherwise the other bitness as a fallback.

The first host that starts successfully is used. If every candidate fails, the error is an
`AggregateException` that reports each attempted path.

The host executable is built for both bitnesses and both runtimes:

```text
artifacts/hosts/x86/Saraff.Twain.Mcp.Host.exe        net8.0-windows
artifacts/hosts/x64/Saraff.Twain.Mcp.Host.exe        net8.0-windows
artifacts/hosts-net48/x86/Saraff.Twain.Mcp.Host.exe  net48 fallback
artifacts/hosts-net48/x64/Saraff.Twain.Mcp.Host.exe  net48 fallback
```

The `net8.0-windows` host uses WinForms and needs the .NET 8 Desktop Runtime. The `net48` host needs
.NET Framework 4.8. The published Windows archive already contains both directory trees.

### DirectX DS and the host runtime

Use the `net8` host for the Saraff DirectX DS. The `net48` host can deliver TWAIN callbacks from a
different thread, which makes `Saraff.Twain` raise `AcquireError` without an image. The server looks
in `hosts` first and falls back to `hosts-net48`, so keep the `net8` host available when the camera
matters.

## DSM paths

The in-process backends accept an explicit DSM path:

| Variable | Backend | Purpose |
|---|---|---|
| `SARAFF_TWAIN_DSM_PATH` | `win32` | Path to `TWAINDSM.dll` or the legacy `twain_32.dll`. |
| `SARAFF_TWAINX_DSM_PATH` | `twainx` | Path to the TWAIN 2.x DSM, for example `/usr/lib/x86_64-linux-gnu/libtwaindsm.so`. |

When unset, each component uses its normal DSM search. On Linux the DSM and a TWAIN data source are
both required; a common setup is TWAINDSM plus a SANE-based data source.

## How cameras are discovered

Every provider opens each TWAIN source and checks `FileSystem.IsSupported`. It then changes to `/`
and enumerates entries:

* `Camera`, `CameraTop` and `CameraBottom` entries become camera devices;
* `CameraPreview` entries are matched to cameras by their device group mask and path;
* a source with no camera entries is reported as a scanner.

A matched preview makes `HasPreview` and `VideoSupported` true. Without a preview, the camera still
supports `camera_capture_photo` but not `camera_record_video`.

Still capture selects a directory:

* `aux` tries the preview entry first and falls back to the still camera entry;
* `win32` uses the preview entry when present, otherwise the camera entry;
* `twainx` uses the camera entry and falls back to the preview entry.

Video recording always uses the preview entry and fails with `camera_preview_not_supported` when it
does not exist.

## Linux specifics

* Only `twainx` is registered in the `net8.0` build.
* `Saraff.TwainX` does not support `SelectSource()` on Linux. The provider opens sources by
  `SourceIndex` and sets the default source through the DSM.
* There is no Win32 message pump on Linux; the worker processes the acquisition queue only.
* The published Linux archive is self-contained but still needs a system TWAIN 2.x DSM and a data
  source.
* Camera and video behavior depends entirely on the DSM and data source; scanner-only setups are
  the common case.

## Windows x86 and x64

TWAIN is bitness-specific: a 64-bit process cannot load a 32-bit data source. The server process and
the `win32` backend run at one bitness. The `aux` provider can start an x86 or x64 host, so it can
reach a source that does not match the server bitness. Use `SARAFF_TWAIN_MCP_HOST_BITNESS` to force a
host bitness when both hosts are present and the automatic choice is wrong.

`win32` and `twainx` do not bridge bitness. To use a 32-bit-only scanner with a 64-bit server, use
`aux` with an x86 host.
