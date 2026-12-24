---
layout: default
title: "HomeBuh HB — домашняя бухгалтерия для Windows"
lang: ru
description: "HomeBuh HB (Домашняя бухгалтерия HB 3.0) — бесплатная система учёта домашних финансов для Windows: счета и статьи, доходы и расходы, валюты и курсы (ЦБ РФ, НБ РБ), депозиты, обязательства, отчёты и OLAP-аналитика, WinForms-клиент, HTTP-сервер, веб-клиент и MSI-установщик."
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
    alternateName: "Домашняя бухгалтерия HB"
    applicationCategory: "FinanceApplication"
    operatingSystem: "Windows 10/11 x64"
    inLanguage: "ru"
    description: "Бесплатная система ведения домашней бухгалтерии: счета, статьи, доходы и расходы, валюты и курсы ЦБ РФ/НБ РБ, депозиты, обязательства, отчёты и OLAP-аналитика, многопользовательский доступ с ACL, WinForms-клиент, HTTP-сервер и веб-клиент."
    url: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/hb/"
    downloadUrl: "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest"
    license: "https://www.gnu.org/licenses/gpl-3.0.html"
    isAccessibleForFree: true
    screenshot: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/hb/content/screen-ru.png"
    image: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/hb/content/social-card.jpg"
    featureList:
      - "Счета, статьи, группы и операции: доходы, расходы, переводы, валютные операции, депозиты, обязательства"
      - "Мультивалютность: справочник валют, номиналы, курсы ЦБ РФ и НБ РБ, пересчёт остатков"
      - "Отчёты и OLAP-отчёты с экспортом в Excel и CSV"
      - "Многопользовательская работа: роли, ACL, табличные пространства, смена пароля"
      - "Два транспорта: локальный in-process (LocalDB) и удалённый HTTP (JWT + refresh)"
      - "WinForms-клиент с деревом навигации, докингом и тёмной темой"
      - "Тонкий веб-клиент React/TypeScript в Docker"
      - "Локализация интерфейса и сообщений: русский и английский"
      - "MSI-установщик x64 с выбором компонентов и транспорта"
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
        name: "HomeBuh HB действительно бесплатна?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Да. Проект распространяется под лицензией GNU GPL v3.0 и разрешает использование в любых целях, включая коммерческие. Поддержка — через GitHub Issues без гарантированного времени ответа."
      - "@type": "Question"
        name: "Нужно ли устанавливать .NET отдельно?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Нет. MSI-установщик содержит self-contained сборки компонентов win-x64. .NET SDK 10 нужен только для сборки из исходников."
      - "@type": "Question"
        name: "Что нужно для работы HomeBuh HB?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Windows 10/11 x64 и SQL Server Express LocalDB. Для компонента Web UI требуется Docker, для сборки из исходников — .NET SDK 10 и Node.js 24."
      - "@type": "Question"
        name: "Чем WinForms-клиент отличается от веб-клиента?"
        acceptedAnswer:
          "@type": "Answer"
          text: "HB.Client.Tree — полный настольный клиент с деревом навигации, докингом, всеми операциями, провайдерами валют, OLAP в Excel и темами. HB.Web — тонкий React-клиент к HTTP API в Docker: вход, выбор табличного пространства, расходы, доходы, операции, счета, отчёты, OLAP, остатки, администрирование для роли root."
      - "@type": "Question"
        name: "Где хранятся данные?"
        acceptedAnswer:
          "@type": "Answer"
          text: "В базах SQL Server Express LocalDB: in-proc клиент хранит данные в %ProgramData%\\SARAFF\\HB 3.0\\Data\\Users\\<SID>, служба сервера — в экземпляре (localdb)\\HomeBuhServer и каталоге Data\\Service. Конфигурация установки — в %ProgramData%\\SARAFF\\HB 3.0\\installation.json. При удалении данные по умолчанию сохраняются."
      - "@type": "Question"
        name: "Можно ли перенести данные из старой версии 2.0?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Да, для этого есть ETL-утилита HB.Import, которая переносит пользователей, группы, счета, проводки и доходы депозитов из баз MS Access (.mdb) в LocalDB. Пароли MD5 не переносятся — пользователям требуется сбросить пароль; ACL не импортируется."
      - "@type": "Question"
        name: "Можно ли работать с другого компьютера?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Да. Компонент Server работает службой Windows HBSvc от NETWORK SERVICE и публикует HTTP API с JWT-аутентификацией; клиент подключается с транспортом http. Для не-loopback адресов установщик добавляет правило брандмауэра. Многопользовательский сервер на SQL Server Express/SQL Server — предмет дальнейших этапов."
      - "@type": "Question"
        name: "Нужен ли интернет для работы?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Нет, приложение работает локально. Интернет нужен только для загрузки курсов валют от провайдеров ЦБ РФ и НБ РБ."
