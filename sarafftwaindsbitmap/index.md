[All products](../)
# Saraff.Twain.DS.BitmapSource
Using a Saraff.Twain.DS.BitmapSource simplifies the creation of a Data Source, if it returns a bitmap. A Saraff.Twain.DS.BitmapSource overrides a OnImageNativeXfer, OnImageMemXfer and OnImageFileXfer methods.

Starting with version 2.1.0 the Data Source supports palette transfer (`DG_IMAGE / DAT_PALETTE8`) for 1, 4 and 8 bits per pixel.

## Current release: 2.1.7
* [NuGet package](https://www.nuget.org/packages/Saraff.Twain.DS.BitmapSource/2.1.7)
* [GitHub Release](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.BitmapSource/releases/tag/v2.1.7)
* Depends on [`Saraff.Twain.DS`](https://www.nuget.org/packages/Saraff.Twain.DS/1.3.4) 1.3.4.

Below is a simple example of a data source that returns a black square 100x100 96dpi RGB24.
## Step 1. Define a class of a Data Source
```c#
[Guid("185C9C7B-E6CA-4D50-8D8F-318809689A25")]
[DeviceProperties(
    96f, /*ICAP_PHYSICALWIDTH (DevicePropertiesAttribute or DataSource.OnCapabilityValueNeeded(CapabilityEventArgs))*/
    96f, /*ICAP_PHYSICALHEIGHT (DevicePropertiesAttribute or DataSource.OnCapabilityValueNeeded(CapabilityEventArgs))*/
    96f, /*ICAP_XNATIVERESOLUTION (DevicePropertiesAttribute or DataSource.OnCapabilityValueNeeded(CapabilityEventArgs))*/
    96f)] /*ICAP_YNATIVERESOLUTION (DevicePropertiesAttribute or DataSource.OnCapabilityValueNeeded(CapabilityEventArgs))*/
[ImageLayout(0f, 0f, 1.04167f, 1.04167f)]
[PlanarChunky(TwPC.Chunky,DefaultValue = TwPC.Chunky)] /*ICAP_PLANARCHUNKY (PlanarChunkyAttribute or DataSource.OnCapabilityValueNeeded(CapabilityEventArgs))*/
[PixelType(TwPixelType.RGB,DefaultValue = TwPixelType.RGB)] /*ICAP_PIXELTYPE (PixelTypeAttribute or DataSource.OnCapabilityValueNeeded(CapabilityEventArgs))*/
[XferMech(File = true)/*ICAP_XFERMECH*/, MemXferBufferSize(64*1024U /*64K*/)/*TW_SETUPMEMXFER.Preferred on DG_CONTROL / DAT_SETUPMEMXFER / MSG_GET operation*/]
public sealed class SampleDataSource:BitmapDataSource {
```
## Step 2. Initialize a capabilities
Because in our example uses the fixed values of the capabilities, we set them manually.

```c#
/// <summary>
/// Initializes a new instance of the <see cref="SampleDataSource"/> class.
/// </summary>
public SampleDataSource() {
    this[TwCap.XResolution].Value=new float[] { 96f };
    this[TwCap.XResolution].Value=(DefaultValue<float>)96f;
    this[TwCap.YResolution].Value=new float[] { 96f };
    this[TwCap.YResolution].Value=(DefaultValue<float>)96f;
}
```
## Step 3. Override a OnEnableDS method
```c#
/// <summary>
/// If showUI is <c>true</c>, the Source should display its user interface and wait for
/// the user to initiate an acquisition. If showUI is <c>false</c>,the Source should
/// immediately begin acquiring data based on its current configuration (a device that requires the
/// user to push a button on the device,such as a hand-scanner,will be “armed” by this operation and
/// will assert MSG_XFERREADY as soon as the Source has data ready for transfer). The Source should
/// fail any attempt to set a capability value (TWRC_FAILURE / TWCC_SEQERROR) until it returns to
/// State 4 (unless an exception approval exists via a CAP_EXTENDEDCAPS agreement).
/// Note: If the application has set showUI or CAP_INDICATORS to <c>true</c>, then the Source is
/// responsible for presenting the user with appropriate progress indicators regarding the
/// acquisition and transfer process. If showUI is set to <c>true</c>, CAP_INDICATORS is ignored
/// and progress and errors are always shown.
/// Note: It is strongly recommended that all Sources support being enabled without their User
/// Interface if the application requests (showUI = <c>false</c>). But if your
/// Source cannot be used without its User Interface, it should enable showing the Source
/// User Interface (just as if showUI = <c>true</c>) but return TWRC_CHECKSTATUS. All Sources,
/// however, must support the CAP_UICONTROLLABLE. This capability reports whether or
/// not a Source allows showUI = <c>false</c>. An application can use this capability to know
/// whether the Source-supplied user interface can be suppressed before it is displayed.
/// </summary>
/// <param name="showUI"><c>true</c> if DS should bring up its UI.</param>
/// <param name="modalUI"><c>true</c> if the DS's UI is modal.</param>
/// <param name="hwnd">For windows only - Application window handle.</param>
protected override void OnEnableDS(bool showUI,bool modalUI,IntPtr hwnd) {
    this.OnXferReady();

    base.OnEnableDS(showUI,modalUI,hwnd);
}
```
## Step 4. Override a Acquire method
```c#
/// <summary>
/// Acquire bitmap image.
/// </summary>
/// <returns>
/// The bitmap image.
/// </returns>
protected override Bitmap Acquire() {
    // return new image 100x100
    this._SetImageInfo();
    var _image = new Bitmap(100,100,PixelFormat.Format24bppRgb);
    _image.SetResolution(
        (float)this[TwCap.XResolution].Value,
        (float)this[TwCap.YResolution].Value);
    return _image;
}
```
## Step 5. Use a DataSourceAttribute
```c#
[assembly: DataSource(
    typeof(SampleDataSource),
    Country = TwCountry.BELARUS,
    Language = TwLanguage.RUSSIAN,
    MaxConnectionCount = 64)]
```

## Palette transfer

`BitmapDataSource` supports `24bppRgb`, `48bppRgb`, identity-grayscale `8bppIndexed` and palette `1bppIndexed`, `4bppIndexed`, `8bppIndexed` images.

To let an application request `TWPT_PALETTE`, declare it in `[PixelType]` and expose the palette bit depths through `ICAP_BITDEPTH`. `PixelTypeAttribute` is not inherited, so the attribute must be applied to the concrete Data Source:

```c#
[PixelType(TwPixelType.RGB,TwPixelType.Palette,DefaultValue = TwPixelType.RGB)]
public sealed class SampleDataSource:BitmapDataSource {
    public SampleDataSource() {
        this[TwCap.BitDepth].Value=new ushort[] { 1,4,8,24 };
        this[TwCap.BitDepth].Value=(DefaultValue<ushort>)8;
    }
}
```

The acquired bitmap may be any supported format. For a palette request the source:

* preserves the source bit depth when it is 1, 4 or 8 and `ICAP_BITDEPTH` is not set to a palette depth;
* otherwise converts the image to the requested 1, 4 or 8 bit indexed format;
* reports the image palette through `DG_IMAGE / DAT_PALETTE8` for `MSG_GET` and `MSG_GETDEFAULT`;
* transfers memory data as packed indices with `BytesPerRow = ceil(width * bits / 8)` and `TW_PALETTE8.NumColors = 2`, `16` or `256`;
* returns `TWRC_FAILURE` / `TWCC_BADPROTOCOL` for `DAT_PALETTE8` `MSG_SET` and `MSG_RESET`.

For 1-bit palette transfers `ICAP_BITORDER` defaults to `TWBO_MSBFIRST`. To allow `TWBO_LSBFIRST`, add `[LsbFirstSupported]` to the concrete Data Source; the source reverses the bits of each row during memory transfer. Native BMP transfers and palette-capable file formats (BMP, PNG and TIFF) embed the palette in the image format itself; JPEG is encoded as RGB. `ICAP_BITORDER` affects only 1-bit memory transfers.

## Samples
* [Saraff DirectX DS](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX) — TWAIN Data Source that captures video from a USB web camera and takes snapshots ([releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.DirectX/releases)). TWAIN Certified Driver ([entry 1649](https://resource.twain.org/twain-certified-drivers/entry/1649/)).
* [Saraff Screen DS](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.Screen) — TWAIN Data Source that exposes the screen as a scanner ([releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.Twain.DS.Screen/releases)). TWAIN Certified Driver ([entry 1650](https://resource.twain.org/twain-certified-drivers/entry/1650/)).

> The samples are maintained in their own repositories and track their own `Saraff.Twain.DS` versions; see the releases for details.

