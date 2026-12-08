[All products](../) / [Saraff DirectX DS](./index.md)
# Custom Capability of The Saraff DirectX DS

Latest release: [1.0.31](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/releases/tag/1.0.31)

The Saraff DirectX DS supports the following custom capabilities

```c#
private static class CustomCap {
    public const TwCap VideoDevices = (TwCap)0x9001;
    public const TwCap FrameWidth = (TwCap)0x9002;
    public const TwCap FrameHeight = (TwCap)0x9003;
    public const TwCap FrameBpp = (TwCap)0x9004;
    public const TwCap IsRunning = (TwCap)0x9005;
}
```

The frame-size capabilities `0x9002`–`0x9004` are **mode-scoped**. They describe the
formats of the device currently selected through `DAT_FILESYSTEM`: `TWFY_CAMERA`
(`/Camera N`) exposes still-pin formats and `TWFY_CAMERAPREVIEW` (`/Camera N Preview`)
exposes video-pin formats. Snapshot and video choices are stored separately and restored
on the next `OPENDS`. When a camera has no still pin, snapshot mode falls back to the video
formats.

## VideoDevices (0x9001)
Return list of video capture devices.

Type: **TW_STR255**
Supported Operations and Containers
* **MSG_GET**           TW_ENUMERATION
* **MSG_GETCURRENT**    TW_ONEVALUE
* **MSG_GETDEFAULT**    TW_ONEVALUE
* **MSG_SET**           TW_ONEVALUE

## FrameWidth (0x9002)
Return list of frame widths for the active capture mode and current capture device

Type: **TW_INT32**
Supported Operations and Containers
* **MSG_GET**           TW_ENUMERATION
* **MSG_GETCURRENT**    TW_ONEVALUE
* **MSG_GETDEFAULT**    TW_ONEVALUE
* **MSG_SET**           TW_ONEVALUE

## FrameHeight (0x9003)
Return list of frame heights for the active capture mode, current capture device and
current frame width

Type: **TW_INT32**
Supported Operations and Containers
* **MSG_GET**           TW_ENUMERATION
* **MSG_GETCURRENT**    TW_ONEVALUE
* **MSG_GETDEFAULT**    TW_ONEVALUE
* **MSG_SET**           TW_ONEVALUE

## FrameBpp (0x9004)
Return list of frame bpp (bits per pixel) for the active capture mode, current capture
device, current frame width and current frame height

Type: **TW_INT32**
Supported Operations and Containers
* **MSG_GET**           TW_ENUMERATION
* **MSG_GETCURRENT**    TW_ONEVALUE
* **MSG_GETDEFAULT**    TW_ONEVALUE
* **MSG_SET**           TW_ONEVALUE

## IsRunning (0x9005)
Return true if current video capture device is running; otherwise false

Type: **TW_BOOL**
Supported Operations and Containers
* **MSG_GET**           TW_ENUMERATION
* **MSG_GETCURRENT**    TW_ONEVALUE
* **MSG_GETDEFAULT**    TW_ONEVALUE
* **MSG_SET**           TW_ONEVALUE

## Mode-scoped frame size

`0x9002`–`0x9004` describe the formats of the device currently selected through
`DAT_FILESYSTEM`:

| Current file-system entry | Frame-size source |
|---|---|
| `TWFY_CAMERA` (`/Camera N`) | still-pin formats |
| `TWFY_CAMERAPREVIEW` (`/Camera N Preview`) | video-pin formats |
| `TWFY_CAMERA` without a still pin | video-pin formats (fallback) |

* `MSG_SET` applied to a running device restarts the capture stream so subsequent frames
  use the new size.
* Snapshot and video selections are saved independently in `settings.xml`
  (`SourceSnapshotResolution`, `SourceVideoResolution`) and restored when the data source
  is opened.
* Setting a width preserves the current height and bit depth when they exist for the new
  width; height and bit depth behave the same way.
* An empty capability list is reported safely; setting a frame-size capability becomes a
  no-op instead of raising an error.

## Download

[Saraff.Twain.CapSample.zip](./Saraff.Twain.CapSample.zip) — sources and binaries for
`net48`/`net8` and `x86`/`x64`.

The package contains:

* `src/` — SDK-style project sources
* `bin/net48/x86`, `bin/net48/x64` — net48 binaries
* `bin/net8/x86`, `bin/net8/x64` — net8 binaries
* `PACKAGE.txt` — package layout and run matrix
* `README.md` — package overview, run matrix and build commands

Sources are also available in the [GitHub repository](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/tree/master/Saraff.Twain.CapSample).

## Saraff.Twain.CapSample

![](./content/wnd2.jpg)

**Figure 1 - Saraff.Twain.CapSample application**

The sample is a WinForms TWAIN client for the custom capabilities above. It enables the
device and frame-size controls only when `CAP_CUSTOMINTERFACEGUID (0x103C)` matches the
Saraff DirectX DS GUID `e44c2dc8-363d-4dcb-8ef1-0ffd72b54673`; for other TWAIN data
sources only `Acquire` is available. The sample builds for `net48` and
`net8.0-windows` with explicit `x86` and `x64` platforms:

| Client | Process | DSM | DS variant |
|---|---|---|---|
| `net48` x86 | x86 | `twain_32` | net48 x86 |
| `net48` x64 | x64 | `twain_64` | net48 x64 |
| `net8` x86 | x86 | `twain_32` | net8 x86 |
| `net8` x64 | x64 | `twain_64` | net8 x64 |

A `net48` client is not used to verify a `net8` DS and a `net8` client is not used to
verify a `net48` DS. The window title shows the target framework and process bitness.

For making a snapshot, click `Acquire` and then press the shutter button on the camera.
While the sample waits for the shutter, the `Acquire` button turns into `Cancel`, the DS,
device and frame-size controls are locked, and a 30-second watchdog cancels an acquisition
that produces no image.

The status bar shows the selected DS, video device, current frame size, `IsRunning` state
and the last diagnostic message. If the current device reports no frame sizes, the sample
probes the other devices and selects the first one with a usable capability matrix.

The still-image pin is used by default when the device supports it. Set
`UseSnapshot=false` in the DS `settings.xml` to capture snapshots from the video stream
when a camera's still-pin trigger stalls. Diagnostics are written to
`%TEMP%\Saraff.Twain.CapSample.log`.

Snapshots can be saved as JPEG, PNG, BMP or TIFF. The sample saves to the exact path
confirmed by the dialog and rejects unsupported extensions.

Build the source package with:

```powershell
msbuild .\src\Saraff.Twain.CapSample.csproj /t:Build /p:Configuration=Release /p:Platform=x86
msbuild .\src\Saraff.Twain.CapSample.csproj /t:Build /p:Configuration=Release /p:Platform=x64
```

## See also

* [Saraff DirectX DS](./index.md)
* [Saraff.Twain.FsSample](./fssample.md) — `DAT_FILESYSTEM` sample
