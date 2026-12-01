---
layout: default
title: Saraff.Twain.Extensions — Migration
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Migration from 1.0.2

Version `1.0.3` modernizes the package and fixes the resource lifecycle. Most source code keeps
working unchanged; review the behavior changes below before upgrading.

## Package and platform

| | 1.0.2 | 1.0.3 |
|---|---|---|
| Package | `Saraff.Twain.Extensions` 1.0.2.597 | `Saraff.Twain.Extensions` 1.0.3 |
| Target framework | `net40` | `net462`, `net8.0-windows` |
| `Saraff.Twain` dependency | 1.0.25.596 | 1.0.35 |
| Project format | legacy MSBuild | SDK-style |
| Assembly identity | strong-named | strong-named, `AssemblyVersion` kept at `1.0.2.597` |

Retarget the host application to `net462` or `net8.0-windows` before upgrading. The package no
longer ships a `net40` assembly.

## `XDs.Twain32` is no longer an implicit open

In 1.0.2, reading `XDs.Twain32` closed the previous source, switched to this source and opened it.
That side effect made read-only property access unexpectedly change the TWAIN session.

In 1.0.3, `XDs.Twain32` returns the underlying session without opening or switching the data
source. Use the explicit lifecycle when you need direct access:

```csharp
// 1.0.2: reading the property opened the source implicitly
var session = source.Twain32;
session.Capabilities.XResolution.Set(300f);

// 1.0.3: open explicitly
source.Open();
try
{
    var session = source.Twain32;
    session.Capabilities.XResolution.Set(300f);
}
finally
{
    source.Close();
}
```

The extension API already opens the source automatically:

```csharp
source.GetCapability<float>(TwCap.XResolution).Set(300f);
source.NativeTransfer(...);
```

`XDs.Open()` now checks the result of `Twain32.OpenDataSource()` and throws
`InvalidOperationException` when it returns `false`. Previously the result was ignored.

## `Id` is obsolete

`XCapability<T>.Id` was renamed to `CapabilityId` to distinguish it from the TWAIN identity value.
The old member still exists and is marked `[Obsolete]`:

```csharp
// Before
var cap = capability.Id;

// After
var cap = capability.CapabilityId;
```

No binary break is required; the call site only produces a compiler warning.

## Default DSM language/country changed

`XDsm.Create()` used `TwLanguage.RUSSIAN` / `TwCountry.BELARUS` by default in 1.0.2. The current
default is neutral: `TwLanguage.ENGLISH_USA` / `TwCountry.USA`.

Keep the old behavior explicitly:

```csharp
var dsm = XDsm.Create(
    language: TwLanguage.RUSSIAN,
    country: TwCountry.BELARUS);
```

## Disposal semantics

`XDsm.Dispose()` now:

* clears the transfer callbacks;
* unsubscribes from all `Twain32` events;
* disposes the owned `Twain32` only when `isOwns` is `true`;
* is idempotent.

In 1.0.2 the event handlers stayed subscribed and a second dispose could re-enter the cleanup.
Applications that created several `XDsm` wrappers over one `Twain32` should dispose each wrapper
when it is no longer needed.

## Capability conversion

Conversion is now null-safe and culture-invariant. It accepts:

* the exact value type;
* an enum type, its underlying numeric value or its name;
* `string` values;
* `Range`/array/`Enumeration` payloads, expanded to individual values.

An incompatible `T` produces an informative `InvalidCastException`, `FormatException` or
`OverflowException` instead of failing later. Review call sites that passed a loosely compatible
numeric type; prefer the type table in [Capabilities](./Capabilities.md).

## Argument validation

Factories and transfer helpers now throw `ArgumentNullException` for required `null` arguments.
This turns silent failures into immediate errors. The required arguments are:

* `XDsm.Create(Twain32)` — the session;
* `XDs.Create(XDsm, int)` — the manager;
* `XCapability<T>.Create(XDs, TwCap)` and `XCapabilityValue<T>.Create(...)` — the owners;
* `NativeTransfer` — the result callback;
* `MemoryTransfer` / `MemFileTransfer` — setup and transfer callbacks;
* `FileTransfer` — setup and transfer callbacks;
* the fluent `Set` extensions — capability and callback.

## Recommended migration steps

1. Retarget to `net462` or `net8.0-windows` and reference `Saraff.Twain` 1.0.35+.
2. Add explicit `source.Open()` / `source.Close()` around direct `source.Twain32` usage.
3. Replace `Id` with `CapabilityId`.
4. Pass `TwLanguage.RUSSIAN` / `TwCountry.BELARUS` explicitly if the old default was intended.
5. Dispose every `XDsm` and verify that no callback runs after disposal.
6. Run the source selection and scanning tests in both x86 and x64 processes.

## What did not change

* `XDsm`, `XDs`, `XCapability<T>` and `XCapabilityValue<T>` remain the public entry points.
* The transfer methods and their callback shapes are unchanged.
* The fluent `Set(...)` chains remain source-compatible.
* The strong-name public key token is unchanged, and `AssemblyVersion` remains `1.0.2.597` for
  binary compatibility.
