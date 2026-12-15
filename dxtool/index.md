---
layout: default
title: DxTools
---

[Все продукты](../)
# DxTools

[![Скачать последний релиз DxTools](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools?style=for-the-badge&label=Download&color=success)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest)
[![license: GPL-2.0-only](https://img.shields.io/badge/license-GPL--2.0--only-blue?style=flat&logo=gnu)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/LICENSE)
[![platform: Windows 11 22H2+ x64](https://img.shields.io/badge/platform-Windows%2011%2022H2%2B%20x64-0078D4?style=flat)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools#readme)
[![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?style=flat&logo=dotnet)](https://dotnet.microsoft.com/)

<p align="center">
  <img src="./content/DxTools.png" alt="DxTools" width="128" height="128">
</p>

**DxTools** — открытая утилита для Windows 11, которая возвращает
мультимониторные возможности рабочего стола: профили мониторов и окон, панели
задач на дополнительных экранах, управление окнами, обои, горячие клавиши,
триггеры и скрипты. Открытый аналог DisplayFusion с лицензией GNU GPL v2.

![DxTools, главное окно настроек](./content/main-ru-dark.png)

| | |
|---|---|
| **Продукт** | DxTools |
| **Последний релиз** | [GitHub Releases](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest) |
| **Платформа** | Windows 11 22H2+ x64 |
| **Стек** | .NET 10, WPF, C++ (`DxTools.Native.dll`) |
| **Лицензия** | GNU GPL v2 (`GPL-2.0-only`) |
| **Репозиторий** | [DxTools](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools) |
| **Поддержка** | Community (GitHub Issues/Discussions), Pro Support (годовая подписка) |

## Скачать

[![Скачать последний релиз DxTools](https://img.shields.io/github/v/release/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools?style=flat-square&label=latest%20release)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/releases/latest)

Шильдик открывает последнюю опубликованную версию на GitHub Releases.
В релизе опубликованы:

| Платформа | Файл | Назначение |
|---|---|---|
| Windows x64 | `DxTools-<version>-x64.msi` | MSI-установщик для всех пользователей компьютера (per-machine) с диалогом лицензии GPLv2 |
| Windows x64 | `DxTools-<version>-x64.msi.sha256` | Контрольная сумма SHA-256 для проверки загрузки |

Установка:

1. Запустите `DxTools-<version>-x64.msi`.
2. Примите условия GNU GPL v2 в лицензионном диалоге.
3. Подтвердите запрос UAC: установка выполняется в
   `Program Files\DxTools` для всех пользователей компьютера.
4. Дождитесь завершения и нажмите «Готово».

Тихая установка:

```powershell
msiexec /i DxTools-<version>-x64.msi /qn /l*v install.log
```

Удаление: «Параметры → Приложения → Установленные приложения → DxTools».
Пользовательские настройки в `%AppData%\DxTools` при удалении сохраняются.
После установки приложение запускается из меню «Пуск» и работает в системном
трее; двойной щелчок по значку открывает окно настроек.

> **Подпись сборок.** Подпись релизов приостановлена; сборки публикуются без
> подписи. Проверяйте загрузку по файлу `.sha256` из релиза. UIAccess helper
> (`DxTools.Helper.exe`) активируется только при наличии действительной подписи,
> поэтому в неподписанных сборках приложение работает в обычном режиме.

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

## Скриншоты

![DxTools, кнопки в заголовке активного окна](./content/titlebar-overlay-ru.png)

![DxTools, профили мониторов](./content/settings-monitors-ru.png)

![DxTools, профили позиций окон](./content/settings-windows-ru.png)

![DxTools, горячие клавиши с цепочками и привязкой к приложению](./content/settings-hotkeys-ru.png)

![DxTools, обои и видео в заставке](./content/settings-wallpaper-ru.png)

![DxTools, сплиты монитора и отдельные панели задач для ячеек](./content/phase2k-splits.png)

![DxTools, зеркало системного трея на панели задач](./content/phase2j-tray.png)

## Требования

- Windows 11 22H2 или новее, x64;
- права администратора для установки MSI (per-machine, в
  `Program Files\DxTools`);
- .NET 10 runtime отдельно устанавливать не нужно: установщик содержит
  self-contained сборку.

ARM64: в исходном коде есть cross-build, но в текущем публичном релизе
опубликован только x64 MSI; runtime-тест ARM64 отложен.

## Документация

- [README (русский)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/README.md)
- [README (English)](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/README.en.md)
- [Руководство пользователя](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/USER_MANUAL.md)
- [Спецификация и план](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/spec.md)
- [История версий](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/CHANGELOG.md)
- [Издания и Pro Support](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/docs/commercial.md)
- [Порядок получения поддержки](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/SUPPORT.md)
- [Политика безопасности](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/SECURITY.md)
- [Политика подписи кода](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/CODE_SIGNING.md)
- [Сторонние компоненты](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/blob/main/THIRD-PARTY-NOTICES.md)
- [Issue tracker](https://github.com/saraff-9EB1047A4BEB4cef8506B29BA325BD5A/DxTools/issues)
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
- сборки не подписаны, поэтому UIAccess helper не активируется;
- кнопки в заголовке работают со стандартными окнами; для полноэкранных и
  нестандартных окон они скрываются;
- Windows 11 не предоставляет поддерживаемого API для расширения штатного
  меню панели задач, поэтому команды DxTools вызываются через
  `Ctrl+правый клик` или через панели задач DxTools;
- позиции иконок рабочего стола сопоставляются по индексу, и автоматическое
  упорядочивание Windows может изменить результат.
