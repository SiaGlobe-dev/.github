🌐 **RU** · [EN](https://github.com/SiaGlobe-dev/.github/blob/main/profile/README.en.md) · [ZH](https://github.com/SiaGlobe-dev/.github/blob/main/profile/README.zh.md)

# Экосистема SiaGlobe / SiaPLC

Локальные детерминированные инструменты для промышленной автоматизации, визуальных пультов управления и системных задач. Без облаков, подписок и привязки к внешним сервисам.

🌐 **Сайт проекта:** [siaplc.ru](https://siaplc.ru) · 💬 **Сообщество:** [vk.ru/siaplc](https://vk.ru/siaplc) · 📄 **Лицензия:** MIT · **Автор:** Elena Me

## Основные программы (SiaPLC) — [SiaSetup-SiaPLC.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-SiaPLC.exe)

| Программа | Назначение | Стек |
|---|---|---|
| **[SiaPLC-FBD-Mini](https://github.com/SiaGlobe-dev/SiaPLC-FBD-Mini)** · [релизы](https://github.com/SiaGlobe-dev/SiaPLC-FBD-Mini/releases) | Визуальный редактор схем FBD, отладка логики на стенде и прошивка ESP32-S3 | C# / Avalonia / C++ |
| **[SiaPLC-HMI-Mini](https://github.com/SiaGlobe-dev/SiaPLC-HMI-Mini)** · [релизы](https://github.com/SiaGlobe-dev/SiaPLC-HMI-Mini/releases) | Визуальный редактор панелей оператора с адаптацией под ПК, планшет и смартфон | C# / Avalonia / Web |
| **[SiaPLC-Flasher](https://github.com/SiaGlobe-dev/SiaPLC-Flasher)** · [релизы](https://github.com/SiaGlobe-dev/SiaPLC-Flasher/releases) | Прошивка плат ESP32 / ESP32-S3, настройка Wi-Fi через NVS и Serial-монитор | C# / Avalonia |
| **[SiaPLC-Atlas](https://github.com/SiaGlobe-dev/SiaPLC-Atlas)** · [релизы](https://github.com/SiaGlobe-dev/SiaPLC-Atlas/releases) | Интерактивный справочник по паспортам блоков FBD и виджетам HMI | C# / Web |
| **[SiaPLC-AiStudio](https://github.com/SiaGlobe-dev/SiaPLC-AiStudio)** · [релизы](https://github.com/SiaGlobe-dev/SiaPLC-AiStudio/releases) | Локальный помощник подготовки требований, оборудования и схемы проекта | C# / Avalonia |

## Системные утилиты (SiaGlobe) — [SiaSetup-Utils-SiaGlobe.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-Utils-SiaGlobe.exe)

| Программа | Назначение | Стек |
|---|---|---|
| **[SiaSetup](https://github.com/SiaGlobe-dev/SiaSetup)** · [релизы](https://github.com/SiaGlobe-dev/SiaSetup/releases) | Автономный установщик и менеджер обновлений программ SiaGlobe (работает без .NET) | Rust · Win32 |
| **[SiaAI-Status](https://github.com/SiaGlobe-dev/SiaAI-Status)** · [релизы](https://github.com/SiaGlobe-dev/SiaAI-Status/releases) | Монитор статуса локальных агентов и системных уведомлений | C# / Avalonia |
| **[SiaBlank](https://github.com/SiaGlobe-dev/SiaBlank)** · [релизы](https://github.com/SiaGlobe-dev/SiaBlank/releases) | Эталонная оболочка программ SiaGlobe (Стандарты №1 и №2) | C# / Avalonia |

## Пользовательские утилиты — [SiaSetup-Utils-User.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-Utils-User.exe)

| Программа | Назначение | Стек |
|---|---|---|
| **[SiaTaskClock](https://github.com/SiaGlobe-dev/SiaTaskClock)** · [релизы](https://github.com/SiaGlobe-dev/SiaTaskClock/releases) | Плавающая панель часов и погоды поверх панели задач с редактором и календарём | C# / Avalonia |
| **[SiaTaskRun](https://github.com/SiaGlobe-dev/SiaTaskRun)** · [релизы](https://github.com/SiaGlobe-dev/SiaTaskRun/releases) | Локальный планировщик задач, скриптов и голосовых напоминаний | C# / Avalonia |
| **[SiaEdit](https://github.com/SiaGlobe-dev/SiaEdit)** · [релизы](https://github.com/SiaGlobe-dev/SiaEdit/releases) | Лёгкий текстовый и кодовый редактор экосистемы | C# / Avalonia |
| **[SiaMotion](https://github.com/SiaGlobe-dev/SiaMotion)** · [релизы](https://github.com/SiaGlobe-dev/SiaMotion/releases) | Запись клиентской области окна в анимированный WebP | C# / Avalonia |

## CORE-SIADESK — [SiaSetup-CORE-SIADESK.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-CORE-SIADESK.exe)

| Программа | Назначение | Стек |
|---|---|---|
| **[SiaDeskClient](https://github.com/SiaGlobe-dev/SiaDeskClient)** · [релизы](https://github.com/SiaGlobe-dev/SiaDeskClient/releases) | Клиент удалённого рабочего стола SiaDesk: адресная книга, экран, ввод и буфер обмена | C# / Avalonia |
| **[SiaDeskServer](https://github.com/SiaGlobe-dev/SiaDeskServer)** · [релизы](https://github.com/SiaGlobe-dev/SiaDeskServer/releases) | Пульт службы SiaDesk: доступ, захват экрана, сеть, журналы и буфер обмена | C# / Avalonia |
| **[SiaDeskService](https://github.com/SiaGlobe-dev/SiaDeskService)** · [релизы](https://github.com/SiaGlobe-dev/SiaDeskService/releases) | Служба Windows для захвата экрана и удалённого ввода SiaDesk | Rust / Win32 |
| **[SiaDeskAndroid](https://github.com/SiaGlobe-dev/SiaDeskAndroid)** · [релизы](https://github.com/SiaGlobe-dev/SiaDeskAndroid/releases) | Мобильная адресная книга SiaDesk: компьютеры, папки, поиск и быстрый вход | Android / APK |

## Умный дом (SiaGlobeHome)

| Программа | Назначение | Стек |
|---|---|---|
| **SiaGlobeHome** | Локальное ядро интеграции и автоматизации домашнего контура | Rust / Windows |

## Общие стандарты экосистемы

- **4 темы оформления:** LUMA-1 (светлая тёплая), VECTRA-9 (тёмная графитовая), KIBER-7 (светлая холодная), QUBIT-11 (тёмная синяя).
- **3 языка интерфейса:** Русский (RU), English (EN), 中文 (ZH).
- **Детерминизм:** открытые JSON-паспорта и шаблоны — один и тот же вход всегда даёт идентичный результат.

## Категории репозиториев

- [`siaglobe`](https://github.com/orgs/SiaGlobe-dev/repositories?q=topic%3Asiaglobe) — вся экосистема.
- [`siaplc-core`](https://github.com/orgs/SiaGlobe-dev/repositories?q=topic%3Asiaplc-core) — основные программы SiaPLC.
- [`siaglobe-tools`](https://github.com/orgs/SiaGlobe-dev/repositories?q=topic%3Asiaglobe-tools) — системные и рабочие утилиты SiaGlobe.
