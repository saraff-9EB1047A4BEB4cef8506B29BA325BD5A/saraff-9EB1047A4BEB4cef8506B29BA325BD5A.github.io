---
layout: default
title: SARAFF DjVuFolio
lang: en
description: "SARAFF DjVuFolio is a free DjVu page archiver for Windows and Linux: create .djvu from images, folders and PDF, manage the outline, run OCR, scan with TWAIN and extract pages with path restoration."
image: /dvfolio/content/social-card.jpg
translations:
  - lang: ru
    url: /dvfolio/
  - lang: en
    url: /dvfolio/en/
  - lang: x-default
    url: /dvfolio/
schema:
  "@context": "https://schema.org"
  "@type": "SoftwareApplication"
  name: "SARAFF DjVuFolio"
  alternateName: "DjVuFolio"
  applicationCategory: "UtilitiesApplication"
  operatingSystem: "Windows 10/11 x64, Linux x64"
  inLanguage: "en"
  description: "Free DjVu page archiver: create .djvu from images, folders and PDF, manage the outline, scan with TWAIN, run OCR, export to PDF and multipage TIFF, and extract pages with path restoration."
  url: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dvfolio/en/"
  downloadUrl: "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest"
  license: "https://www.gnu.org/licenses/old-licenses/gpl-2.0.html"
  isAccessibleForFree: true
  screenshot: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dvfolio/content/screen.png"
  image: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dvfolio/content/social-card.jpg"
  offers:
    "@type": "Offer"
    price: "0"
    priceCurrency: "USD"
  sameAs:
    - "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver"
---

[All products](../../) | [Русский](../) | **English**

# SARAFF DjVuFolio

[![Download latest release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest)
[![CI](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/actions/workflows/ci.yml/badge.svg)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/actions/workflows/ci.yml)
[![license: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue?style=flat&logo=gnu)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)
![platforms: Windows, Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-0078D4?style=flat)

<p align="center">
  <img src="../content/DjVuFolio.svg" alt="SARAFF DjVuFolio" width="128" height="128">
</p>

**SARAFF DjVuFolio** is a free DjVu page archiver for Windows and Linux. It builds
bundled `.djvu` documents from images, folders and PDF, manages the archive outline
as an internal file system, scans pages, recognizes text with OCR and extracts
pages with original path restoration.

<p align="center">
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20x64-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Download SARAFF DjVuFolio for Windows x64"></a>
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest"><img src="https://img.shields.io/badge/Download-Linux%20x64-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Download SARAFF DjVuFolio for Linux x64"></a>
</p>

<p align="center">
  <picture>
    <source srcset="../content/screen.webp" type="image/webp">
    <img src="../content/screen.png" alt="SARAFF DjVuFolio main window: archive tree, page thumbnails and preview" width="1362" height="892" loading="eager" fetchpriority="high">
  </picture>
</p>

[Open full-size screenshot](../content/screen.png)

| | |
|---|---|
| **Product** | SARAFF DjVuFolio (GUI `DjVuFolio`, CLI `dvfolio`) |
| **Latest release** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest) |
| **Platforms** | Windows 10/11 x64, Linux x64 |
| **UI** | Avalonia 11, .NET 10 |
| **Repository** | [Saraff.DjVu.Archiver](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver) |
| **License** | GNU GPL v2 or later (`GPL-2.0-or-later`) |
| **Support** | Community (GitHub Issues), Pro Support (annual subscription) |

## Quick start in 30 seconds

1. Download the build for your OS from the [latest release](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest).
2. **Windows:** run `SARAFF.DjVuFolio-Setup-<version>-x64.exe` (or unpack the
   portable ZIP). **Linux:** unpack the archive and run `sudo ./install-linux.sh`.
3. Create an archive from files, a folder or PDF:

```text
dvfolio create out.djvu D:\scans
dvfolio create out.djvu --pdf input.pdf --pages 1-10 --dpi 300
dvfolio extract out.djvu --out D:\restore --format png
dvfolio doctor
```

In the GUI use "Create from files" or "Create from folder", then manage the
archive tree, add PDF files, run OCR or export the result. `dvfolio doctor`
reports the availability of DjVuLibre, the native shim and other dependencies.

## Features

- creation of bundled DjVu from TIFF (including multipage), PNG, JPEG, BMP,
  WebP and GIF;
- folder and file hierarchy stored in the `Saraff_Archiver_Tree` manifest and
  the `NAVM` outline;
- adding, inserting, renaming, moving and deleting nodes, including
  drag-and-drop and multi-selection;
- extraction to DjVu pages, multipage TIFF, PNG, JPEG, BMP and WebP with
  original path restoration;
- PDF import via PDFium with preservation of existing text layers;
- OCR via Tesseract (`rus` and `eng` models bundled) and PDF export via
  SkiaSharp with an invisible text layer;
- multipage TIFF export;
- scanning through TwainAux (out-of-process host) and TwainX;
- asynchronous thumbnails, page preview, operation progress and cancellation;
- user compression profiles and application settings;
- shell integration: Explorer context menu for files and folders, Dolphin and
  Nautilus actions on Linux, and `.djvu`/`.djv` association;
- recoverable editing: cancelling creation or editing never corrupts the
  source archive.

