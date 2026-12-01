---
layout: default
title: Saraff.Twain.Extensions — Troubleshooting
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Troubleshooting

Most problems come from the environment (DSM, bitness, thread) rather than from the extension
methods. Start with the exception type and message.

## `InvalidOperationException: DSM don't open`

`XDsm.Twain32` calls `Twain32.OpenDSM()` on first access and throws this exception when the DSM
cannot be opened.

Check:

1. A TWAIN Data Source Manager is installed (for example the TWAIN DSM from
   [twain.org](https://www.twain.org/)).
2. At least one TWAIN data source (scanner driver) is installed.
3. The process bitness matches the DSM/data source bitness.
4. `Twain32.DsmPath` points to the correct DSM when it is not in the default location.

If TWAIN 2 mode was requested with `XDsm.Create(isTwain2Enable: true)`, the installed DSM must
support TWAIN 2.x. Otherwise the core layer reports that TWAIN 2.x is not supported.

## `InvalidOperationException: Data Source don't open`

`XDs.Open()` throws this when `Twain32.OpenDataSource()` returns `false` (for example, when the
DSM is not open). If the source rejects the open request, the core layer throws `TwainException`
instead; check its status and return code.

Check:

* the selected source exists (`XDsm.DataSources`);
* another source is not enabled/acquiring;
* the source is installed for the current process bitness;
* the source UI is not blocked by a modal dialog;
* `Twain32.SourceIndex` points to the intended source.

Try opening the source from the UI/STA thread and inspect the `TwainException` that may be thrown
by the core layer.

## `TWAIN operations must be performed on the same thread`

The core session enforces a single managed thread. This message appears when TWAIN calls are made
from different threads.

* Create `XDsm` and perform all TWAIN operations on the same thread, normally the UI/STA thread.
* Do not call `Open`, `Set`, `Values` or a transfer helper from a worker thread after the session
  was used on the UI thread.
* Transfer callbacks already run on the TWAIN/UI thread; marshal to a worker only after copying
  the data.

## Wrong bitness (x86/x64)

A TWAIN DSM and a data source are native libraries. A 64-bit process cannot load a 32-bit DSM and
vice versa.

* Most scanner drivers are 32-bit. Build the application as `x86` if the driver is 32-bit.
* Use `x64` only when the DSM and the driver are both 64-bit.
* Test both configurations separately; “Any CPU” can select the wrong bitness on a 64-bit OS.

## Capability cannot be set

`Set` calls the TWAIN `Set` operation. A source may reject a value even when the capability exists.

* Read `IsSupported` and check `TwQC.Set`.
* Read `Values` and choose a value from the allowed list.
* Use the correct `T` for the capability (see [Capabilities](./Capabilities.md)).
* Handle `TwainException`; the source may report a status or return code.

## `Values` is empty

Possible causes:

* the source does not support the capability;
* the capability is write-only or has no allowed values;
* a conversion for `T` failed and the current operation threw instead of yielding;
* the source was opened but the capability requires a different transfer or UI state.

Check `IsSupported` first, then try `GetCurrentCap`/`GetDefaultCap` through the core session to
confirm that the capability is readable.

## `InvalidCastException`, `FormatException` or `OverflowException`

The requested `T` does not match the TWAIN value type. Read the type table and use the exact type:

```csharp
source.GetCapability<TwPixelType>(TwCap.IPixelType).Set(TwPixelType.RGB); // not int/string
source.GetCapability<float>(TwCap.XResolution).Set(300f);                // not int
```

The converter accepts enums, their underlying values and strings, but not arbitrary
incompatible types.

## `ObjectDisposedException`

`XDsm.Twain32` throws this after the manager has been disposed. Do not reuse a disposed `XDsm` or
an `XDs` obtained from it. Create a new manager for a new session.

## Transfer callbacks do not fire

* The owning `XDsm` may have been disposed before acquisition completed.
* Acquisition may have failed; check `errorCallback` / `AcquireError`.
* `ShowUI` may be `false` and the source may require a user action (for example “Scan” in the
  source UI).
* The source may be waiting for an ADF page or for the UI to close.
* The application may be blocking the UI/message loop, so TWAIN callbacks cannot be dispatched.

Keep the manager alive and let the UI message loop run until `completeCallback` or `errorCallback`
has been called.

## `ArgumentNullException`

Required callbacks and owners are validated:

* `NativeTransfer` requires a result callback;
* `MemoryTransfer` / `MemFileTransfer` / `FileTransfer` require setup and transfer callbacks;
* factories require the manager/source/capability owner.

Pass a callback even if it does nothing:

```csharp
source.MemoryTransfer(
    setupCallback: _ => { },
    transferCallback: _ => { },
    errorCallback: e => Console.Error.WriteLine(e.Exception));
```

## Source UI appears behind the application

Set the parent window on the core session before acquiring:

```csharp
dsm.Twain32.Parent = this; // WinForms IWin32Window
```

The extension helpers do not set `Parent`; it is a property of `Twain32`.

## Package restore or build fails

`Saraff.Twain.Extensions` 1.0.3 targets `net462` and `net8.0-windows`.

* A `net40` project cannot consume the package; retarget to `net462` or `net8.0-windows`.
* A non-Windows target cannot use the WinForms/WPF integration.
* Restore the package from nuget.org; the dependency `Saraff.Twain` 1.0.35+ is restored
  automatically.

## Two acquisitions at once

Callbacks are stored on `XDsm`. Starting a second acquisition on the same manager replaces the
callbacks of the first one. Run one acquisition at a time per `XDsm`, or create separate managers
with separate `Twain32` sessions.

## Still stuck

Collect:

* the full exception type and message;
* `TwainException` status/return code when available;
* process bitness and target framework;
* the source name and manufacturer from `XDs.Identity`;
* whether the same operation works in the core
  [Saraff.Twain.NET samples](../sarafftwain/samples/cs.md).

Compare the behavior with the core API. If the core session works and the extension wrapper does
not, the problem is usually lifecycle-related: a disposed manager, a source switched by another
`XDs`, or a callback overwritten by a second transfer.
