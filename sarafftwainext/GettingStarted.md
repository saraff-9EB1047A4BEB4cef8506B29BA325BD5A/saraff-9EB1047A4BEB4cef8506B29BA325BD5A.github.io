---
layout: default
title: Saraff.Twain.Extensions — Getting Started
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Getting Started

This page takes you from an empty Windows project to a scanned image using `XDsm`, `XDs` and
`XCapability<T>`.

## 1. Install

```powershell
dotnet add package Saraff.Twain.Extensions --version 1.0.3
```

Or add the package reference manually:

```xml
<ItemGroup>
  <PackageReference Include="Saraff.Twain.Extensions" Version="1.0.3" />
</ItemGroup>
```

`Saraff.Twain.Extensions` depends on `Saraff.Twain` 1.0.35 or later; NuGet restores it automatically.

| Target framework | WinForms | WPF | TWAIN 1.x | TWAIN 2.x |
|---|---|---|---|---|
| `net462` | Yes | Yes | Yes | Yes |
| `net8.0-windows` | Yes | Yes | Yes | Yes |

The package contains both targets. The host application must still create the `Parent` window and
run the TWAIN session on the UI/STA thread, as with `Saraff.Twain.NET`.

## 2. Create the Data Source Manager

`XDsm` is the entry point. It wraps `Saraff.Twain.Twain32` and owns the TWAIN session when it is
created with the convenience factory:

```csharp
using Saraff.Twain;
using Saraff.Twain.Extensions;

var dsm = XDsm.Create(
    isTwain2Enable: false,   // request the TWAIN 2.x DSM when true
    isShowUI: true,          // show the data source UI
    language: TwLanguage.ENGLISH_USA,
    country: TwCountry.USA);
```

The convenience factory creates a `Twain32` instance and disposes it together with `XDsm`. Keep
`dsm` alive for the whole session. In a WinForms/WPF application make it a field and dispose it
with the form; a `using` block is only safe when no asynchronous TWAIN callbacks remain.

If the application already owns a `Twain32` component, share it instead:

```csharp
var sharedDsm = XDsm.Create(existingTwain32, isOwns: false);
```

`existingTwain32` is disposed by the application, not by `XDsm`.

The default language/country is `ENGLISH_USA` / `USA`. Pass explicit values to use a different
locale.

## 3. Enumerate data sources

`XDsm.DataSources` yields one lightweight `XDs` wrapper per installed data source. The wrapper does
not open the source until you ask it to.

```csharp
using System.Linq;

var sources = dsm.DataSources.ToList();

foreach (var source in sources)
{
    Console.WriteLine(
        $"{source.Identity.Manufacturer} {source.Identity.Name} " +
        $"(TWAIN {source.Identity.ProtocolVersion}, default: {source.IsDefault}, " +
        $"2.x compatible: {source.IsTwain2Compatible})");
}
```

`XDs.Identity` exposes `Manufacturer`, `Family`, `Name`, `Version` and `ProtocolVersion`.
`IsDefault` and `IsTwain2Compatible` are manager-level queries and do not open the source.

## 4. Open and close the data source

The lifecycle is explicit:

```csharp
var source = dsm.DataSources.ElementAtOrDefault(0);

source.Open();
try
{
    // The source is now open. source.Twain32 returns the session
    // without opening or switching sources as a side effect.
    Console.WriteLine(source.Twain32.SourcesCount);
}
finally
{
    source.Close();
}
```

The transfer helpers (`NativeTransfer`, `MemoryTransfer`, `MemFileTransfer`, `FileTransfer`) call
`Open()` automatically, so explicit `Open()` is only needed when you use `source.Twain32` directly.

`Open()` switches the session to this source if another source was selected, then calls
`Twain32.OpenDataSource()`. It throws `InvalidOperationException` when `OpenDataSource()` returns
`false`; source-level failures surface as `TwainException`. `Close()` closes the source only if it
is the currently selected one.

## 5. Configure capabilities

Capabilities are typed by the value they contain:

```csharp
source.GetCapability<float>(TwCap.XResolution).Set(300f);
source.GetCapability<float>(TwCap.YResolution).Set(300f);
source.GetCapability<TwPixelType>(TwCap.IPixelType).Set(TwPixelType.RGB);
source.GetCapability<bool>(TwCap.FeederEnabled).Set(true);
source.GetCapability<bool>(TwCap.DuplexEnabled).Set(false);
```

The fluent form returns the capability, so chains can continue through `DataSource`:

