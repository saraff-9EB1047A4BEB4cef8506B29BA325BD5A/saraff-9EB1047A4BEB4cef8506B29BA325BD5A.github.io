---
layout: default
title: "HomeBuh HB — personal accounting for Windows"
lang: en
description: "HomeBuh HB (HomeBuh 3.0) is a free personal accounting system for Windows: accounts and categories, income and expenses, currencies and exchange rates (Bank of Russia, National Bank of Belarus), deposits, liabilities, reports and OLAP analytics, a WinForms client, an HTTP server, a web client and an MSI installer."
image: /hb/content/social-card.jpg
translations:
  - lang: ru
    url: /hb/
  - lang: en
    url: /hb/en/
  - lang: x-default
    url: /hb/
schema:
  - "@context": "https://schema.org"
    "@type": "SoftwareApplication"
    name: "HomeBuh HB"
    alternateName: "HomeBuh 3.0"
    applicationCategory: "FinanceApplication"
    operatingSystem: "Windows 10/11 x64"
    inLanguage: "en"
    description: "Free personal accounting system: accounts and categories, income and expenses, currencies and CBR RF/NBRB rates, deposits, liabilities, reports and OLAP analytics, multi-user access with ACL, a WinForms client, an HTTP server and a web client."
    url: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/hb/en/"
    downloadUrl: "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest"
    license: "https://www.gnu.org/licenses/gpl-3.0.html"
    isAccessibleForFree: true
    screenshot: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/hb/content/screen-en.png"
    image: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/hb/content/social-card.jpg"
    featureList:
      - "Accounts, categories, groups and operations: income, expenses, transfers, currency operations, deposits, liabilities"
      - "Multi-currency: currency catalog, denominations, CBR RF and NBRB rates, balance conversion"
      - "Reports and OLAP reports with Excel and CSV export"
      - "Multi-user support: roles, ACL, tablespaces, password change"
      - "Two transports: local in-process (LocalDB) and remote HTTP (JWT + refresh)"
      - "WinForms client with tree navigation, docking and dark theme"
      - "Thin React/TypeScript web client packaged for Docker"
      - "UI and server message localization: Russian and English"
      - "x64 MSI installer with component and transport selection"
    offers:
      "@type": "Offer"
      price: "0"
      priceCurrency: "USD"
    sameAs:
      - "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB"
  - "@context": "https://schema.org"
    "@type": "FAQPage"
    mainEntity:
      - "@type": "Question"
        name: "Is HomeBuh HB really free?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Yes. The project is distributed under the GNU GPL v3.0 license and allows use for any purpose, including commercial. Community support is provided via GitHub Issues without a guaranteed response time."
      - "@type": "Question"
        name: "Do I need to install .NET separately?"
        acceptedAnswer:
          "@type": "Answer"
          text: "No. The MSI installer contains self-contained win-x64 builds of the components. .NET SDK 10 is only required to build from source."
      - "@type": "Question"
        name: "What is required to run HomeBuh HB?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Windows 10/11 x64 and SQL Server Express LocalDB. The Web UI component requires Docker; building from source requires .NET SDK 10 and Node.js 24."
      - "@type": "Question"
        name: "How does the WinForms client differ from the web client?"
        acceptedAnswer:
          "@type": "Answer"
          text: "HB.Client.Tree is the full desktop client with tree navigation, docking, all operations, currency providers, OLAP in Excel and themes. HB.Web is a thin React client for the HTTP API packaged in Docker: sign-in, tablespace selection, expenses, income, operations, accounts, reports, OLAP, balances and administration for the root role."
      - "@type": "Question"
        name: "Where is data stored?"
        acceptedAnswer:
          "@type": "Answer"
          text: "In SQL Server Express LocalDB databases: the in-process client stores data in %ProgramData%\\SARAFF\\HB 3.0\\Data\\Users\\<SID>, while the server service uses the (localdb)\\HomeBuhServer instance and the Data\\Service directory. Installation settings live in %ProgramData%\\SARAFF\\HB 3.0\\installation.json. Data is kept on uninstall by default."
      - "@type": "Question"
        name: "Can I migrate data from HomeBuh 2.0?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Yes. The HB.Import ETL utility migrates users, groups, accounts, transactions and deposit profits from MS Access (.mdb) databases to LocalDB. MD5 passwords are not migrated (users must reset their passwords); ACL is not imported."
      - "@type": "Question"
        name: "Can I use it from another computer?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Yes. Install the Server component and select the http transport. The server runs as the HBSvc Windows service under NETWORK SERVICE and exposes an HTTP API with JWT authentication; the installer adds a firewall rule for non-loopback addresses. A multi-user server on SQL Server Express/SQL Server is planned for future stages."
      - "@type": "Question"
        name: "Does it need an internet connection?"
        acceptedAnswer:
          "@type": "Answer"
          text: "No, the application runs locally. Internet access is only needed to fetch exchange rates from the Bank of Russia and National Bank of Belarus providers."
