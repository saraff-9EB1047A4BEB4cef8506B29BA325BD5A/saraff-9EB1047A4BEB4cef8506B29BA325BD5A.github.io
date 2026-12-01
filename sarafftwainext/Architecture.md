---
layout: default
title: Saraff.Twain.Extensions — Architecture
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Architecture

`Saraff.Twain.Extensions` is a thin adapter over `Saraff.Twain.Twain32`. It does not implement
TWAIN itself; it restructures the core API into a manager/source/capability model.

## Layers

```mermaid
flowchart LR
    App["Application<br/>WinForms / WPF"] --> Dsm["XDsm<br/>manager wrapper"]
    Dsm --> Ds["XDs<br/>source wrapper"]
    Ds --> Cap["XCapability&lt;T&gt;<br/>typed capability"]
    Cap --> Val["XCapabilityValue&lt;T&gt;<br/>allowed value"]
    Dsm --> T["Twain32<br/>Saraff.Twain.NET"]
    Ds --> T
    Cap --> T
    T --> DSM["TWAIN DSM"]
    DSM --> Device["Data Source"]
```

| Layer | Responsibility |
|---|---|
| `XDsm` | Creates or adopts `Twain32`, enumerates sources, subscribes to transfer events, stores callbacks |
| `XDs` | Identifies one source, opens/closes it, exposes capabilities and transfer helpers |
| `XCapability<T>` | Reads and writes one `TwCap` with a typed value |
| `XCapabilityValue<T>` | Represents one allowed value and whether it is current/default |
| `Twain32` | The real TWAIN session, image decoding and WinForms/WPF integration |

## Ownership

| Object | Owns | Disposal |
|---|---|---|
| `XDsm` | `Twain32` when created by `XDsm.Create(...)` or when `isOwns: true` | `Dispose()` unsubscribes and disposes the owned session |
| `XDs` | Nothing; it references `XDsm` | Lightweight wrapper; call `Close()` to close the source |
| `XCapability<T>` | Nothing; it references `XDs` | No disposal |
| `XCapabilityValue<T>` | Nothing; it references `XCapability<T>` | No disposal |

`XDsm.Create(Twain32, isOwns: false)` is the sharing path: the caller keeps ownership of the
`Twain32` component and disposes it separately. `XDsm` still subscribes to its events and
unsubscribes in `Dispose()`.

Only one `XDs` source is opened at a time in a `Twain32` session. `XDs.Open()` switches the
session to its source and closes the previous one when necessary.

## Session lifecycle

1. `XDsm.Create(...)` creates or adopts `Twain32` and subscribes to `EndXfer`, `XferDone`,
   `SetupMemXferEvent`, `MemXferEvent`, `SetupFileXferEvent`, `FileXferEvent`,
   `AcquireCompleted` and `AcquireError`.
2. The first access to `XDsm.Twain32` calls `Twain32.OpenDSM()` and throws
   `InvalidOperationException` if the DSM cannot be opened.
3. `XDsm.DataSources` reads `Twain32.SourcesCount` and yields `XDs` wrappers. It does not open a
   source.
4. `XDs.Identity`, `IsDefault` and `IsTwain2Compatible` query the manager and do not open the
   source.
5. `XDs.Open()` calls `OpenDataSource()`; `Set`, `Values`, `IsCurrent`, `IsDefault` and the
   transfer helpers call `Open()` automatically.
6. `XDsm.Dispose()` clears callbacks, unsubscribes from all events and optionally disposes
   `Twain32`.

```mermaid
stateDiagram-v2
    [*] --> Created: XDsm.Create()
    Created --> DsmOpen: first Twain32 access
    DsmOpen --> SourceOpen: XDs.Open() / transfer
    SourceOpen --> SourceOpen: capability operations
    SourceOpen --> DsmOpen: XDs.Close()
    DsmOpen --> Disposed: XDsm.Dispose()
    SourceOpen --> Disposed: XDsm.Dispose()
    Disposed --> [*]
```

## Capability flow

`XDs.GetCapability<T>(TwCap)` only creates a wrapper. The first operation that needs the source
calls the internal `EnsureOpened()` path:

```mermaid
sequenceDiagram
    participant App
    participant Cap as XCapability&lt;T&gt;
    participant Ds as XDs
    participant T as Twain32

    App->>Ds: GetCapability&lt;T&gt;(TwCap.XResolution)
    Ds-->>App: XCapability&lt;T&gt;
    App->>Cap: Set(300f)
    Cap->>Ds: EnsureOpened()
    Ds->>T: OpenDataSource()
    Cap->>T: SetCap(TwCap.XResolution, 300f)
    App->>Cap: Values
    Cap->>T: GetCap(TwCap.XResolution)
    T-->>Cap: Range / array / value
    Cap-->>App: IEnumerable&lt;XCapabilityValue&lt;T&gt;&gt;
```

`Values` converts the TWAIN `Range`, `object[]`, single value or string into individual typed
values. `XCapabilityValue<T>.Set()` calls back into `XCapability<T>.Set(Value)`.

## Transfer flow

The transfer helpers store callbacks on `XDsm` because the core events are raised by `Twain32`:

```mermaid
flowchart TB
    A["XDs.NativeTransfer(result, info, complete, error)"] --> B["EnsureOpened()"]
    B --> C["Twain32.Capabilities.XferMech.Set(TwSX.Native)"]
    C --> D["XDsm.NativeTransferCallback = result"]
    D --> E["Twain32.Acquire()"]
    E --> F["EndXfer"]
    F --> G["XDsm._EndXfer -> result"]
```

The same pattern applies to memory, memory-file and disk-file transfers, with different callback
properties and event arguments. See [Image transfers](./Transfers.md).

## Threading

TWAIN is a single-threaded, window-message-oriented API:

* Create and use `XDsm`, `XDs` and `XCapability<T>` on one thread, normally the UI/STA thread.
* `Twain32` enforces that session operations run on the same managed thread and throws
  `InvalidOperationException` otherwise.
* Transfer callbacks run on the TWAIN/UI thread. Marshal to another thread explicitly if needed.
* The wrappers themselves are not thread-safe and add no synchronization.

## Deliberate limitations

* `XDs` is not `IDisposable`; source lifetime belongs to the manager. Use `Close()` when you need
  to release the source before disposing `XDsm`.
* A single `XDsm` holds one set of callbacks, so it supports one acquisition at a time.
* The library does not add a task-based API; acquisition is callback-driven, matching `Twain32`.
* Image decoding of raw memory chunks remains the responsibility of the core image pipeline.
* The wrapper does not hide TWAIN errors; expect `TwainException`,
  `InvalidOperationException` and standard conversion exceptions.

## Design rules

* Factories validate arguments and throw `ArgumentNullException`.
* Getters on `XDs` do not open or switch sources as a side effect; `Twain32` is side-effect-free.
* `XDsm.Dispose()` is idempotent and must be safe to call twice.
* Capability conversion is culture-invariant and accepts enums, their underlying values and
  strings.
