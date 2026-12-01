---
layout: default
title: Saraff.Twain.Extensions — Samples
---
[All products](../) / [Saraff.Twain.Extensions](./index.md)
# Samples

The snippets below use `net8.0-windows` with WinForms and the current `1.0.3` API. The same code
works on `net462`. They assume a form with an `XDsm _dsm` field (see [Lifecycle in a form](#lifecycle-in-a-form)).

## Populate a source list

```csharp
using System.Linq;
using Saraff.Twain.Extensions;

this.sourcesCombo.DataSource = this._dsm.DataSources
    .Select(x => x.Identity.Name)
    .ToList();
```

`DataSources` is lazy. Materialize it once so that the selected index stays stable.

Show more identity information:

```csharp
foreach (var source in this._dsm.DataSources)
{
    Console.WriteLine(
        $"{source.Identity.Manufacturer} | " +
        $"{source.Identity.Family} | " +
        $"{source.Identity.Name} | " +
        $"TWAIN {source.Identity.ProtocolVersion} | " +
        $"default={source.IsDefault} | " +
        $"2.x={source.IsTwain2Compatible}");
}
```

## Build a resolution picker

Wrap each `XCapabilityValue<T>` so the combo box can render it and apply it later:

```csharp
using Saraff.Twain.Extensions;

internal sealed class ResolutionItem
{
    private readonly XCapabilityValue<float> _value;

    public ResolutionItem(XCapabilityValue<float> value)
    {
        this._value = value;

        var suffix = value.IsCurrent
            ? " (current)"
            : value.IsDefault
                ? " (default)"
                : string.Empty;

        this.Text = $"{value.Value:N0} dpi{suffix}";
    }

    public string Text { get; }

    public override string ToString() => this.Text;

    public void Apply() => this._value.Set();
}
```

Populate the combo box:

```csharp
using System.Linq;
using Saraff.Twain;
using Saraff.Twain.Extensions;

var source = this._dsm.DataSources.ElementAtOrDefault(this.sourcesCombo.SelectedIndex);
if (source == null)
{
    return;
}

this.resolutionCombo.Items.Clear();
foreach (var value in source.GetCapability<float>(TwCap.XResolution).Values)
{
    this.resolutionCombo.Items.Add(new ResolutionItem(value));
}
```

Apply the selected value:

```csharp
private void ResolutionCombo_SelectedIndexChanged(object sender, EventArgs e)
{
    if (this.resolutionCombo.SelectedItem is ResolutionItem item)
    {
        item.Apply();
    }
}
```

`IsCurrent` and `IsDefault` contact the source. The constructor reads them once per item; for very
large ranges, read the current and default values once and compare them locally instead.

## Fluent scan and save

```csharp
using System;
using System.Drawing.Imaging;
using Saraff.Twain;
using Saraff.Twain.Extensions;

source
    .GetCapability<float>(TwCap.XResolution).Set(_ => 300f).DataSource
    .GetCapability<float>(TwCap.YResolution).Set(_ => 300f).DataSource
    .GetCapability<TwPixelType>(TwCap.IPixelType).Set(_ => TwPixelType.RGB).DataSource
    .NativeTransfer(
        result: e =>
        {
            using (var image = e.Image)
            {
                image.Save(
                    $"scan-{DateTime.Now:yyyyMMdd-HHmmss}.png",
                    ImageFormat.Png);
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

## Inspect support before showing a setting

```csharp
var capability = source.GetCapability<float>(TwCap.XResolution);
var support = capability.IsSupported;

this.resolutionCombo.Enabled =
    (support & TwQC.Get) != 0 &&
    (support & TwQC.Set) != 0;

if ((support & TwQC.Reset) != 0)
{
    this.resetResolutionButton.Enabled = true;
}
```

## Automatic document feeder

```csharp
source
    .GetCapability<bool>(TwCap.FeederEnabled).Set(_ => true).DataSource
    .GetCapability<bool>(TwCap.AutoFeed).Set(_ => true).DataSource
    .GetCapability<bool>(TwCap.DuplexEnabled).Set(_ => false).DataSource;
```

Whether you receive one callback per page or one multi-page file depends on the source and the
transfer mode. For multi-page output, prefer `FileTransfer` or `MemFileTransfer` and check the
source's `ICAP_XFERCOUNT` and `ICAP_IMAGEFILEFORMAT` support.

## File transfer

```csharp
using System;
using System.IO;
using Saraff.Twain;
using Saraff.Twain.Extensions;

var directory = Path.Combine(Path.GetTempPath(), "twain-scans");
Directory.CreateDirectory(directory);

source
    .GetCapability<TwFF>(TwCap.ImageFileFormat).Set(_ => TwFF.Jfif).DataSource
    .FileTransfer(
        setupCallback: e =>
        {
            e.FileName = Path.Combine(directory, $"scan-{Guid.NewGuid():N}.jpg");
        },
        transferCallback: e =>
        {
            Console.WriteLine($"Saved {e.ImageFileXfer.FileName} ({e.ImageFileXfer.Format})");
        },
        errorCallback: e => Console.Error.WriteLine(e.Exception));
```

## Memory file transfer

```csharp
using System;
using System.IO;

var file = File.Create("scan.jpg");
try
{
    source.MemFileTransfer(
        setupCallback: e => Console.WriteLine($"{e.ImageInfo.ImageWidth}x{e.ImageInfo.ImageLength}"),
        transferCallback: e => file.Write(e.ImageMemXfer.ImageData, 0, e.ImageMemXfer.ImageData.Length),
        completeCallback: () => file.Dispose(),
        errorCallback: e =>
        {
            file.Dispose();
            Console.Error.WriteLine(e.Exception);
        });
}
catch
{
    file.Dispose();
    throw;
}
```

## Lifecycle in a form

```csharp
public partial class ScanForm : Form
{
    private readonly XDsm _dsm = XDsm.Create(isShowUI: true);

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

Do not dispose the `XDsm` while a transfer is running. The callbacks are stored on the manager and
the TWAIN session lives inside it.

## Legacy samples

The original WinForms samples are still linked from the core documentation:

* [Saraff.Twain.NET Extensions samples (legacy)](../sarafftwain/samples/cs-extensions.md)
* [Saraff.Twain.NET C# samples](../sarafftwain/samples/cs.md)

They target the old package and should be used as UI inspiration only; the code on this page
reflects the current `1.0.3` API.