```csharp
source
    .GetCapability<float>(TwCap.XResolution).Set(_ => 300f).DataSource
    .GetCapability<float>(TwCap.YResolution).Set(_ => 300f).DataSource
    .GetCapability<TwPixelType>(TwCap.IPixelType).Set(_ => TwPixelType.RGB).DataSource
    .GetCapability<bool>(TwCap.FeederEnabled).Set(_ => true).DataSource;
```

Use the exact TWAIN value type. See [Capabilities](./Capabilities.md) for the type table, allowed
values, `IsSupported` and `Reset`.

## 6. Acquire an image

Native transfer is the simplest mode and returns a ready `System.Drawing.Image` (or
`System.Windows.Media.ImageSource` through `e.ImageSource`):

```csharp
using System.Drawing.Imaging;

source.NativeTransfer(
    e =>
    {
        using (var image = e.Image)
        {
            image.Save("scan.png", ImageFormat.Png);
        }
    },
    imageInfoCallback: e =>
    {
        var info = e.GetImageInfo();
        Console.WriteLine($"{info.ImageWidth}x{info.ImageLength} @ {info.XResolution} dpi");
    },
    completeCallback: () => Console.WriteLine("Acquisition completed"),
    errorCallback: e => Console.Error.WriteLine(e.Exception));
```

On a UI thread with an existing message loop, the call returns after acquisition has been started;
in a console app, `Acquire()` runs a modal message loop and the call blocks until acquisition
completes. The callbacks run on the TWAIN/UI thread. Keep the `XDsm` and `XDs` instances alive until
the callbacks have completed.

Other transfer modes are described in [Image transfers](./Transfers.md).

## 7. Dispose

`XDsm` is a `Component`; dispose it when the session is finished:

```csharp
dsm.Dispose();
```

`Dispose()`:

1. clears all transfer callbacks;
2. unsubscribes from the `Twain32` events;
3. disposes the owned `Twain32` (when `isOwns` is `true`);
4. is safe to call more than once.

Do not keep using `dsm.Twain32` or `source.Twain32` after the owning `XDsm` has been disposed; the
`XDsm` property then throws `ObjectDisposedException`.

## Lifecycle at a glance

```mermaid
sequenceDiagram
    participant App as Application
    participant Dsm as XDsm
    participant Ds as XDs
    participant T as Twain32
    participant Device as DSM / Data Source

    App->>Dsm: Create()
    App->>Dsm: DataSources
    App->>Ds: GetCapability&lt;T&gt;()
    Ds->>T: EnsureOpened / OpenDataSource
    T->>Device: OpenDS / EnableDS
    App->>Ds: NativeTransfer()
    Ds->>T: Capabilities.XferMech.Set(Native)
    Ds->>T: Acquire()
    Device-->>T: image
    T-->>Ds: EndXfer
    Ds-->>App: result callback
    App->>Dsm: Dispose()
```

## Complete WinForms outline

```csharp
using System;
using System.Drawing.Imaging;
using System.Linq;
using System.Windows.Forms;
using Saraff.Twain;
using Saraff.Twain.Extensions;

public partial class ScanForm : Form
{
    private readonly XDsm _dsm = XDsm.Create(isShowUI: true);
    private readonly ComboBox _sourcesCombo = new ComboBox();
    private readonly Button _scanButton = new Button { Text = "Scan" };

    public ScanForm()
    {
        this._sourcesCombo.DropDownStyle = ComboBoxStyle.DropDownList;
        this._sourcesCombo.DataSource = this._dsm.DataSources
            .Select(x => x.Identity.Name)
            .ToList();

        this._scanButton.Click += this.ScanButton_Click;
        this.Controls.Add(this._sourcesCombo);
        this.Controls.Add(this._scanButton);
    }

    private void ScanButton_Click(object sender, EventArgs e)
    {
        var source = this._dsm.DataSources
            .ElementAtOrDefault(this._sourcesCombo.SelectedIndex);

        if (source == null)
        {
            return;
        }

        source
            .GetCapability<float>(TwCap.XResolution).Set(_ => 300f).DataSource
            .GetCapability<float>(TwCap.YResolution).Set(_ => 300f).DataSource
            .NativeTransfer(
                x =>
                {
                    using (var image = x.Image)
                    {
                        image.Save($"scan-{DateTime.Now:yyyyMMdd-HHmmss}.png", ImageFormat.Png);
                    }
                },
                errorCallback: x => MessageBox.Show(this, x.Exception.Message));
    }

    protected override void Dispose(bool disposing)
    {
        if (disposing)
        {
            this._dsm.Dispose();
        }
        base.Dispose(disposing);
    }
}
```

The sample keeps the `XDsm` alive for the lifetime of the form. That is important: callbacks and
the TWAIN session live inside `XDsm`, and disposing it cancels the pending acquisition.