## Download

[![Latest release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest)

The badge above always opens the latest published GitHub Release. Every
release contains the following assets:

| Platform | Asset | Notes |
|---|---|---|
| Windows x64 | `SARAFF.DjVuFolio-Setup-<version>-x64.exe` | Inno Setup installer with optional Explorer context menu and `.djvu`/`.djv` association |
| Windows x64 | `SARAFF.DjVuFolio-<version>-win-x64.zip` | Portable package with GUI and CLI |
| Linux x64 | `SARAFF.DjVuFolio-<version>-linux-x64.tar.gz` | Archive with GUI, CLI and `install-linux.sh` |
| All | `SHA256SUMS.txt` | SHA-256 checksums for download verification |

Releases are built in GitHub Actions from `v*` tags (or manually via
`workflow_dispatch`). Builds and the installer are currently unsigned; verify
downloads against `SHA256SUMS.txt` in the release.

## Comparison with other tools

| Capability | SARAFF DjVuFolio | DjVuLibre CLI | Online PDF → DjVu converters |
|---|---|---|---|
| Integrated GUI for archive and outline management | Yes | No, command-line tools only | Usually no |
| Folder and page hierarchy inside `.djvu` | Yes (`Saraff_Archiver_Tree` + `NAVM`) | Manual work with `djvused` | No |
| PDF import with text layer | Yes, via PDFium | Via separate tools | Yes |
| Built-in OCR | Yes, Tesseract (`rus`/`eng`) | Not included, requires extra tools | Usually no |
| TWAIN scanning | Yes, TwainAux/TwainX | No | No |
| Extraction with path restoration | Yes | Manual | No |
| PDF and multipage TIFF export | Yes | No, DjVu only | Usually no |
| Works without uploading documents to the cloud | Yes | Yes | Depends on the service |
| License | GPL-2.0-or-later, free | GPL-2.0 | Varies |

DjVuFolio uses `libdjvulibre` and DjVuLibre CLI tools (`cjb2`, `c44`,
`cpaldjvu`, `djvm`, `djvused`) to work with the format, but combines them into
a single desktop product with a GUI, CLI and scanning support.

## Requirements

- Windows 10/11 x64 or Linux x64;
- .NET 10 Runtime for the framework-dependent packages (use the .NET 10 SDK to
  build from source);
- DjVuLibre runtime libraries and CLI tools (`cjb2`, `c44`, `cpaldjvu`, `djvm`,
  `djvused`) — `dvfolio doctor` checks them;
- TWAIN DSM and a scanner driver for scanning;
- PDFium, Tesseract and Leptonica native libraries for PDF/OCR features
  (bundled in the Windows package; system packages or compatible libraries on
  Linux).

## FAQ

**Is it really free?**
Yes. The Community build is distributed under GNU GPL v2 or later and permits
use for any purpose, including commercial. Pro Support is a service agreement,
not a paid license; the software itself remains under GPL.

**How is DjVuFolio different from DjVuLibre?**
DjVuLibre is a set of libraries and command-line utilities for DjVu. DjVuFolio
provides a desktop application and CLI that combine archive creation, folder
tree and outline management, PDF import, OCR, scanning and extraction with path
restoration.

**Why does Windows show a SmartScreen warning?**
Builds are published unsigned due to budget constraints. Verify download
integrity using `SHA256SUMS.txt` from GitHub Releases.

**Can I edit an existing `.djvu` archive?**
Yes: the tree and outline, adding, inserting, renaming, moving and deleting
nodes are available. Saving rebuilds the whole document; cancelling an
operation never corrupts the source archive.

**Does it need an internet connection?**
No, the application is a desktop tool. The `rus`/`eng` OCR models are bundled;
additional languages can be supplied via `TESSDATA_PREFIX` or `--tessdata`.

**Is there a Linux version?**
Yes, a `linux-x64` archive with the GUI, CLI and an install script is published.
Dolphin/Nautilus integration and scanning via TwainX are available on Linux.

## Documentation

- [English README](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/README.en.md)
- [README in Russian](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/README.md)
- [User guide (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/SARAFF.DjVuFolio-user-guide.md)
- [Editions and Pro Support (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/commercial.en.md)
- [Издания и Pro Support (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/commercial.md)
- [Release and publishing notes](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/RELEASE.md)
- [Changelog and releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases)
- [Third-party notices](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/THIRD-PARTY-NOTICES.md)
- [Issue tracker](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/issues)

## Editions and support

- **Community** — free build under GNU GPL v2 or later. The license permits
  use for any purpose, including commercial; support is provided through
  GitHub Issues without a guaranteed response time.
- **Pro Support** — annual support subscription for organizations: SLA,
  priority fixes, security fixes, deployment artifacts and closing documents.
  The software itself remains under GPL, and fixes go into public releases.

## Limitations

- Folder modes other than "single document" are not implemented yet.
- OCR requires the native shim or the `djvused` fallback with `tessdata`.
- PDF export does not carry the archive outline.
- Editing an archive rebuilds the entire document.
- Cancelling a scan deletes temporary pages acquired during that scan.
- Windows 11 shows classic registry context-menu verbs under
  "Show more options".
- The current build is unsigned; verify checksums from GitHub Releases.
