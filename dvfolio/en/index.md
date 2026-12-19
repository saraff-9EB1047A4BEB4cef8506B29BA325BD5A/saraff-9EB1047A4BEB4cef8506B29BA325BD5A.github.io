---
layout: default
title: SARAFF DjVuFolio
lang: en
description: "SARAFF DjVuFolio is a free DjVu page archiver for Windows and Linux: create .djvu from images, folders, PDF and scanners, manage a hierarchical outline, run OCR and text search, print to DjVu from any application via a virtual printer, export to PDF and TIFF, and extract pages with path restoration."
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
  description: "Free DjVu page archiver: create .djvu from images, folders, PDF and scanners, manage the outline, scan with TWAIN, run OCR and text search, print to DjVu from any application via a virtual printer, export to PDF and multipage TIFF, and extract pages with path restoration."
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
bundled `.djvu` documents from images, folders, PDF and scanners, manages the
archive outline as an internal file system, recognizes text with OCR and searches
it, prints from any application to `.djvu` via a virtual printer, exports
archives to PDF and multipage TIFF, and extracts pages with original path
restoration.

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
3. Create an archive from files, a folder, PDF or a scanner:

```text
dvfolio create out.djvu D:\scans
dvfolio create out.djvu --pdf input.pdf --pages 1-10 --dpi 300
dvfolio extract out.djvu --out D:\restore --format png
dvfolio ocr out.djvu --pages all --lang rus+eng
dvfolio export-pdf out.djvu out.pdf
dvfolio doctor
```

