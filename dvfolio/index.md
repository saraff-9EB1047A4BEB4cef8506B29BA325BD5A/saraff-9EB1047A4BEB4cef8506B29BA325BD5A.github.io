---
layout: default
title: SARAFF DjVuFolio
---

[All products](../)
# SARAFF DjVuFolio

[![Download latest release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest)
[![CI](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/actions/workflows/ci.yml/badge.svg)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/actions/workflows/ci.yml)
![license: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue?style=flat&logo=gnu)

<p align="center">
  <img src="./content/DjVuFolio.svg" alt="SARAFF DjVuFolio" width="128" height="128">
</p>

**SARAFF DjVuFolio** is a DjVu page archiver for Windows and Linux. It builds
bundled `.djvu` documents from images and folders, manages the archive outline
as an internal file system, scans pages, imports PDF, recognizes text with OCR,
and extracts pages with original path restoration.

![SARAFF DjVuFolio main window](./content/screen.png)

[Download full-size screenshot](./content/screen.png)

| | |
|---|---|
| **Product** | SARAFF DjVuFolio (GUI `DjVuFolio`, CLI `dvfolio`) |
| **Latest release** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest) |
| **Platforms** | Windows 10/11 x64, Linux x64 |
| **UI** | Avalonia 11 |
| **Runtime** | .NET 10 |
| **Repository** | [Saraff.DjVu.Archiver](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver) |
| **License** | GPL-2.0-or-later |
| **Support** | Community (GitHub Issues), Pro Support (annual subscription) |

## Download

[![Download latest release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/releases/latest)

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

## Features

- creation of bundled DjVu from TIFF (including multipage), PNG, JPEG, BMP,
  WebP and GIF;
- folder and file hierarchy stored in the `Saraff_Archiver_Tree` manifest and
  the `NAVM` outline;
- adding, inserting, renaming, moving and deleting nodes, with drag-and-drop
  and multi-selection;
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

## CLI

The `dvfolio` command-line tool ships with the application and exposes the
same core operations as the GUI:

```text
dvfolio doctor
dvfolio create out.djvu D:\scans --json
dvfolio tree out.djvu
dvfolio add out.djvu new.tif --at "2024/01"
dvfolio extract out.djvu --out D:\restore --format png
dvfolio create out.djvu --pdf input.pdf --pages 1-10 --dpi 300
dvfolio ocr archive.djvu --pages all --lang rus+eng
dvfolio export-pdf archive.djvu out.pdf --text-layer
dvfolio export-tiff archive.djvu out.tif --node "Documents" --pages 1-5,8
dvfolio integrate install
dvfolio profiles list
```

`dvfolio doctor` reports the availability of DjVuLibre tools, the native shim
and other runtime dependencies.

## Requirements

- Windows 10/11 x64 or Linux x64;
- .NET 10 runtime for framework-dependent packages (or build from source with
  the .NET 10 SDK);
- DjVuLibre runtime libraries and CLI tools (`cjb2`, `c44`, `cpaldjvu`, `djvm`,
  `djvused`) — `dvfolio doctor` checks them;
- TWAIN DSM and a scanner driver for scanning;
- PDFium, Tesseract and Leptonica native libraries for PDF/OCR features
  (bundled in the Windows package; system packages or compatible libraries on
  Linux).

## Documentation

- [Russian README](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/README.md)
- [English README](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/README.en.md)
- [User guide (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/SARAFF.DjVuFolio-user-guide.md)
- [Editions and Pro Support (Russian)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/commercial.md)
- [Editions and Pro Support (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/commercial.en.md)
- [Release and publishing notes](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/docs/RELEASE.md)
- [Third-party notices](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/blob/master/THIRD-PARTY-NOTICES.md)
- [Issue tracker](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.DjVu.Archiver/issues)

## Editions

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