---

[Все продукты](../) | **Русский** | [English](./en/)

# HomeBuh HB

[![Скачать последний релиз HomeBuh HB](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest)
[![CI](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/actions/workflows/ci.yml/badge.svg)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/actions/workflows/ci.yml)
[![license: GPLv3](https://img.shields.io/badge/license-GPLv3-blue?style=flat&logo=gnu)](https://www.gnu.org/licenses/gpl-3.0.html)
[![platform: Windows 10/11 x64](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4?style=flat)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB#readme)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat&logo=dotnet)](https://dotnet.microsoft.com/)

<p align="center">
  <img src="./content/HomeBuh.png" alt="HomeBuh HB" width="128" height="128">
</p>

**HomeBuh HB** («Домашняя бухгалтерия HB 3.0») — бесплатная настольная и
веб-система для ведения домашней бухгалтерии. Учитывает счета и статьи,
доходы и расходы, валютные операции, депозиты и обязательства, ведёт
мультивалютный учёт с курсами ЦБ РФ и НБ РБ, строит отчёты и OLAP-аналитику
и поддерживает многопользовательскую работу с ролями и ACL.

Это переписанная с нуля версия 3.0 (эволюция legacy-решения «Домашняя
бухгалтерия HB 2.0»): ядро на .NET 10, WinForms-клиент с деревом навигации,
HTTP-сервер (ASP.NET Core), тонкий веб-клиент на React и MSI-установщик
(WiX Toolset v6).

<p align="center">
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20x64%20MSI-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Скачать HomeBuh HB для Windows x64"></a>
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB"><img src="https://img.shields.io/badge/GitHub-Saraff.HB-181717?style=for-the-badge&logo=github&logoColor=white" alt="Saraff.HB на GitHub"></a>
</p>

<p align="center">
  <img src="./content/screen-ru.png" alt="HomeBuh HB: главное окно с деревом навигации — табличные пространства, расходы, доходы, валютные операции, депозиты, обязательства, отчёты, OLAP, остатки и администрирование" width="982" height="672" loading="eager" fetchpriority="high">
</p>

[Открыть скриншот в полном размере](./content/screen-ru.png)

| | |
|---|---|
| **Продукт** | HomeBuh HB (Домашняя бухгалтерия HB 3.0) |
| **Последний релиз** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest) |
| **Платформа** | Windows 10/11 x64 |
| **Стек** | .NET 10, WinForms, ASP.NET Core, React 19 + TypeScript + Vite + Ant Design, LocalDB, linq2db, WiX Toolset v6 |
| **Репозиторий** | [Saraff.HB](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB) |
| **Лицензия** | GNU GPL v3.0 (`GPL-3.0`) |
| **Поддержка** | Community (GitHub Issues) |

## Быстрый старт

1. Скачайте `HomeBuh-<version>-x64.msi` из [последнего релиза](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest).
2. Убедитесь, что установлен **SQL Server Express LocalDB** (для локального
   режима и службы сервера).
3. Запустите установщик, выберите компоненты (клиент, сервер, Web UI),
   транспорт (`inproc` или `http`), адреса и порты, а также логин и пароль
   администратора для инициализации локальной БД.
4. Запустите **«Домашняя бухгалтерия HB 3.0»** из меню «Пуск» или с рабочего
   стола и войдите под созданной учётной записью.

Тихая установка:

```powershell
msiexec /i HomeBuh-<version>-x64.msi /qn `
  ADDLOCAL=Client,Server,WebUI `
  TRANSPORT=http SERVER_HOST=localhost SERVER_PORT=5000 WEB_PORT=8080 `
  ADMIN_USER=admin ADMIN_PASSWORD=<пароль>
```

Удаление: «Параметры → Приложения → Установленные приложения → HomeBuh».
Пользовательские данные в `%ProgramData%\SARAFF\HB 3.0` при удалении
сохраняются; для их удаления задайте `REMOVE_DATA=1`.

## Скачать

[![Последний релиз HomeBuh HB](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases/latest)

Шильдик всегда открывает последнюю опубликованную версию на GitHub Releases.
В релизе опубликованы:

| Платформа | Файл | Назначение |
|---|---|---|
| Windows x64 | `HomeBuh-<version>-x64.msi` | MSI-установщик (per-machine): WinForms-клиент, служба сервера, Web UI, утилита настройки |
| Все платформы | `SHA256SUMS.txt` | Контрольная сумма SHA-256 для проверки загрузки |

Проверка контрольной суммы в PowerShell:

```powershell
Get-FileHash .\HomeBuh-<version>-x64.msi -Algorithm SHA256
```

Установщик собран на WiX Toolset v6, поддерживает major upgrade (пересборка
той же версии обновляет установленный продукт) и сохраняет конфигурацию и
`Jwt:Key` при обновлении.

## Компоненты и транспорт

Установщик предлагает три компонента и два транспорта:

| Компонент | Что разворачивает | Каталог / служба |
|---|---|---|
| **Client** | WinForms-клиент `HB.Client.Tree` (ярлык «Домашняя бухгалтерия HB 3.0») | `Program Files\SARAFF\HB 3.0\Client` |
| **Server** | ASP.NET Core HTTP API (`HB.Server`) как служба Windows **HBSvc** («HB 3.0 Service») от `NETWORK SERVICE` с LocalDB-экземпляром `(localdb)\HomeBuhServer` | `Server`, данные в `%ProgramData%\SARAFF\HB 3.0\Data\Service`, логи в `%ProgramData%\SARAFF\HB 3.0\logs` |
| **WebUI** | Docker-образ `hb-web:3.0` (nginx, порт 8080) и файлы запуска `Web\docker-compose.yml`, `start-web.cmd`, `stop-web.cmd` | `Web` |

Транспорт клиента:

- **inproc** (по умолчанию) — клиент работает с локальной БД напрямую через
  LocalDB-экземпляр пользователя `(localdb)\MSSQLLocalDB`; файлы БД лежат в
  `%ProgramData%\SARAFF\HB 3.0\Data\Users\<SID>`. Установщик создаёт и
  инициализирует БД установившего пользователя; другой пользователь выполняет
  `HB.Setup init` для своего SID без прав администратора.
- **http** — клиент подключается к `HB.Server` по HTTP: `SERVER_HOST`,
  `SERVER_PORT` (по умолчанию `localhost:5000`). При не-loopback адресе сервер
  слушает `0.0.0.0`, установщик добавляет правило брандмауэра `HomeBuh Server
  (HTTP)`, а для Web UI — правило `HB 3.0 Web UI` на `WEB_PORT` (по умолчанию
  8080). Для HTTP на `localhost` требуется выбранный компонент Server.

Публичные свойства MSI: `TRANSPORT`, `SERVER_HOST`, `SERVER_PORT`, `WEB_PORT`,
`ADMIN_USER`, `ADMIN_PASSWORD`, `ADDLOCAL`, `REMOVE_DATA`. Машинная
конфигурация установки хранится в
`%ProgramData%\SARAFF\HB 3.0\installation.json`; приоритет настроек клиента:
аргументы командной строки → `installation.json` → значения по умолчанию.

## Возможности

### Учёт операций

- иерархия счетов и статей (группы и статьи) с типами `Group`/`Article` и
  доменами валют/расходов/доходов/депозитов/обязательств;
- доходы и расходы с датой, видом (группой), названием статьи, суммой и
  валютой; добавление, редактирование и удаление расходов и доходов; режим
  «Ещё» (сохранить и продолжить) и сквозной поиск названия статьи;
- валютные операции: покупка, продажа, конверсия и деноминация;
- депозиты и доходы по депозитам; обязательства (должники и кредиторы);
- период отчётов (текущий месяц и произвольный диапазон дат);
- свойства ветвей дерева: добавление групп, статей, депозитов, валют и
  контрагентов, переименование, перемещение статьи между группами, слияние
  статей с переносом операций, скрытие и показ узлов.

### Валюты и остатки

- мультивалютность: справочник валют, номиналы, валютные счета с кодом
  валюты, пересчёт остатков;
- провайдеры курсов ЦБ РФ и НБ РБ с включением/отключением провайдеров и
  валют; курсы отображаются в дереве валют;
- остатки по валютным счетам (`Σ кредит − Σ дебет`), активная базовая
  валюта, создание новой базовой валюты (субсчёт `1.N`) и деноминация.

### Отчёты и аналитика

- дерево отчётов и OLAP-отчёты (группировки по годам, кварталам, месяцам,
  статьям; детализация и консолидация);
- семь OLAP-отчётов открываются в настольном Microsoft Excel; поддержка
  экспорта в Excel и CSV;
- локализованные подписи отчётов при стабильных `Path` и OLAP `code`.

### Многопользовательская работа и безопасность

- роли и ACL: разграничение доступа по пользователям, группам и табличным
  пространствам (grant-only);
- членство в группах с запретом циклов;
- табличные пространства — отдельные БД на LocalDB: создание и удаление
  (удаляет запись каталога, ACL и физическую БД);
- пароли хранятся в PBKDF2; смена собственного пароля («Файл → Изменить
  пароль…») и сброс пароля администратором.

### Клиенты и транспорт

- **WinForms-клиент `HB.Client.Tree`**: дерево навигации в три колонки
  (Имя / Значение / Примечание), докинг на `Saraff.DockPanelSuite`, светлая,
  тёмная и системная темы, меню «Вид → Язык» (русский/английский, применяется
  после перезапуска), ветка «Администрирование» (пользователи, группы,
  табличные пространства, ACL, провайдеры валют, базовая валюта);
- **HTTP-сервер `HB.Server`**: ASP.NET Core Minimal API, JWT (access 15 минут,
  refresh 7 дней), обязательный `Jwt:Key` (не короче 32 байт), перепроверка
  пользователя, ролей и `stamp` по БД на каждом запросе, CORS-политика
  `hb-web`, локализация по `Accept-Language`; заголовок `X-Hb-Tablespace`
  задаёт табличное пространство;
- **веб-клиент `HB.Web`**: React 19 + TypeScript + Vite + Ant Design, вход и
  выбор табличного пространства, расходы, доходы, валютные операции,
  депозиты, обязательства, счета (CRUD, слияние и перемещение статей),
  отчёты, OLAP, остатки, администрирование (`root`: пользователи, группы,
  табличные пространства, ACL), смена пароля, RU/EN с мгновенным
  переключением и светлая/тёмная/системная тема;
- **два транспорта одного порта сервисов**: локальный in-process (LocalDB) и
  удалённый HTTP (`HB.Infrastructure.Remote` с обновлением access-токена по
  refresh при `401`);
- **ETL `HB.Import`**: перенос данных из legacy-баз MS Access (`.mdb`) в
  LocalDB — пользователи, группы, членство, счета, проводки, доходы
  депозитов, регистрация табличного пространства. Пароли MD5 не переносятся
  (требуется сброс), ACL не импортируется.

## Веб-клиент в Docker

Веб-клиент собирается в образ `hb-web:3.0` (nginx без root, порт 8080) и
работает с `HB.Server` по HTTP. Адрес API задаётся переменной окружения:

```powershell
docker build -t hb-web:3.0 src\HB.Web
docker run --rm -p 8080:8080 -e HB_API_BASE_URL=http://localhost:5000 hb-web:3.0
```

Если `HB_API_BASE_URL` пуст и задан `HB_API_UPSTREAM`, nginx сам проксирует
`/api/` на указанный сервер, и веб-клиент работает с любого хоста без CORS:

```powershell
docker run --rm -p 8080:8080 -e HB_API_UPSTREAM=http://host.docker.internal:5000 hb-web:3.0
```

При прямом cross-origin origin фронтенда должен быть разрешён на сервере
(`Cors:AllowedOrigins` или `Cors:AllowAnyOrigin=true`). Язык интерфейса
хранится в `localStorage` (`hb.lang`: `system`/`ru`/`en`), числа и даты
форматируются по региональным настройкам браузера. Установщик создаёт
`Web\docker-compose.yml` и скрипты `start-web.cmd`/`stop-web.cmd` и запускает
`docker load` + `docker compose up -d`; если Docker недоступен, файлы
остаются на диске для ручного запуска.

## Локальный запуск из исходников

Требования для сборки: Windows 10/11 x64, [.NET SDK 10.0](https://dotnet.microsoft.com/download)
(проверено на 10.0.400), SQL Server Express LocalDB, [Node.js 24](https://nodejs.org/)
и npm для веб-клиента; Docker — для образа Web UI (опционально).

```powershell
# 1) Сборка и модульные тесты (без интеграционных, которым нужен LocalDB)
dotnet restore Saraff.HB.sln
dotnet build Saraff.HB.sln -c Release --no-restore
dotnet test Saraff.HB.sln -c Release --no-build --filter "FullyQualifiedName!~IntegrationTests"

# 2) Инициализация локальных баз LocalDB и сидов (admin / admin123, ТП primary)
dotnet run --project src\HB.Client.Tree -- --selftest

# 3) HTTP-сервер (для веб-клиента и транспорта http)
$env:Jwt__Key = "<секрет не короче 32 байт>"
dotnet run --project src\HB.Server --urls http://localhost:60438

# 4) Веб-клиент в dev-режиме (http://localhost:5173, /api проксируется на :60438)
cd src\HB.Web
npm ci
npm run lint; npm run typecheck; npm run test; npm run build
npm run dev
```

Интеграционные тесты (`HB.Bootstrap.Tests`, `HB.Infrastructure.Data.Tests`,
`HB.Server.Tests`) используют LocalDB и локальные каталоги данных; запускайте
их на машине, подготовленной для LocalDB.

### Аргументы WinForms-клиента

```text
HB.Client.Tree.exe --transport http --server http://localhost:60438
HB.Client.Tree.exe --config D:\hb\installation.json --data-dir D:\hb\data
HB.Client.Tree.exe --theme dark --lang en
HB.Client.Tree.exe --master "(localdb)\MSSQLLocalDB" --system-db HB_System --tenant-db HB_primary --tablespace primary
HB.Client.Tree.exe --selftest            # headless-проверка ядра и сидов
HB.Client.Tree.exe --currency            # проверка провайдеров курсов
HB.Client.Tree.exe --demo                # демо-данные перед входом
```

Поддерживаются `--transport` (`inproc`/`http`), `--server`, `--config`
(также переменная `HB_INSTALLATION_CONFIG`), `--data-dir`, `--theme`
(`system`/`light`/`dark`), `--lang` (`system`/`ru`/`en`), `--master`,
`--system-db`, `--tenant-db`, `--tablespace`. Настройки темы и языка
хранятся в `%APPDATA%\SARAFF\HB 3.0\ui-settings.json`; журнал ошибок
клиента — в `%LOCALAPPDATA%\SARAFF\HB 3.0\logs`.

### Утилита настройки `HB.Setup`

Утилита входит в поставку и используется установщиком, а также доступна для
обслуживания: `init`, `verify`, `init-tablespace`, `prepare`, `configure`,
`configure-server`, `configure-web`, `run-service-init`,
`run-service-cleanup`, `web-deploy`, `cleanup-files`, `firewall-add`,
`firewall-remove`, `service-init`, `service-cleanup`. Команда `init`
идемпотентна (повторный запуск не пересоздаёт существующие таблицы, пароль
администратора нужен только при первой инициализации), `configure`
поддерживает `--preserve-existing` для сохранения транспорта, адресов и БД
при обновлении. Ключевые параметры: `--data-dir`, `--transport`,
`--server-host`, `--server-port`, `--web-port`, `--include-server`,
`--include-web`, `--installation-json`, `--server-config`, `--web-dir`,
`--user-sid`, `--preserve-existing`.

## Сборка инсталлятора

Скрипт `build\installer.ps1` публикует self-contained компоненты `win-x64`,
собирает Docker-образ Web UI (`docker save`), генерирует `Payload.wxs` и
собирает MSI в `artifacts\`:

```powershell
pwsh build\installer.ps1 -Version 3.0.0
```

Параметры: `-Version` — версия продукта; `-SkipWeb` — не собирать
Docker-образ Web UI; `-WebImageTar <path>` — подставить заранее
подготовленный `homebuh-web-3.0.tar` (используется в CI); `-SkipPublish` —
пропустить публикацию и пересобрать MSI из готового payload. Результат:
`artifacts\HomeBuh-<версия>-x64.msi`.

CI (`.github/workflows/ci.yml`) собирает решение и запускает модульные тесты
на `windows-latest`, а также lint/typecheck/test/build веб-клиента на
`ubuntu-latest`. Release (`.github/workflows/release.yml`) по тегу `v*` или
вручную собирает Docker-образ, MSI, `SHA256SUMS.txt` и публикует GitHub
Release.

## Версия 3.0 против 2.0

| Возможность | HB 2.0 (legacy) | HomeBuh HB 3.0 |
|---|---|---|
| Платформа | .NET Framework 2.0, COM+ | .NET 10, in-process + ASP.NET Core HTTP |
| СУБД | MS Access (`.mdb`), Jet OLEDB | SQL Server Express LocalDB, linq2db |
| Сервер | COM+ `ServicedComponent`, MMC 3.0 | Служба Windows `HBSvc`, HTTP API, ветка «Администрирование» |
| Пароли | MD5 | PBKDF2 |
| Клиенты | WinForms | WinForms-дерево с докингом, тёмная тема + веб-клиент React |
| Валюты | Провайдеры ЦБ РФ/НБ РБ | Провайдеры ЦБ РФ/НБ РБ, деноминация, остатки по валютным счетам |
| Отчёты | Дерево, OLAP | Дерево, OLAP, Excel/CSV, веб-отчёты |
| Установка | MSI `vdproj` | MSI WiX v6 с выбором компонентов и транспорта |
| Автотесты | Ручной harness | xUnit (модульные и интеграционные) + Vitest |

## Требования

- Windows 10/11 x64;
- SQL Server Express LocalDB (для локального in-proc режима и службы сервера);
- для Web UI — установленный Docker (контейнер `hb-web:3.0`, nginx, порт 8080);
- для сборки из исходников — .NET SDK 10.0, Node.js 24 и npm; Docker — для
  образа Web UI; установщик собирается WiX Toolset v6 через
  `build\installer.ps1`;
- MSI содержит self-contained сборки компонентов, поэтому .NET runtime
  отдельно устанавливать не нужно.

## FAQ

**HomeBuh HB действительно бесплатна?**
Да. Проект распространяется под GNU GPL v3.0 и разрешает использование в
любых целях, включая коммерческие. Поддержка — через GitHub Issues без
гарантированного времени ответа.

**Нужно ли устанавливать .NET отдельно?**
Нет. MSI содержит self-contained сборки `win-x64`; .NET SDK 10 нужен только
для сборки из исходников.

**Что нужно для работы?**
Windows 10/11 x64 и SQL Server Express LocalDB. Для компонента Web UI нужен
Docker; клиент может работать локально (in-proc) или через HTTP-сервер.

**Чем WinForms-клиент отличается от веб-клиента?**
`HB.Client.Tree` — полный настольный клиент: дерево навигации, докинг,
все операции, свойства ветвей, провайдеры валют, базовая валюта, OLAP в
Excel и темы. `HB.Web` — тонкий React-клиент к HTTP API в Docker: вход,
выбор табличного пространства, расходы, доходы, валютные операции,
депозиты, обязательства, счета, отчёты, OLAP, остатки и администрирование
для роли `root`.

**Где хранятся данные?**
В базах LocalDB: in-proc клиент — в `%ProgramData%\SARAFF\HB 3.0\Data\Users\<SID>`,
служба — в экземпляре `(localdb)\HomeBuhServer` и каталоге `Data\Service`.
Конфигурация установки — `%ProgramData%\SARAFF\HB 3.0\installation.json`.
При удалении данные по умолчанию сохраняются; `REMOVE_DATA=1` удаляет
экземпляр службы и файлы БД в `Data\Users`.

**Можно ли перенести данные из HomeBuh 2.0?**
Да, утилитой `HB.Import`: пользователи, группы, членство, счета, проводки и
доходы депозитов переносятся из MS Access в LocalDB. Пароли MD5 не
переносятся — пользователям нужен сброс пароля; ACL не импортируется.

**Можно ли работать с другого компьютера?**
Да: установите компонент Server и выберите транспорт `http`. Сервер
запускается как служба Windows от `NETWORK SERVICE` и публикует HTTP API с
JWT; для не-loopback адресов добавляется правило брандмауэра. Для
многопользовательского режима вне LocalDB в будущем предполагается SQL
Server Express/SQL Server.

**Нужен ли интернет для работы?**
Нет, приложение работает локально. Интернет нужен только для загрузки курсов
валют от провайдеров ЦБ РФ и НБ РБ.

## Документация

- [Руководство пользователя](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/docs/USER-GUIDE.md)
- [User guide (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/docs/USER-GUIDE.en.md)
- [README на русском](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/README.md)
- [README in English](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/README.en.md)
- [Обзор проекта и миграции](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/docs/PROJECT-OVERVIEW.md)
- [Архитектурные решения (ADR)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/tree/main/docs/adr)
- [Планы реализации](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/tree/main/docs/plans)
- [Руководство по веб-клиенту](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/src/HB.Web/README.md)
- [Список изменений и релизы](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/releases)
- [Лицензия GNU GPL v3.0](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/blob/main/license.txt)
- [Сообщить о проблеме](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/Saraff.HB/issues)

## Ограничения

- приложение поддерживает только Windows 10/11 x64;
- LocalDB остаётся пользовательским механизмом: экземпляр службы живёт в
  профиле `NETWORK SERVICE`, in-proc — в профиле пользователя; для
  многопользовательского сервера в будущем нужен SQL Server Express/SQL
  Server;
- проверки Docker и LocalDB до копирования файлов в мастере не выполняются:
  отсутствие LocalDB приводит к ошибке инициализации и откату установки,
  отсутствие Docker — к предупреждению и необходимости запустить
  `Web\start-web.cmd` вручную;
- ACL — grant-only (разрешение или его отсутствие, без `deny` и уровней прав);
  импорт `SYSACL` из Access и автоматическая миграция ограничений в
  существующие системные БД не выполняются;
- пароли legacy не переносятся — требуется сброс;
- `Jwt:Key` обязателен для запуска сервера (минимум 32 байта); отдельного
  отзыва refresh-токенов или выхода нет — токены инвалидируются сменой
  пароля, удалением пользователя или сменой ключа;
- HTTP-адаптер не присылает push-уведомлений об изменениях — обновление
  выполняется командой или опросом;
- в WinForms-клиенте смена языка применяется после перезапуска, а форматы
  чисел и дат следуют региональным настройкам ОС; в веб-клиенте язык
  переключается мгновенно;
- в веб-клиенте access-токен хранится в памяти, refresh — в `sessionStorage`
  (новая вкладка требует повторного входа), нет «Запомнить меня» и
  серверного logout; в форме расхода создаётся только новая статья в
  выбранной группе; нет UI провайдеров валют и новой базовой валюты,
  Excel-экспорта и серверного пейджинга;
- OLAP-отчёты WinForms-клиента открываются в настольном Microsoft Excel;
- пути с `#` в Windows требуют запуска Vite/Vitest через
  `scripts/run-vite.mjs` (обход через `subst`).
