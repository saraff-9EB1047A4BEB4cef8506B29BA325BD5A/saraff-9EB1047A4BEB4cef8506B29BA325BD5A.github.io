---
layout: default
title: Saraff.Twain.Extensions — Building and publishing
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Building and publishing

This page is for maintainers of the `Saraff.Twain.Extensions` repository.

## Repository layout

| Path | Purpose |
|---|---|
| `Saraff.Twain.Extensions.sln` | Solution |
| `Saraff.Twain.Extensions.csproj` | SDK-style library project |
| `*.cs` | Library sources |
| `sign.snk` | Strong-name key |
| `tests/Saraff.Twain.Extensions.Tests` | xUnit tests (`net8.0-windows`) |
| `.github/workflows/ci.yml` | Build and test on push/PR |
| `.github/workflows/publish.yml` | NuGet Trusted Publishing on tags |
| `README.md` | Package readme |
| `CHANGELOG.md` | Release notes |

## Prerequisites

* Windows
* .NET SDK 8.0 or later
* A TWAIN DSM and scanner driver only if you run hardware checks manually; the unit tests do not
  require a scanner

## Build and test

```powershell
dotnet restore Saraff.Twain.Extensions.sln
dotnet build Saraff.Twain.Extensions.sln -c Release
dotnet test Saraff.Twain.Extensions.sln -c Release
```

The library multi-targets `net462` and `net8.0-windows`. The test project targets
`net8.0-windows` and references the library project.

## Pack

```powershell
dotnet pack Saraff.Twain.Extensions.csproj -c Release -o artifacts
```

The package contains:

* `lib/net462/Saraff.Twain.Extensions.dll`
* `lib/net8.0-windows7.0/Saraff.Twain.Extensions.dll`
* XML documentation for both targets
* `README.md`, `COPYING.txt`, `COPYING.LESSER.txt`

The package depends on `Saraff.Twain` 1.0.35 or later.

## Versioning and signing

`Saraff.Twain.Extensions.csproj` keeps two version values:

| Property | Current value | Meaning |
|---|---|---|
| `<Version>` | `1.0.3` | NuGet package version and release tag |
| `<AssemblyVersion>` | `1.0.2.597` | Strong-named assembly identity, kept stable |

`<FileVersion>` follows `<Version>` automatically. When releasing:

1. Bump `<Version>`.
2. Keep `<AssemblyVersion>` stable unless a binary break is intentional.
3. Commit the change.
4. Create a tag that matches `<Version>` exactly (`v1.0.3`, `v1.0.4`, …).
5. Push the tag; the publish workflow validates the tag against `<Version>` before packing.

The project is signed with `sign.snk`. Do not replace the key unless you also accept a new
strong-name identity.

## CI

`.github/workflows/ci.yml` runs on pushes to `master` and on pull requests:

1. restore;
2. build in `Release`;
3. run the unit tests.

The workflow runs on `windows-latest` so that the `net8.0-windows` test target can execute.

## Publishing with NuGet Trusted Publishing

The package is published without a long-lived API key. The `publish.yml` workflow exchanges a
GitHub OIDC token for a short-lived NuGet API key.

### nuget.org policy

Create a Trusted Publishing policy at
<https://www.nuget.org/account/trustedpublishing> with these values:

| Field | Value |
|---|---|
| Repository Owner | `saraff-9EB1047A4BEB4cef8506B29BA325BD5A` |
| Repository | `Saraff.Twain.Extensions` |
| Workflow File | `publish.yml` |
| Environment | `nuget` |

Choose the account/organization that owns `Saraff.Twain.Extensions` as the policy owner and scope
the policy to the `Saraff.Twain.Extensions` package. The workflow file name must match exactly.

### GitHub environment

Create an environment named `nuget` in the repository and add an environment secret:

| Secret | Value |
|---|---|
| `NUGET_USER` | Your **nuget.org profile name** (not the email address) |

Optionally add required reviewers to the environment to gate releases.

### Release flow

```powershell
git tag v1.0.3
git push origin v1.0.3
```

The workflow:

1. validates that the tag matches `<Version>`;
2. restores, builds and tests;
3. packs `artifacts/Saraff.Twain.Extensions.<version>.nupkg`;
4. logs in with `NuGet/login@v1`;
5. pushes every `.nupkg` in `artifacts` with `--skip-duplicate`.

If the package version already exists, `--skip-duplicate` makes a re-run non-fatal.

### Manual publish

`workflow_dispatch` accepts an optional `version` input. It must match `<Version>` in the project
file. Manual dispatch is useful for re-running a release after an unrelated workflow failure.

## Troubleshooting the workflow

| Symptom | Cause |
|---|---|
| `File does not exist (artifacts/*.nupkg)` | Older workflow used a wildcard; the current workflow enumerates files explicitly |
| Login step fails | Policy repository/workflow/environment mismatch, or missing `NUGET_USER` |
| Push step returns 403 | The policy owner does not own the package, or the policy scope excludes it |
| Version validation fails | The tag or manual input does not match `<Version>` |
| Tests fail on a non-Windows runner | The test project targets `net8.0-windows`; run CI on Windows |

## Local release check

Before tagging, verify the package locally:

```powershell
dotnet build Saraff.Twain.Extensions.sln -c Release
dotnet test Saraff.Twain.Extensions.sln -c Release --no-build
dotnet pack Saraff.Twain.Extensions.csproj -c Release --no-build -o artifacts
```

Inspect `artifacts` to confirm that both target frameworks and the XML documentation are present.
