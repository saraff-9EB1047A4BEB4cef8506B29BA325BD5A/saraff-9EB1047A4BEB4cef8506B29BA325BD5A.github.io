[All products](../) / [Saraff DirectX DS](./index.md)
# Saraff.Twain.FsSample

Latest release: [1.0.31](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/releases/tag/1.0.31)

`Saraff.Twain.FsSample` is a WinForms TWAIN client that demonstrates the standard
`DAT_FILESYSTEM` API. It lists the cameras and capture modes exposed by a data source and
saves the received images. When the selected data source is the Saraff DirectX DS, the
sample also exposes the mode-scoped frame-size capabilities.

## File system model

The sample reads the root of the data source through `DAT_FILESYSTEM`:

```
/                      root
/Camera 1              TWFY_CAMERA (Snapshot)
/Camera 1 Preview      TWFY_CAMERAPREVIEW (Video)
```

`Camera` lists the `TWFY_CAMERA` entries. `Mode` switches between `Snapshot`
(`TWFY_CAMERA`) and `Video` (`TWFY_CAMERAPREVIEW`); Video is available only when the
camera has a paired preview path. The sample does not store images — it uses the file
system only to select the camera and the mode.

A data source that does not implement `DAT_FILESYSTEM` (it returns `BadProtocol` or
`OperationError`) makes the sample clear the camera/mode/frame lists and hide those
controls; only `Acquire` remains available. Switching back to a supporting source
repopulates the lists.

## Frame size

`Frame` is shown only for the Saraff DirectX DS, detected through
`CAP_CUSTOMINTERFACEGUID (0x103C)` = `e44c2dc8-363d-4dcb-8ef1-0ffd72b54673`.

The selector uses the mode-scoped vendor capabilities `0x9002` (`FrameWidth`), `0x9003`
(`FrameHeight`) and `0x9004` (`FrameBpp`):

| Mode | Frame-size source |
|---|---|
| `Snapshot` (`TWFY_CAMERA`) | still-pin formats |
| `Video` (`TWFY_CAMERAPREVIEW`) | video-pin formats |
| `Snapshot` without a still pin | video-pin formats (fallback) |

Snapshot and video choices are kept independently by the DS and restored on the next
`OPENDS`. Setting a size on a running device restarts the capture stream so subsequent
frames use it. See [Custom capabilities](./capsample.md) for the capability details.

## Download

[Saraff.Twain.FsSample.zip](./Saraff.Twain.FsSample.zip) — sources and binaries for
`net48`/`net8` and `x86`/`x64`.

The package contains:

* `src/` — SDK-style project sources
* `bin/net48/x86`, `bin/net48/x64` — net48 binaries
* `bin/net8/x86`, `bin/net8/x64` — net8 binaries
* `PACKAGE.txt` — package layout and run matrix
* `README.md` — package overview, run matrix and build commands

Sources are also available in the [GitHub repository](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/tree/master/Saraff.Twain.FsSample).

## Run matrix

| Client | Process | DSM | DS variant |
|---|---|---|---|
| `net48` x86 | x86 | `twain_32` | net48 x86 |
| `net48` x64 | x64 | `twain_64` | net48 x64 |
| `net8` x86 | x86 | `twain_32` | net8 x86 |
| `net8` x64 | x64 | `twain_64` | net8 x64 |

A `net48` client is not used to verify a `net8` DS and a `net8` client is not used to
verify a `net48` DS. The window title shows the target framework and process bitness.

## Usage

1. Select the data source and camera.
2. Choose `Snapshot` or `Video`; for the DirectX DS choose a `Frame` size.
3. Click `Acquire`.
   * `Snapshot`: press the camera shutter button. The `Acquire` button turns into `Cancel`,
     the camera/mode/frame controls are locked and a 30-second watchdog cancels an
     acquisition that produces no image.
   * `Video`: the sample uses `CAP_XFERCOUNT=-1`, `ShowUI=false` and
     `DisableAfterAcquire=false`; frames arrive continuously until `Cancel`.
4. `Cancel` closes and reopens the DSM and the selected data source, then refreshes the
   list. The selected Snapshot/Video mode is re-applied, so a Video session keeps its
   mode and frame-size selection.

The status bar shows the selected DS, camera path, capture mode, `DeviceGroupMask`,
`NumberOfFiles` and the last diagnostic message.

Images can be saved as JPEG, PNG, BMP or TIFF to the exact path confirmed by the dialog.
Diagnostics are written to `%TEMP%\Saraff.Twain.FsSample.log`.

## Build from sources

From the `src` directory:

```powershell
msbuild .\Saraff.Twain.FsSample.csproj /t:Build /p:Configuration=Release /p:Platform=x86
msbuild .\Saraff.Twain.FsSample.csproj /t:Build /p:Configuration=Release /p:Platform=x64
```

## See also

* [Saraff DirectX DS](./index.md)
* [Custom capabilities](./capsample.md)
* [Saraff.Twain.CapSample](./capsample.md)
