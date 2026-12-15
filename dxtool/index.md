---
layout: default
title: "DxTools — бесплатная альтернатива DisplayFusion для Windows 11"
lang: ru
description: "DxTools — бесплатная открытая утилита для Windows 11: профили мониторов и окон, панели задач на дополнительных экранах, кнопки в заголовке, горячие клавиши, обои, триггеры и скрипты."
image: /dxtool/content/social-card.jpg
translations:
  - lang: ru
    url: /dxtool/
  - lang: en
    url: /dxtool/en/
  - lang: x-default
    url: /dxtool/
schema:
  - "@context": "https://schema.org"
    "@type": "SoftwareApplication"
    name: "DxTools"
    applicationCategory: "UtilitiesApplication"
    operatingSystem: "Windows 11 22H2+ x64"
    inLanguage: "ru"
    description: "Бесплатная открытая альтернатива DisplayFusion для Windows 11: профили мониторов и позиций окон, панели задач на дополнительных экранах, кнопки в заголовке окон, горячие клавиши, обои, заставка, триггеры и C#-скрипты."
    url: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dxtool/"
    downloadUrl: "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest"
    license: "https://www.gnu.org/licenses/old-licenses/gpl-2.0.html"
    isAccessibleForFree: true
    screenshot: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dxtool/content/settings-monitors-ru.png"
    image: "https://saraff-9eb1047a4beb4cef8506b29ba325bd5a.github.io/dxtool/content/social-card.jpg"
    featureList:
      - "Профили мониторов с подтверждением и автоматическим откатом"
      - "Панели задач на дополнительных мониторах"
      - "Профили позиций окон и перенос окон между мониторами"
      - "Кнопки перемещения на следующий монитор и «поверх всех окон» в заголовке"
      - "Горячие клавиши с цепочками и привязкой к приложению"
      - "Обои на каждый монитор, слайдшоу и заставка DxTools.scr"
      - "Триггеры и C#-скрипты"
      - "Сплиты монитора до 3×3"
    offers:
      "@type": "Offer"
      price: "0"
      priceCurrency: "USD"
    sameAs:
      - "https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools"
  - "@context": "https://schema.org"
    "@type": "FAQPage"
    mainEntity:
      - "@type": "Question"
        name: "DxTools действительно бесплатна?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Да. Community-сборка распространяется под GNU GPL v2 и разрешает использование в любых целях, включая коммерческие. Pro Support — это договор на услуги поддержки, а не платная лицензия."
      - "@type": "Question"
        name: "Чем DxTools отличается от DisplayFusion?"
        acceptedAnswer:
          "@type": "Answer"
          text: "DxTools воспроизводит ключевые мультимониторные возможности DisplayFusion для Windows 11 и распространяется бесплатно с открытым исходным кодом под GPLv2. DisplayFusion — коммерческий продукт с более широкой историей развития."
      - "@type": "Question"
        name: "Почему Windows показывает предупреждение SmartScreen?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Сборки публикуются без подписи кода: подпись релизов приостановлена. Проверяйте целостность загрузки по файлу DxTools-<version>-x64.msi.sha256 из GitHub Releases."
      - "@type": "Question"
        name: "Нужно ли устанавливать .NET отдельно?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Нет. MSI-установщик содержит self-contained сборку приложения, поэтому .NET 10 runtime отдельно устанавливать не нужно."
      - "@type": "Question"
        name: "Есть ли версия для ARM64?"
        acceptedAnswer:
          "@type": "Answer"
          text: "В исходном коде есть ARM64 cross-build, но в текущем публичном релизе опубликован только x64 MSI; runtime-тест ARM64 отложен."
      - "@type": "Question"
        name: "Будут ли кнопки в заголовке работать для окон, запущенных от администратора?"
        acceptedAnswer:
          "@type": "Answer"
          text: "Только при наличии подписанного DxTools.Helper.exe с UIAccess. Подпись сейчас приостановлена, поэтому в публичных сборках приложение работает в обычном режиме без UIAccess."
---

[Все продукты](../) | **Русский** | [English](./en/)

# DxTools

