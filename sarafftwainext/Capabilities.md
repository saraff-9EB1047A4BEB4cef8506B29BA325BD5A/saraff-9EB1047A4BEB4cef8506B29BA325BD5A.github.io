---
layout: default
title: Saraff.Twain.Extensions — Capabilities
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Capabilities

TWAIN capabilities (`TwCap`) describe source settings such as resolution, pixel type, paper
source and transfer mechanism. `Saraff.Twain.Extensions` exposes a capability as
`XCapability<T>` and its allowed values as `XCapabilityValue<T>`.

## `XCapability<T>` at a glance

| Member | Description |
|---|---|
| `CapabilityId` | The `TwCap` identifier |
| `Id` | Obsolete alias of `CapabilityId` |
| `DataSource` | The owning `XDs` |
| `Set(T value)` | Set the current value |
| `Reset()` | Reset the capability to the TWAIN default |
| `Values` | Enumerate allowed values as `XCapabilityValue<T>` |
| `IsSupported` | `TwQC` flags reported by the source |

Create a capability with `XDs.GetCapability<T>`:

```csharp
var resolution = source.GetCapability<float>(TwCap.XResolution);
```

`GetCapability<T>` is cheap: it returns a wrapper and does not contact the source. The source is
opened lazily by `Set`, `Reset`, `Values`, `IsSupported`, `IsCurrent` and `IsDefault`.

## Setting values

```csharp
source.GetCapability<float>(TwCap.XResolution).Set(300f);
source.GetCapability<float>(TwCap.YResolution).Set(300f);
source.GetCapability<TwPixelType>(TwCap.IPixelType).Set(TwPixelType.RGB);
source.GetCapability<bool>(TwCap.FeederEnabled).Set(true);
source.GetCapability<bool>(TwCap.DuplexEnabled).Set(false);
```

The fluent `Set` extension accepts a function and returns the capability, so a chain can continue
through `DataSource`:

```csharp
source
    .GetCapability<float>(TwCap.XResolution).Set(_ => 300f).DataSource
    .GetCapability<float>(TwCap.YResolution).Set(_ => 300f).DataSource
    .GetCapability<TwPixelType>(TwCap.IPixelType).Set(_ => TwPixelType.RGB).DataSource;
```

`Set(T)` returns `void`; the extension `Set(Func<XCapability<T>, T>)` returns `XCapability<T>`.

## Reading allowed values

`Values` calls the TWAIN "get capability" operation and converts the returned range, array or
single value into individual `XCapabilityValue<T>` objects:

```csharp
var capability = source.GetCapability<float>(TwCap.XResolution);

foreach (var value in capability.Values)
{
    var marker = value.IsCurrent
        ? " (current)"
        : value.IsDefault
            ? " (default)"
            : string.Empty;

    Console.WriteLine($"{value.Value:N0} dpi{marker}");
}
```

| `XCapabilityValue<T>` member | Description |
|---|---|
| `Value` | The typed value |
| `Capability` | The owning `XCapability<T>` |
| `Set()` | Make this value the current value |
| `IsCurrent` | Compare with `GetCurrentCap` |
| `IsDefault` | Compare with `GetDefaultCap` |

Select a value from the allowed list:

```csharp
var selected = capability.Values.FirstOrDefault(x => x.Value == 300f);
selected?.Set();
```

Or use the `XCapabilityValue<T>` overload of the fluent extension:

```csharp
source
    .GetCapability<float>(TwCap.XResolution)
    .Set(cap => cap.Values.First(x => x.Value == 300f))
    .DataSource;
```

Because a range can contain many values, filter the list before binding it to a UI:

```csharp
var values = capability.Values
    .Select(x => x.Value)
    .Where(x => x % 100 == 0)
    .ToList();
```

## Support flags

`IsSupported` returns the `TwQC` flags reported by the source:

```csharp
var support = source.GetCapability<float>(TwCap.XResolution).IsSupported;

if ((support & TwQC.Set) == 0)
{
    Console.WriteLine("This source does not allow setting XResolution.");
}

if ((support & TwQC.Get) != 0)
{
    // Values can be read.
}
```

| Flag | Meaning |
|---|---|
| `TwQC.Get` | Current, default and allowed values can be read |
| `TwQC.Set` | The current value can be set |
| `TwQC.GetDefault` | The default value can be read |
| `TwQC.GetCurrent` | The current value can be read |
| `TwQC.Reset` | The capability can be reset |
| `TwQC.SetConstraint` | Constraints can be set |
| `TwQC.ConstrainAble` | The source supports constraints |
| `TwQC.GetHelp` / `GetLabel` / `GetLabelEnum` | Help and label metadata |

Always check the flags when the same application must work with different scanners. Some sources
report a capability but only support reading it, and some reject unsupported values with a
`TwainException`.

## Type table

Use the TWAIN value type for `T`:

| Setting | `TwCap` | `T` |
|---|---|---|
| X resolution | `TwCap.XResolution` | `float` |
| Y resolution | `TwCap.YResolution` | `float` |
| Pixel type | `TwCap.IPixelType` | `TwPixelType` |
| Bit depth | `TwCap.IBitDepth` | `short` (or `int`) |
| Units | `TwCap.IUnits` | `TwUnits` |
| Compression | `TwCap.ICompression` | `TwCompression` |
| Transfer mechanism | `TwCap.IXferMech` | `TwSX` |
| Brightness | `TwCap.Brightness` | `float` |
| Contrast | `TwCap.Contrast` | `float` |
| Rotation | `TwCap.Rotation` | `float` |
| Feeder enabled | `TwCap.FeederEnabled` | `bool` |
| Auto feed | `TwCap.AutoFeed` | `bool` |
| Duplex enabled | `TwCap.DuplexEnabled` | `bool` |

The converter is forgiving for enums: both the enum value and its underlying numeric value (or a
string) are accepted. Other types go through `Convert.ChangeType` with
`CultureInfo.InvariantCulture`. An incompatible `T` results in `InvalidCastException`,
`FormatException` or `OverflowException`; use the table above when in doubt.

## Reset

```csharp
source.GetCapability<float>(TwCap.XResolution).Reset();
```

`Reset()` restores the source's TWAIN default for the capability. Check `TwQC.Reset` first if the
application runs against several scanners.

## Common pitfalls

* `Values` is empty when the source does not support the capability or returns no allowed values.
  Check `IsSupported` before assuming a UI can be populated.
* `IsCurrent` and `IsDefault` each contact the source. If you build a large list, cache the current
  and default values once instead of evaluating both for every item.
* Setting a value that is outside the source's range throws `TwainException`. Read `Values` first
  or handle the exception.
* `XCapability<T>` is not thread-safe. Use it on the same thread as the TWAIN session.
