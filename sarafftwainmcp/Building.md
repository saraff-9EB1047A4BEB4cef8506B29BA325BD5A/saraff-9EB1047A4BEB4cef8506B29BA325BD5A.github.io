---
layout: default
title: Saraff.Twain.Mcp - Building and Releasing
---
[All products](../) / [Saraff.Twain.Mcp](./index.md)
# Building and releasing

## Requirements

* Windows for the full solution, including the `aux` and `win32` projects.
* .NET 10 SDK for the `.slnx` solution and for `dnx`. The Windows release job installs the .NET 8
  and .NET 10 SDKs.
* .NET 8 Desktop Runtime for the `net8.0-windows` Aux host.
* .NET Framework 4.8 for the `net48` Aux host.
* PowerShell 5.1 or later for the build scripts.
* FFmpeg only for testing video recording.

The server projects target `net8.0` and `net8.0-windows`; the tool launcher targets `net8.0` and
`net10.0` with `RollForward=LatestMajor`.

## Build and test

```powershell
dotnet restore Saraff.Twain.Mcp.slnx
dotnet build Saraff.Twain.Mcp.slnx
dotnet test tests/Saraff.Twain.Mcp.Tests/Saraff.Twain.Mcp.Tests.csproj
```

A release-style build:

```powershell
dotnet build Saraff.Twain.Mcp.slnx -c Release
dotnet test tests/Saraff.Twain.Mcp.Tests/Saraff.Twain.Mcp.Tests.csproj -c Release --no-build
```

The test project uses xUnit. It does not require a physical scanner or camera.

## Build the Aux hosts

The `aux` provider needs host executables. The script builds both bitnesses and both runtimes:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build-hosts.ps1
```

Optional parameters:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build-hosts.ps1 `
    -Configuration Release `
    -OutputRoot artifacts/hosts `
    -Net48OutputRoot artifacts/hosts-net48
```

Result:

```text
artifacts/hosts/x86/Saraff.Twain.Mcp.Host.exe        net8.0-windows
artifacts/hosts/x64/Saraff.Twain.Mcp.Host.exe        net8.0-windows
artifacts/hosts-net48/x86/Saraff.Twain.Mcp.Host.exe  net48
artifacts/hosts-net48/x64/Saraff.Twain.Mcp.Host.exe  net48
```

The script removes the target directories before building, so a failed step does not leave stale host
files. It passes `-p:PlatformTarget` and a per-bitness `IntermediateOutputPath` to avoid clobbering
intermediate files.

The host accepts `--dsm <path>` and `--transfer <directory>` arguments, but the server's `aux`
provider normally starts it without arguments. For predictable camera behavior, keep the `net8`
hosts first in `hosts` and use `hosts-net48` only as a fallback.

## Publish the server

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\publish.ps1
```

The script:

1. runs `build-hosts.ps1`;
2. publishes the Windows server (`net8.0-windows`, `win-x64`, framework-dependent) to
   `artifacts/publish/win-x64`;
3. copies `artifacts/hosts` and `artifacts/hosts-net48` next to the Windows server;
4. publishes the Linux server (`net8.0`, `linux-x64`, framework-dependent) to
   `artifacts/publish/linux-x64`.

The publish script is intended for local testing. The release workflow uses self-contained
publishing.

## Release workflow

`.github/workflows/release.yml` runs on tags matching `v*` and on manual dispatch.

The Windows job:

1. installs the .NET 8 and .NET 10 SDKs;
2. resolves the version from the tag or uses `0.0.0-dev` for a manual dispatch;
3. checks that a tag version matches `Version` in `Directory.Build.props`;
4. restores, builds and tests the solution;
5. builds the Aux hosts;
6. publishes self-contained `win-x64` and `linux-x64` payloads;
7. creates `saraff-twain-mcp-<version>-win-x64.zip` and
   `saraff-twain-mcp-<version>-linux-x64.tar.gz`;
8. packs the .NET tool with both server payloads;
9. publishes the package to NuGet.org on a tag when `NUGET_USER` is configured;
10. uploads the archives and the `.nupkg` as workflow artifacts.

The Linux job verifies the Linux publish and runs the tests.

The release job downloads all artifacts, copies `README.md`, `THIRD-PARTY-NOTICES.txt` and
`mcp.json.example`, generates `SHA256SUMS.txt`, and creates the GitHub release with generated notes.

## Package layout

The `.NET tool` package has id `Saraff.Twain.Mcp`, command `saraff-twain-mcp`, package types
`DotnetTool` and `McpServer`, and contains:

* the launcher for `net8.0` and `net10.0`;
* a self-contained Windows server payload under `tools/any/server/win-x64`;
* a self-contained Linux server payload under `tools/any/server/linux-x64`;
* `.mcp/server.json` generated from the repository template with the package version substituted;
* `README.md`, `THIRD-PARTY-NOTICES.txt` and `mcp.json.example`.

The launcher chooses the payload by operating system and starts the server executable, forwarding
stdin, stdout and stderr. On Linux it also ensures the server payload is executable. Unsupported
operating systems exit with an error.

## Versioning

The version comes from `Directory.Build.props`:

```xml
<Version>0.2.0</Version>
```

For a tag build the tag must match this value, for example `v0.2.0`. Update the property, commit it
and push the tag. A manual workflow run uses `0.0.0-dev` and does not publish to NuGet.

## Local development

After `publish.ps1`, point a local MCP client at the published server:

```json
{
  "mcpServers": {
    "saraff-twain-dev": {
      "command": "D:\\build\\GitHub\\Saraff.Twain.Mcp\\artifacts\\publish\\win-x64\\Saraff.Twain.Mcp.exe",
      "env": {
        "SARAFF_TWAIN_MCP_SCANNER_BACKEND": "auto",
        "SARAFF_TWAIN_MCP_HOST_DIR": "D:\\build\\GitHub\\Saraff.Twain.Mcp\\artifacts\\publish\\win-x64\\hosts",
        "SARAFF_TWAIN_MCP_HOST_DIR_NET48": "D:\\build\\GitHub\\Saraff.Twain.Mcp\\artifacts\\publish\\win-x64\\hosts-net48"
      }
    }
  }
}
```

To use the build output instead of a publish directory, set `SARAFF_TWAIN_MCP_HOST_DIR` to
`artifacts/hosts` and run the server from its build output. The host directories are not copied
automatically outside the publish and release scripts.

## Troubleshooting builds

* A missing WinForms reference usually means the `net8.0-windows` Desktop Runtime or targeting pack
  is absent.
* A host build failure for one bitness leaves that bitness directory removed; rerun the whole script
  after fixing the cause.
* `dotnet pack` needs the published server directories passed as `WinServerDir` and `LinuxServerDir`.
  Without them the tool package contains a launcher but no server payload.
* NuGet publishing is skipped unless the run is a `v*` tag and the trusted-publishing login
  succeeds.