[![Скачать последний релиз DxTools](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest)
[![license: GPL-2.0-only](https://img.shields.io/badge/license-GPL--2.0--only-blue?style=flat&logo=gnu)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/LICENSE)
[![platform: Windows 11 22H2+ x64](https://img.shields.io/badge/platform-Windows%2011%2022H2%2B%20x64-0078D4?style=flat)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools#readme)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat&logo=dotnet)](https://dotnet.microsoft.com/)

<p align="center">
  <img src="./content/DxTools.png" alt="DxTools" width="128" height="128">
</p>

**DxTools** — бесплатная открытая утилита для Windows 11, которая возвращает
мультимониторные возможности рабочего стола: профили мониторов и окон, панели
задач на дополнительных экранах, управление окнами, обои, горячие клавиши,
триггеры и скрипты. Открытый аналог DisplayFusion с лицензией GNU GPL v2.

<p align="center">
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest"><img src="https://img.shields.io/badge/Download-Windows%20x64%20MSI-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Скачать DxTools для Windows x64"></a>
  <a href="https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools"><img src="https://img.shields.io/badge/GitHub-DxTools-181717?style=for-the-badge&logo=github&logoColor=white" alt="DxTools на GitHub"></a>
</p>

<p align="center">
  <img src="./content/settings-monitors-ru.png" alt="DxTools: вкладка «Мониторы» с текущей конфигурацией, сплитами и профилями" width="1226" height="953" loading="eager" fetchpriority="high">
</p>

[Открыть скриншот в полном размере](./content/settings-monitors-ru.png)

| | |
|---|---|
| **Продукт** | DxTools |
| **Последний релиз** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest) |
| **Платформа** | Windows 11 22H2+ x64 |
| **Стек** | .NET 10, WPF, C++ (`DxTools.Native.dll`) |
| **Лицензия** | GNU GPL v2 (`GPL-2.0-only`) |
| **Репозиторий** | [DxTools](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools) |
| **Поддержка** | Community (GitHub Issues/Discussions), Pro Support (годовая подписка) |

## Быстрый старт за минуту

1. Скачайте `DxTools-<version>-x64.msi` из [последнего релиза](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest).
2. Запустите установщик и примите условия GNU GPL v2.
3. Подтвердите запрос UAC: установка выполняется в `Program Files\DxTools`
   для всех пользователей компьютера.
4. Запустите DxTools из меню «Пуск». Приложение работает в системном трее;
   двойной щелчок по значку открывает настройки.

Тихая установка:

```powershell
msiexec /i DxTools-<version>-x64.msi /qn /l*v install.log
```

Удаление: «Параметры → Приложения → Установленные приложения → DxTools».
Пользовательские настройки в `%AppData%\DxTools` при удалении сохраняются.

## Скачать

[![Последний релиз DxTools](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest)

Шильдик всегда открывает последнюю опубликованную версию на GitHub Releases.
В релизе опубликованы:

| Платформа | Файл | Назначение |
|---|---|---|
| Windows x64 | `DxTools-<version>-x64.msi` | MSI-установщик для всех пользователей компьютера (per-machine) с диалогом лицензии GPLv2 |
| Windows x64 | `DxTools-<version>-x64.msi.sha256` | Контрольная сумма SHA-256 для проверки загрузки |

Проверка контрольной суммы в PowerShell:

```powershell
Get-FileHash .\DxTools-<version>-x64.msi -Algorithm SHA256
```

> **Подпись сборок.** Подпись релизов приостановлена; сборки публикуются без
> подписи, поэтому Windows SmartScreen может показать предупреждение о
> неизвестном издателе. Проверяйте загрузку по файлу `.sha256` из релиза.
> UIAccess helper (`DxTools.Helper.exe`) активируется только при наличии
> действительной подписи, поэтому в неподписанных сборках приложение работает
> в обычном режиме.

## Возможности

### Мониторы, окна и рабочие столы

- профили мониторов: сохранение текущей конфигурации, применение с
  подтверждением и автоматическим откатом при отмене или тайм-ауте,
  авто-применение при подключении того же набора мониторов;
- сплиты монитора: сетка до 3×3, прикрепление окон к первым четырём ячейкам
  через `Ctrl+Alt+1..4`, отдельные overlay-панели задач для каждой ячейки;
- профили позиций окон: сохранение, применение и удаление;
- перенос активного окна между мониторами с учётом DPI и режима «поверх всех
  окон»;
- кнопки в заголовке активного окна в стиле системных caption-кнопок:
  перенос на следующий монитор и включение/выключение «поверх всех окон»,
  подсветка включённого состояния и запоминание позиции отдельно для
  обычного, развёрнутого и полноэкранного режимов;
- настраиваемые горячие клавиши через низкоуровневый keyboard hook, включая
  сочетания с `Win`, цепочки до четырёх шагов, привязку к конкретному
  приложению и диалог захвата;
- горячие клавиши навигации и переноса окон между виртуальными рабочими
  столами;
- профили позиций иконок рабочего стола;
- переключение аудиоустройства по умолчанию.

### Панели задач и системный трей

- панель задач на каждом дополнительном мониторе: AppBar, группировка окон
  по приложению, кнопки с иконками, активация и сворачивание, часы,
  закреплённые приложения, автоскрытие и скрытие при полноэкранном
  приложении;
- DWM live-превью окна при наведении на кнопку панели задач;
- замена панели задач Windows на дополнительных мониторах с возвратом
  штатной панели при выходе из DxTools;
- зеркало системного трея в popup на панели задач с live-обновлением и
  контекстными меню иконок по правому клику;
- контекстные меню кнопок панелей задач: перенос окна на любой монитор,
  возврат на текущий монитор, выбор окна в группе;
- команды DxTools по `Ctrl+правый клик` на кнопках основной панели задач
  Windows.

### Обои, заставка и автоматизация

- обои на каждый монитор: композитное полотно, режимы «Заполнить»,
  «Вписать», «Растянуть», «По центру» и «Замостить»;
- слайдшоу обоев из папки с настраиваемым интервалом;
- мультимониторная заставка `DxTools.scr` с изображениями и видео из папки
  слайдшоу, включая предпросмотр в параметрах экрана блокировки;
- триггеры: запуск, смена дисплея, создание окна или процесса → применение
  профиля, обоев, запуск программы или C#-скрипта;
- контекстное меню Explorer: открытие настроек, применение обоев и установка
  выбранного изображения обоями монитора под курсором;
- командная строка: применение профилей дисплеев, окон и обоев, а также
  `--safe-mode`, `--exit`, `--autostart`, `--show`, `--wallpaper`,
  `--monitor` и другие параметры.

### Приложение

- работа в системном трее, окно настроек и единственный экземпляр приложения;
- автозапуск при входе в систему и запуск свёрнутым;
- русский и английский интерфейс, светлая, тёмная и системная темы;
- экспорт и импорт резервной копии настроек и профилей с восстановлением
  исходных файлов при сбое импорта;
- JSON-настройки с атомарной записью и восстановлением после повреждения;
- файловые логи, обработчик падений и безопасный режим (`--safe-mode`);
- нативная библиотека `DxTools.Native.dll` с C ABI v6, DisplayConfig,
  low-level hook и handshake.

## Сценарии использования

- **Второй и третий монитор.** DxTools создаёт панель задач на каждом
  неосновном экране: с закреплёнными приложениями, live-превью окон, часами,
  автоскрытием и зеркалом системного трея.
- **Разные DPI и разрешения.** Профиль мониторов сохраняет текущую раскладку и
  автоматически применяется при подключении того же набора экранов. При
  применении вручную DxTools просит подтвердить изменения и возвращает
  прежнюю конфигурацию при отмене или тайм-ауте.
- **Быстрое управление окнами.** Кнопки в заголовке активного окна, сочетания
  `Ctrl+Alt+стрелки`, сплиты до 3×3 и `Ctrl+Alt+1..4`, а также горячие
  клавиши виртуальных рабочих столов.
- **Свои обои и заставка.** Отдельное изображение для каждого монитора,
  слайдшоу из папки и мультимониторная заставка `DxTools.scr` с изображениями
  и видео.
- **Автоматизация.** Триггеры на запуск DxTools, смену конфигурации дисплеев,
  создание окна или процесса запускают применение профиля, обоев, программы
  или C#-скрипта.

## Сравнение с другими инструментами

| Возможность | DxTools | DisplayFusion | Microsoft PowerToys |
|---|---|---|---|
| Профили конфигурации мониторов | Да, с подтверждением и авто-откатом | Да | Нет |
| Профили позиций окон | Да | Да | Частично (FancyZones) |
| Панели задач на дополнительных мониторах | Да | Да | Нет |
| Кнопки «на следующий монитор» и «поверх всех окон» в заголовке | Да | Да | Нет |
| Сплиты монитора и сетка | Да, до 3×3 | Да | Да (FancyZones) |
| Настраиваемые горячие клавиши | Да, включая цепочки до 4 шагов и привязку к приложению | Да | Частично (готовые сочетания) |
| Обои на каждый монитор и слайдшоу | Да | Да | Нет |
| Триггеры и C#-скрипты | Да | Да | Нет |
| Открытый исходный код | Да (`GPL-2.0-only`) | Нет, проприетарный | Да (MIT) |
| Цена | Бесплатно | Платная Pro-версия | Бесплатно |

Сравнение носит ознакомительный характер и отражает возможности на момент
публикации. DisplayFusion и Microsoft PowerToys — товарные знаки их владельцев.

## Скриншоты

<p align="center">
  <img src="./content/titlebar-overlay-ru.png" alt="DxTools: кнопки переноса на следующий монитор и «поверх всех окон» в заголовке окна" width="546" height="80" loading="lazy">
</p>

![DxTools, профили позиций окон](./content/settings-windows-ru.png)

![DxTools, горячие клавиши с цепочками и привязкой к приложению](./content/settings-hotkeys-ru.png)

![DxTools, обои и видео в заставке](./content/settings-wallpaper-ru.png)

<p align="center">
  <img src="./content/taskbar.png" alt="DxTools: панель задач на дополнительном мониторе с кнопкой Dx, закреплёнными приложениями и часами" width="2112" height="48" loading="lazy">
</p>

## Требования

- Windows 11 22H2 или новее, x64;
- права администратора для установки MSI (per-machine, в
  `Program Files\DxTools`);
- .NET 10 runtime отдельно устанавливать не нужно: установщик содержит
  self-contained сборку;
- для сборки из исходников нужны .NET SDK 10, C++ toolchain, Windows 11 SDK,
  CMake и WiX (подробности в README репозитория).

ARM64: в исходном коде есть cross-build, но в текущем публичном релизе
опубликован только x64 MSI; runtime-тест ARM64 отложен.

## FAQ

**DxTools действительно бесплатна?**
Да. Community-сборка распространяется под GNU GPL v2 и разрешает
использование в любых целях, включая коммерческие. Pro Support — это договор
на услуги поддержки, а не платная лицензия; само ПО остаётся под GPL.

**Чем DxTools отличается от DisplayFusion?**
DxTools воспроизводит ключевые мультимониторные возможности DisplayFusion для
Windows 11 и распространяется бесплатно с открытым исходным кодом под GPLv2.
DisplayFusion — коммерческий продукт с более широкой историей развития.

**Почему Windows показывает предупреждение SmartScreen?**
Сборки публикуются без подписи кода: подпись релизов приостановлена.
Проверяйте целостность загрузки по файлу
`DxTools-<version>-x64.msi.sha256` из GitHub Releases.

**Нужно ли устанавливать .NET отдельно?**
Нет. MSI-установщик содержит self-contained сборку приложения, поэтому .NET 10
runtime отдельно устанавливать не нужно.

**Есть ли версия для ARM64?**
В исходном коде есть ARM64 cross-build, но в текущем публичном релизе
опубликован только x64 MSI; runtime-тест ARM64 отложен.

**Будут ли кнопки в заголовке работать для окон, запущенных от администратора?**
Только при наличии подписанного `DxTools.Helper.exe` с UIAccess. Подпись
сейчас приостановлена, поэтому в публичных сборках приложение работает в
обычном режиме без UIAccess.

## Документация

- [README на русском](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/README.md)
- [README in English](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/README.en.md)
- [Руководство пользователя](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/USER_MANUAL.md)
- [Спецификация и план](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/spec.md)
- [История версий](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/CHANGELOG.md)
- [Издания и Pro Support](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.md)
- [Editions and Pro Support (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.en.md)
- [Порядок получения поддержки](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/SUPPORT.md)
- [Политика безопасности](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/SECURITY.md)
- [Политика подписи кода](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/CODE_SIGNING.md)
- [Сторонние компоненты](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/THIRD-PARTY-NOTICES.md)
- [Сообщить о проблеме](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/issues)
- [Discussions](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/discussions)

## Издания и поддержка

- **Community** — бесплатная полнофункциональная сборка под GNU GPL v2.
  Лицензия разрешает использование в любых целях, включая коммерческие;
  поддержка — через GitHub Issues и Discussions без гарантированного времени
  ответа.
- **Pro Support** — годовая подписка на поддержку для организаций: SLA,
  приоритетные исправления, security-фиксы, артефакты для развёртывания и
  закрывающие документы. Это договор на услуги; само ПО остаётся под GPLv2,
  а исправления попадают в публичные релизы.

Условия, SLA и тарифы: [docs/commercial.md](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.md).
Контакт для Pro Support: [support.dxtools@saraff.ru](mailto:support.dxtools@saraff.ru).
Донаты приветствуются: [paypal.me/paysecam](https://paypal.me/paysecam).

## Ограничения

- в текущем публичном релизе только x64 MSI; ARM64 собирается cross-build и
  не прошёл runtime-тест;
- сборки не подписаны, поэтому UIAccess helper не активируется, а SmartScreen
  может показывать предупреждение;
- кнопки в заголовке работают со стандартными окнами; для полноэкранных и
  нестандартных окон они скрываются;
- Windows 11 не предоставляет поддерживаемого API для расширения штатного
  меню панели задач, поэтому команды DxTools вызываются через
  `Ctrl+правый клик` или через панели задач DxTools;
- позиции иконок рабочего стола сопоставляются по индексу, и автоматическое
  упорядочивание Windows может изменить результат.