In the GUI use "Create from files", "Create from folder" or the scanner source,
then manage the archive tree and outline, add files and PDF, run OCR, search the
text layer or export the result. The UI includes undo/redo (Ctrl+Z/Ctrl+Y), a
job queue and "Copy as CLI command". Printing from any application to `.djvu` is
available via the **SARAFF DjVuFolio** virtual printer ("Settings → Virtual
printer" or `dvfolio print`). `dvfolio doctor` reports the availability of
DjVuLibre, the native shim and other dependencies.

## CLI

Besides `create`, `add`, `extract`, `ocr`, `export-pdf` and `export-tiff`:

```text
dvfolio create out.djvu --mode mirror D:\scans --sort name
dvfolio add out.djvu --pdf input.pdf --at "Документы" --pages 1-5
dvfolio rotate out.djvu "Документы/scan.tif" --angle 90
dvfolio title out.djvu "Документы/scan.tif" "Title page"
dvfolio search out.djvu "text to find" --json
dvfolio export-text out.djvu book.txt --node "Документы" --page-markers
dvfolio languages list
dvfolio profiles list
dvfolio integrate status
dvfolio print printer install
dvfolio print watch --output D:\Printed --dpi 300
```

`info` and `test` (archive verification), `plan create|extract` (preview without
writing), `mkdir`, `rename`, `move`, `rm`, `scan`, `integrate`, `version` and
`help` are also available, along with the subcommands
`languages list|add|remove`, `profiles list|import|export`,
`print printer install|status|uninstall`, `print watch` and `print convert`.
Extraction restores original paths by default (disable with `--no-restore-paths`);
`extract` supports `--dry-run`, `--strip-root`/`--flat`, `--multipage`,
`--sidecar`, `--keep-extension` and `--no-reencode`, while `--sort name|date|size`
and `--merge-policy merge|replace|suffix` are available for folders and adding.
Common options: `--jobs`, `--temp`, `--log`, `--progress`, `--yes`, `--backup`,
`--quiet`, `--verbose`.

## Virtual printer (print to DjVu)

Printing from any application is converted to `.djvu` automatically:

```text
dvfolio print printer install
dvfolio print watch --output D:\Printed --dpi 300
dvfolio print watch --archive archive.djvu --at "Printed" --ocr
dvfolio print convert input.pdf --output D:\Printed
dvfolio print printer status
dvfolio print printer uninstall
```

- `print printer install` creates the **SARAFF DjVuFolio** printer: on Windows
  it uses the built-in `Microsoft Print To PDF` driver with a local file port
  `PrintInbox\print.pdf` (UAC confirmation is required); on Linux it installs a
  CUPS `dvfolio` backend and PPD (via `pkexec`, or run as root). On Windows the
  driver writes to a single fixed file, so concurrently submitted jobs may
  overwrite each other — print one job at a time (on Linux every job gets a
  unique name);
- `print watch` monitors the inbox (default
  `%AppData%\SARAFF\DjVuFolio\PrintInbox`, on Linux the user configuration
  directory) and converts ready PDFs into a new archive in `--output` or appends
  pages to `--archive --at <folder>`; `--once` processes current files once,
  `--keep-source` keeps the source PDFs;
- Settings → Virtual printer enables print receiving and installs/removes the
  printer; when enabled, the GUI starts the receiver on launch; settings are
  stored in `printing.json`;
- failed jobs are moved to `PrintInbox\failed` with a matching `.error.txt`;
  successful jobs are deleted (or stored in `processed`).

## Features

- creation of bundled DjVu from TIFF (including multipage), PNG, JPEG, BMP,
  WebP, GIF and PNM;
- folder import modes: single document, one document per file (`per-file`),
  folder mirror (`mirror`) and one document per folder (`per-folder`) — in the
  CLI (`--mode`) and the Create Archive wizard;
- folder and file hierarchy stored in the `Saraff_Archiver_Tree` manifest and
  the `NAVM` outline, including empty folders;
- adding, inserting, renaming, moving and deleting nodes, including "Delete
  keeping pages"; drag-and-drop and multi-selection in the UI; page rotation
  and titles (`rotate`, `title`);
- direct editing of bundled/indirect containers: unchanged pages are copied
  byte-for-byte and the indirect structure is preserved, including documents
  with a shared `FORM:DJVI` component; a full rebuild is used only for
  nonstandard documents or when the native shim is missing;
- extraction to DjVu, TIFF, PNG, JPEG, BMP and WebP with original path
  restoration, conflict resolution (skip, overwrite, rename) and cleanup of
  partially created files on cancellation; multi-selection of nodes and
  folders for extraction and export (folders are processed before pages);
- PDF import via PDFium (page selection, DPI, password) with PDF metadata
  import (disable with `--no-pdf-metadata`) and existing text layers;
- OCR via Tesseract with bundled `rus`/`eng` models, text layer writing,
  confidence threshold, language model manager and a `tesseract`/`djvused`
  fallback; OCR on PDF import and export runs only on an explicit `--ocr` or
  UI checkbox;
- text layer search (case sensitivity, whole words, node or pages; Ctrl+Shift+F
  in the UI) and text export as UTF-8, optionally with page headers;
- PDF export via SkiaSharp with an invisible text layer, metadata and PDF
  bookmarks from the archive outline; `--no-text`, `--no-outline`,
  compression/quality, rotation (`--rotate`, `--use-page-rotation`) and
  metadata overrides are available;
- multipage TIFF export (`export-tiff` and a UI command);
- scanning through TwainAux (Windows, out-of-process host) and TwainX
  (Windows/Linux): automatic device capability discovery (DPI, mode, page
  size, brightness/contrast, ADF, duplex, page limit, driver UI), unsupported
  controls disabled and TwainAux → TwainX fallback; the scanner is available as
  a source in the Create Archive wizard, scanning into a new archive or adding
  pages to the current one;
- **SARAFF DjVuFolio** virtual printer: printing from any application is
  captured as PDF by the receiver (`dvfolio print watch`, UI settings) and
  automatically packed into a new `.djvu` or appended to an existing archive;
- scanned-page preview with rotation, deletion, reordering and
  brightness/contrast adjustments; cancelling a scan preserves already
  acquired pages;
- Create Archive wizard: files, folders, PDF and scanner; compression profile,
  DPI, hierarchy and root folder;
- asynchronous thumbnails, zoomable preview (Ctrl+wheel), fullscreen viewer
  (F11) and page-number navigation; "Tree", "Outline", "Journal" and "Jobs"
  tabs on the left, "Pages" and "Properties" in the middle; name search in the
  tree and "Copy as CLI command";
- job queue: sequential execution, cooperative pause/resume, cancellation,
  retry failed jobs, per-job log, open result and report export; the queue and
  journal windows are available before opening an archive;
- undo/redo of pending edits (Ctrl+Z/Ctrl+Y), unsaved-changes indicator, save
  (Ctrl+S) and Save As without modifying the source (Ctrl+Shift+S), hotkeys
  (Ctrl+N/O/S/E, Ctrl+F, Ctrl+Shift+F, Insert, Delete, F5, Space, F11,
  PgUp/PgDn, +/-, Ctrl+wheel);
- RU/EN localization with a language switch in settings; settings in
  `%AppData%/SARAFF/DjVuFolio/settings.json` (language, theme, profile/DPI,
  scanning, PDF/OCR, integration) and virtual printer settings in
  `printing.json`; user compression profiles in
  `%AppData%/SARAFF/DjVuFolio/profiles.json` (editor in settings, CLI
  `profiles list|import|export`);
- operation progress and cancellation, archive verification (`test`, F5) and
  environment diagnostics (`doctor`);
- shell integration: Explorer context menu for files and folders, Dolphin and
  Nautilus actions on Linux, and `.djvu`/`.djv` association (CLI `integrate`,
  installer and UI settings);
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
| Text layer search and text export | Yes (CLI and GUI) | Manual via `djvused` | No |
| Job queue with pause and retry | Yes | No | No |
| Print from any application to DjVu (virtual printer) | Yes (`print printer install`, `print watch`) | No | Usually no |
| Editing without a full rebuild | Yes, unchanged pages are copied | Manual | No |
| Works without uploading documents to the cloud | Yes | Yes | Depends on the service |
| License | GPL-2.0-or-later, free | GPL-2.0 | Varies |

DjVuFolio uses `libdjvulibre`, the native shim and DjVuLibre CLI tools (`cjb2`,
`c44`, `cpaldjvu`, `djvm`, `djvused`) to work with the format, but combines them
into a single desktop product with a GUI, CLI, scanning support and a virtual
printer.

## Requirements

- Windows 10/11 x64 or Linux x64;
- .NET 10 Runtime for the framework-dependent packages (use the .NET 10 SDK to
  build from source);
- for rendering and editing: `libdjvulibre`, the native shim (direct
  bundled/indirect container editor) and DjVuLibre CLI tools (`cjb2`, `c44`,
  `cpaldjvu`, `djvm`, `djvused`) for fallback rebuilding — `dvfolio doctor`
  checks their availability;
- TWAIN DSM and a scanner driver for scanning; the TWAIN Aux host is shipped
  for `net10`/`net8`/`net48` in `x64` and `x86` variants;
- PDFium, Tesseract and Leptonica native libraries for PDF/OCR features
  (bundled in the Windows package; system packages or compatible libraries on
  Linux);
- for the virtual printer: the built-in `Microsoft Print To PDF` driver on
  Windows and CUPS (with `pkexec` for installation) on Linux.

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
nodes, page rotation and titles are available. Bundled and indirect containers
are edited directly: unchanged pages are copied byte-for-byte and the indirect
structure is preserved. A full rebuild as bundled is used for nonstandard
documents and when the native shim is missing; Save As copies are always saved
as bundled. Cancellation and undo/redo never corrupt the source archive.

**Can I search the text?**
Yes. Search works over the text layer created by OCR or imported from PDF
(case sensitivity, whole words, node and page scope) via `dvfolio search` and
Ctrl+Shift+F in the GUI. Text export as UTF-8 with optional page headers is
available via `dvfolio export-text` and from the UI.

**Can I create several `.djvu` files at once?**
Yes. The Create Archive wizard and the CLI (`--mode per-file`, `mirror`,
`per-folder`) provide "one document per file", "folder mirror" and "one
document per folder" modes.

**Can I print documents straight to DjVu?**
Yes. The **SARAFF DjVuFolio** virtual printer (`dvfolio print printer install`,
"Settings → Virtual printer") prints from any application to PDF, and the
receiver (`dvfolio print watch` or the background receiver in the GUI) packs the
jobs into a new `.djvu` or appends pages to an existing archive. On Windows
print one job at a time because the driver writes to a single file; on Linux
every job gets a unique name.

**What happens when a scan is cancelled?**
Already acquired pages are preserved and opened in a preview window where they
can be rotated, reordered, deleted, adjusted for brightness/contrast or saved
as part of the archive.

**Does it need an internet connection?**
No, the application is a desktop tool. The `rus`/`eng` OCR models are bundled;
additional languages can be supplied via `TESSDATA_PREFIX`, `--tessdata`, the
`languages` command or the UI language manager.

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

- A full rebuild as bundled is used for nonstandard documents and when the
  native shim is missing; Save As copies are always saved as bundled.
- OCR on PDF import and export does not start automatically — it requires an
  explicit `--ocr` or the UI checkbox.
- OCR bundles only `rus` and `eng`; additional languages are supplied via
  `tessdata` (`TESSDATA_PREFIX`, `--tessdata`, the `languages` command or the
  UI language manager).
- Outline editing and extended page properties (DPI/rotation) are not yet in
  the UI (the `rotate`/`title` commands are available in the CLI).
- The job queue runs operations sequentially; pause is cooperative and takes
  effect at the next progress report.
- Page size, brightness, and contrast availability during scanning depends on
  TWAIN driver capabilities.
- On Windows the virtual printer uses a single fixed `print.pdf` file:
  concurrently submitted jobs may overwrite each other — print one job at a time
  (on Linux every job gets a unique name).
- Windows 11 shows classic registry context-menu verbs under
  "Show more options"; classic verbs receive one item while Linux Dolphin
  actions pass the whole selection (quick create uses the first source).
- The current build is unsigned; verify checksums from GitHub Releases.