---

[All products](../../) | [Русский](../) | **English**

# HomeBuh HB

[![Download latest release](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest)
[![CI](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/actions/workflows/ci.yml/badge.svg)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/actions/workflows/ci.yml)
[![license: GPLv3](https://img.shields.io/badge/license-GPLv3-blue?style=flat&logo=gnu)](https://www.gnu.org/licenses/gpl-3.0.html)
[![platform: Windows 10/11 x64](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?style=flat)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB#readme)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat&logo=dotnet)](https://dotnet.microsoft.com/)

<p align="center">
  <img src="../content/HomeBuh.png" alt="HomeBuh HB" width="128" height="128">
</p>

**HomeBuh HB** (HomeBuh 3.0) is a free desktop and web personal accounting
system. It tracks accounts and categories, income and expenses, currency
operations, deposits and liabilities, supports multi-currency accounting with
Bank of Russia and National Bank of Belarus rates, builds reports and OLAP
analytics, and supports multi-user work with roles and ACL.

This is a from-scratch 3.0 rewrite (evolution of the legacy "HomeBuh 2.0"
solution): a .NET 10 core, a WinForms tree client, an ASP.NET Core HTTP
server, a thin React web client, and an MSI installer built with WiX Toolset
v6.

<p align="center">
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20x64%20MSI-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Download HomeBuh HB for Windows x64"></a>
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB"><img src="https://img.shields.io/badge/GitHub-Saraff.HB-181717?style=for-the-badge&logo=github&logoColor=white" alt="Saraff.HB on GitHub"></a>
</p>

<p align="center">
  <img src="../content/screen-en.png" alt="HomeBuh HB main window with the navigation tree: tablespaces, expenses, income, currency operations, deposits, liabilities, reports, OLAP, balances and administration" width="982" height="672" loading="eager" fetchpriority="high">
</p>

[Open full-size screenshot](../content/screen-en.png)

| | |
|---|---|
| **Product** | HomeBuh HB (HomeBuh 3.0) |
| **Latest release** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest) |
| **Platform** | Windows 10/11 x64 |
| **Stack** | .NET 10, WinForms, ASP.NET Core, React 19 + TypeScript + Vite + Ant Design, LocalDB, linq2db, WiX Toolset v6 |
| **Repository** | [Saraff.HB](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB) |
| **License** | GNU GPL v3.0 (`GPL-3.0`) |
| **Support** | Community (GitHub Issues) |

## Quick start

1. Download `HomeBuh-<version>-x64.msi` from the [latest release](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest).
2. Make sure **SQL Server Express LocalDB** is installed (required for local
   mode and the server service).
3. Run the installer and choose components (client, server, Web UI), transport
   (`inproc` or `http`), hosts and ports, and the administrator login and
   password for local database initialization.
4. Launch **HomeBuh 3.0** from the Start menu or the desktop and sign in with
   the created account.

Silent installation:

```powershell
msiexec /i HomeBuh-<version>-x64.msi /qn `
  ADDLOCAL=Client,Server,WebUI `
  TRANSPORT=http SERVER_HOST=localhost SERVER_PORT=5000 WEB_PORT=8080 `
  ADMIN_USER=admin ADMIN_PASSWORD=<password>
```

Uninstall via "Settings → Apps → Installed apps → HomeBuh". User data under
`%ProgramData%\SARAFF\HB 3.0` is kept by default; pass `REMOVE_DATA=1` to
remove it.

## Download

[![Latest release HomeBuh HB](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest)

The badge always opens the latest published GitHub Releases entry. Each
release contains:

| Platform | File | Purpose |
|---|---|---|
| Windows x64 | `HomeBuh-<version>-x64.msi` | Per-machine MSI installer: WinForms client, server service, Web UI, setup utility |
| All platforms | `SHA256SUMS.txt` | SHA-256 checksum to verify the download |

Verify the checksum in PowerShell:

```powershell
Get-FileHash .\HomeBuh-<version>-x64.msi -Algorithm SHA256
```

The installer is built with WiX Toolset v6, supports major upgrades
(reinstalling the same version updates the installed product), and preserves
configuration and `Jwt:Key` on upgrade.

## Components and transport

The installer offers three components and two transports:

| Component | What it deploys | Directory / service |
|---|---|---|
| **Client** | `HB.Client.Tree` WinForms client (shortcut "HomeBuh 3.0") | `Program Files\SARAFF\HB 3.0\Client` |
| **Server** | ASP.NET Core HTTP API (`HB.Server`) as the **HBSvc** Windows service ("HB 3.0 Service") under `NETWORK SERVICE` with the `(localdb)\HomeBuhServer` LocalDB instance | `Server`, data in `%ProgramData%\SARAFF\HB 3.0\Data\Service`, logs in `%ProgramData%\SARAFF\HB 3.0\logs` |
| **WebUI** | Docker image `hb-web:3.0` (nginx, port 8080) and launch files `Web\docker-compose.yml`, `start-web.cmd`, `stop-web.cmd` | `Web` |

Client transports:

- **inproc** (default) — the client talks to the local database directly via
  the user's `(localdb)\MSSQLLocalDB` instance; database files live in
  `%ProgramData%\SARAFF\HB 3.0\Data\Users\<SID>`. The installer creates and
  initializes the database for the installing user; another user runs
  `HB.Setup init` for their SID without administrator rights.
- **http** — the client connects to `HB.Server` over HTTP: `SERVER_HOST`,
  `SERVER_PORT` (default `localhost:5000`). For non-loopback addresses the
  server listens on `0.0.0.0`, the installer adds the `HomeBuh Server (HTTP)`
  firewall rule and, for Web UI, the `HB 3.0 Web UI` rule on `WEB_PORT`
  (default 8080). For HTTP on `localhost` the Server component must be
  selected.

Public MSI properties: `TRANSPORT`, `SERVER_HOST`, `SERVER_PORT`, `WEB_PORT`,
`ADMIN_USER`, `ADMIN_PASSWORD`, `ADDLOCAL`, `REMOVE_DATA`. Machine-wide
installation configuration is stored in
`%ProgramData%\SARAFF\HB 3.0\installation.json`; client settings precedence:
command-line options → `installation.json` → defaults.

## Features

### Operations

- account and category hierarchy (groups and articles) with `Group`/`Article`
  kinds and currency/expense/profit/deposit/liability domains;
- income and expenses with date, kind (group), article name, amount and
  currency; add, edit and delete expenses and income; "More" (save and
  continue) mode and cross-group article search;
- currency operations: purchase, sale, conversion and denomination;
- deposits and deposit profits; liabilities (debtors and creditors);
- report period (current month and custom date range);
- branch properties: add groups, articles, deposits, currencies and
  counterparties, rename, move an article between groups, merge articles with
  transaction reassignment, hide and show nodes.

### Currencies and balances

- multi-currency: currency catalog, denominations, currency accounts with a
  currency code, balance conversion;
- Bank of Russia and National Bank of Belarus rate providers with
  per-provider and per-currency enable/disable; rates are shown in the
  currencies tree;
- balances by currency accounts (`Σ credit − Σ debit`), active base currency,
  creating a new base currency (subaccount `1.N`) and denomination.

### Reports and analytics

- report tree and OLAP reports (grouping by years, quarters, months,
  articles; detail level and consolidation);
- seven OLAP reports open in desktop Microsoft Excel; Excel and CSV export is
  supported;
- localized report captions with stable `Path` and OLAP `code`.

### Multi-user and security

- roles and ACL: access control by users, groups and tablespaces (grant-only);
- group membership with cycles forbidden;
- tablespaces as separate LocalDB databases: create and delete (deletes the
  catalog entry, ACL and physical database);
- passwords are stored with PBKDF2; self-service password change ("File →
  Change password…") and administrator password reset.

### Clients and transport

- **WinForms client `HB.Client.Tree`**: three-column navigation tree
  (Name / Value / Note), docking via `Saraff.DockPanelSuite`, light, dark and
  system themes, "View → Language" menu (Russian/English, applied after
  restart), and the "Administration" branch (users, groups, tablespaces, ACL,
  currency providers, base currency);
- **HTTP server `HB.Server`**: ASP.NET Core Minimal API, JWT (15-minute
  access token, 7-day refresh token), mandatory `Jwt:Key` (at least 32
  bytes), revalidation of the user, roles and `stamp` against the database on
  every request, the `hb-web` CORS policy, `Accept-Language` localization;
  the `X-Hb-Tablespace` header selects the tablespace;
- **web client `HB.Web`**: React 19 + TypeScript + Vite + Ant Design, sign-in
  and tablespace selection, expenses, income, currency operations, deposits,
  liabilities, accounts (CRUD, merge and move articles), reports, OLAP,
  balances, administration (`root`: users, groups, tablespaces, ACL),
  password change, RU/EN with instant switching, and light/dark/system theme;
- **two transports over the same service port**: local in-process (LocalDB)
  and remote HTTP (`HB.Infrastructure.Remote` refreshing the access token on
  `401`);
- **ETL `HB.Import`**: migrates data from legacy MS Access (`.mdb`) databases
  to LocalDB — users, groups, memberships, accounts, transactions, deposit
  profits, tablespace registration. MD5 passwords are not migrated (reset is
  required), ACL is not imported.

## Web client in Docker

The web client is built as the `hb-web:3.0` image (rootless nginx, port 8080)
and talks to `HB.Server` over HTTP. The API address is set with an
environment variable:

```powershell
docker build -t hb-web:3.0 src\HB.Web
docker run --rm -p 8080:8080 -e HB_API_BASE_URL=http://localhost:5000 hb-web:3.0
```

If `HB_API_BASE_URL` is empty and `HB_API_UPSTREAM` is set, nginx proxies
`/api/` to the given server, so the web client works from any host without
CORS:

```powershell
docker run --rm -p 8080:8080 -e HB_API_UPSTREAM=http://host.docker.internal:5000 hb-web:3.0
```

For direct cross-origin access the frontend origin must be allowed on the
server (`Cors:AllowedOrigins` or `Cors:AllowAnyOrigin=true`). The UI language
is stored in `localStorage` (`hb.lang`: `system`/`ru`/`en`); numbers and dates
follow the browser's regional settings. The installer generates
`Web\docker-compose.yml` and the `start-web.cmd`/`stop-web.cmd` scripts and
runs `docker load` + `docker compose up -d`; if Docker is unavailable, the
files remain on disk for manual start.

## Local run from source

Build requirements: Windows 10/11 x64, [.NET SDK 10.0](https://dotnet.microsoft.com/download)
(verified with 10.0.400), SQL Server Express LocalDB, [Node.js 24](https://nodejs.org/)
and npm for the web client; Docker for the Web UI image (optional).

```powershell
# 1) Build and unit tests (excluding integration tests that require LocalDB)
dotnet restore Saraff.HB.sln
dotnet build Saraff.HB.sln -c Release --no-restore
dotnet test Saraff.HB.sln -c Release --no-build --filter "FullyQualifiedName!~IntegrationTests"

# 2) Initialize local LocalDB databases and seed data (admin / admin123, tablespace primary)
dotnet run --project src\HB.Client.Tree -- --selftest

# 3) HTTP server (for the web client and transport http)
$env:Jwt__Key = "<secret of at least 32 bytes>"
dotnet run --project src\HB.Server --urls http://localhost:60438

# 4) Web client in dev mode (http://localhost:5173, /api proxied to :60438)
cd src\HB.Web
npm ci
npm run lint; npm run typecheck; npm run test; npm run build
npm run dev
```

Integration tests (`HB.Bootstrap.Tests`, `HB.Infrastructure.Data.Tests`,
`HB.Server.Tests`) rely on LocalDB and local data directories; run them on a
machine prepared for LocalDB.

### WinForms client arguments

```text
HB.Client.Tree.exe --transport http --server http://localhost:60438
HB.Client.Tree.exe --config D:\hb\installation.json --data-dir D:\hb\data
HB.Client.Tree.exe --theme dark --lang en
HB.Client.Tree.exe --master "(localdb)\MSSQLLocalDB" --system-db HB_System --tenant-db HB_primary --tablespace primary
HB.Client.Tree.exe --selftest            # headless core and seed check
HB.Client.Tree.exe --currency            # exchange rate provider check
HB.Client.Tree.exe --demo                # seed demo data before sign-in
```

Supported options: `--transport` (`inproc`/`http`), `--server`, `--config`
(also the `HB_INSTALLATION_CONFIG` environment variable), `--data-dir`,
`--theme` (`system`/`light`/`dark`), `--lang` (`system`/`ru`/`en`), `--master`,
`--system-db`, `--tenant-db`, `--tablespace`. Theme and language settings are
stored in `%APPDATA%\SARAFF\HB 3.0\ui-settings.json`; the client error log is
in `%LOCALAPPDATA%\SARAFF\HB 3.0\logs`.

### `HB.Setup` utility

The utility is shipped with the product, used by the installer, and available
for maintenance: `init`, `verify`, `init-tablespace`, `prepare`, `configure`,
`configure-server`, `configure-web`, `run-service-init`,
`run-service-cleanup`, `web-deploy`, `cleanup-files`, `firewall-add`,
`firewall-remove`, `service-init`, `service-cleanup`. `init` is idempotent
(a repeated run does not recreate existing tables; the administrator password
is only needed on first initialization), and `configure` supports
`--preserve-existing` to keep transport, addresses and database settings on
upgrade. Key options: `--data-dir`, `--transport`, `--server-host`,
`--server-port`, `--web-port`, `--include-server`, `--include-web`,
`--installation-json`, `--server-config`, `--web-dir`, `--user-sid`,
`--preserve-existing`.

## Building the installer

`build\installer.ps1` publishes self-contained `win-x64` components, builds
the Web UI Docker image (`docker save`), generates `Payload.wxs`, and builds
the MSI into `artifacts\`:

```powershell
pwsh build\installer.ps1 -Version 3.0.0
```

Parameters: `-Version` — product version; `-SkipWeb` — skip building the Web
UI Docker image; `-WebImageTar <path>` — use a prebuilt
`homebuh-web-3.0.tar` (used in CI); `-SkipPublish` — skip publishing and
rebuild the MSI from the existing payload. Output:
`artifacts\HomeBuh-<version>-x64.msi`.

CI (`.github/workflows/ci.yml`) builds the solution and runs unit tests on
`windows-latest`, plus web client lint/typecheck/test/build on
`ubuntu-latest`. Release (`.github/workflows/release.yml`) builds the Docker
image and MSI on a `v*` tag or manually, generates `SHA256SUMS.txt`, and
publishes a GitHub Release.

## Version 3.0 vs 2.0

| Capability | HB 2.0 (legacy) | HomeBuh HB 3.0 |
|---|---|---|
| Platform | .NET Framework 2.0, COM+ | .NET 10, in-process + ASP.NET Core HTTP |
| Database | MS Access (`.mdb`), Jet OLEDB | SQL Server Express LocalDB, linq2db |
| Server | COM+ `ServicedComponent`, MMC 3.0 | Windows service `HBSvc`, HTTP API, "Administration" branch |
| Passwords | MD5 | PBKDF2 |
| Clients | WinForms | WinForms tree with docking and dark theme + React web client |
| Currencies | CBR RF/NBRB providers | CBR RF/NBRB providers, denomination, balances by currency accounts |
| Reports | Tree, OLAP | Tree, OLAP, Excel/CSV, web reports |
| Installation | MSI `vdproj` | WiX v6 MSI with component and transport selection |
| Automated tests | Manual harness | xUnit (unit and integration) + Vitest |

## Requirements

- Windows 10/11 x64;
- SQL Server Express LocalDB (for local in-proc mode and the server service);
- Docker for the Web UI component (`hb-web:3.0` container, nginx, port 8080);
- for building from source — .NET SDK 10.0, Node.js 24 and npm; Docker for
  the Web UI image; the installer is built with WiX Toolset v6 via
  `build\installer.ps1`;
- the MSI contains self-contained component builds, so the .NET runtime does
  not need to be installed separately.

## FAQ

**Is HomeBuh HB really free?**
Yes. The project is distributed under GNU GPL v3.0 and allows use for any
purpose, including commercial. Community support is provided via GitHub
Issues without a guaranteed response time.

**Do I need to install .NET separately?**
No. The MSI contains self-contained `win-x64` builds; .NET SDK 10 is only
needed to build from source.

**What is required to run it?**
Windows 10/11 x64 and SQL Server Express LocalDB. The Web UI component
requires Docker; the client can run locally (in-proc) or through the HTTP
server.

**How does the WinForms client differ from the web client?**
`HB.Client.Tree` is the full desktop client: navigation tree, docking, all
operations, branch properties, currency providers, base currency, OLAP in
Excel and themes. `HB.Web` is a thin React client for the HTTP API in Docker:
sign-in, tablespace selection, expenses, income, currency operations,
deposits, liabilities, accounts, reports, OLAP, balances and administration
for the `root` role.

**Where is data stored?**
In LocalDB databases: the in-process client in
`%ProgramData%\SARAFF\HB 3.0\Data\Users\<SID>`, the service in the
`(localdb)\HomeBuhServer` instance and the `Data\Service` directory.
Installation settings are in
`%ProgramData%\SARAFF\HB 3.0\installation.json`. Data is kept on uninstall by
default; `REMOVE_DATA=1` removes the service instance and database files in
`Data\Users`.

**Can I migrate data from HomeBuh 2.0?**
Yes, with the `HB.Import` utility: users, groups, memberships, accounts,
transactions and deposit profits are migrated from MS Access to LocalDB. MD5
passwords are not migrated — users need a password reset; ACL is not
imported.

**Can I use it from another computer?**
Yes: install the Server component and select the `http` transport. The server
runs as a Windows service under `NETWORK SERVICE` and exposes an HTTP API
with JWT; a firewall rule is added for non-loopback addresses. A multi-user
server outside LocalDB is planned to use SQL Server Express/SQL Server in the
future.

**Does it need an internet connection?**
No, the application runs locally. Internet access is only needed to fetch
exchange rates from the Bank of Russia and National Bank of Belarus
providers.

## Documentation

- [README in English](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/README.en.md)
- [README на русском](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/README.md)
- [User guide](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/docs/USER-GUIDE.en.md)
- [Руководство пользователя (русский)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/docs/USER-GUIDE.md)
- [Project overview and migration notes](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/docs/PROJECT-OVERVIEW.md)
- [Architecture decision records (ADR)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/tree/main/docs/adr)
- [Implementation plans](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/tree/main/docs/plans)
- [Web client guide](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/src/HB.Web/README.md)
- [Changelog and releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases)
- [GNU GPL v3.0 license](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/license.txt)
- [Report an issue](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/issues)

## Limitations

- the application supports Windows 10/11 x64 only;
- LocalDB remains a per-user mechanism: the service instance lives in the
  `NETWORK SERVICE` profile, in-proc — in the user profile; a multi-user
  server needs SQL Server Express/SQL Server in the future;
- Docker and LocalDB are not checked before copying files in the wizard:
  missing LocalDB causes an initialization error and install rollback,
  missing Docker leaves a warning and requires running `Web\start-web.cmd`
  manually;
- ACL is grant-only (a permission or its absence, no `deny` or permission
  levels); `SYSACL` import from Access and automatic migration of constraints
  into existing system databases are not performed;
- legacy passwords are not migrated — a reset is required;
- `Jwt:Key` is mandatory to start the server (at least 32 bytes); there is no
  separate refresh token revocation or sign-out — tokens are invalidated by
  password change, user deletion or key rotation;
- the HTTP adapter does not push change notifications — refresh happens on a
  command or by polling;
- in the WinForms client the language change applies after restart, and
  number/date formats follow the OS regional settings; in the web client the
  language switches instantly;
- in the web client the access token is kept in memory and the refresh token
  in `sessionStorage` (a new tab requires signing in again); there is no
  "Remember me" or server-side logout; the expense form only creates a new
  article in the selected group; there is no UI for currency providers or a
  new base currency, Excel export or server paging;
- WinForms OLAP reports open in desktop Microsoft Excel;
- paths containing `#` on Windows require running Vite/Vitest via
  `scripts/run-vite.mjs` (`subst` workaround).
