🌐 [RU](https://github.com/SiaGlobe-dev/.github/blob/main/profile/README.md) · **EN** · [ZH](https://github.com/SiaGlobe-dev/.github/blob/main/profile/README.zh.md)

# SiaGlobe / SiaPLC Ecosystem

Local deterministic tools for industrial automation, visual control panels and system tasks. No cloud, subscriptions or dependency on external services.

🌐 **Project website:** [siaplc.ru](https://siaplc.ru) · 💬 **Community:** [vk.ru/siaplc](https://vk.ru/siaplc) · 📄 **License:** MIT · **Author:** Elena Me

## Core SiaPLC Applications — [SiaSetup-SiaPLC.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-SiaPLC.exe)

| Program | Purpose | Stack |
|---|---|---|
| **[SiaPLC-FBD-Mini](https://github.com/SiaGlobe-dev/SiaPLC-FBD-Mini)** · [releases](https://github.com/SiaGlobe-dev/SiaPLC-FBD-Mini/releases) | Visual FBD diagram editor, bench logic debugging and ESP32-S3 firmware builder | C# / Avalonia / C++ |
| **[SiaPLC-HMI-Mini](https://github.com/SiaGlobe-dev/SiaPLC-HMI-Mini)** · [releases](https://github.com/SiaGlobe-dev/SiaPLC-HMI-Mini/releases) | Visual operator panel editor for PC, tablet and smartphone | C# / Avalonia / Web |
| **[SiaPLC-Flasher](https://github.com/SiaGlobe-dev/SiaPLC-Flasher)** · [releases](https://github.com/SiaGlobe-dev/SiaPLC-Flasher/releases) | ESP32 / ESP32-S3 flashing, Wi-Fi setup through NVS and a Serial monitor | C# / Avalonia |
| **[SiaPLC-Atlas](https://github.com/SiaGlobe-dev/SiaPLC-Atlas)** · [releases](https://github.com/SiaGlobe-dev/SiaPLC-Atlas/releases) | Interactive reference for FBD block passports and HMI widgets | C# / Web |
| **[SiaPLC-AiStudio](https://github.com/SiaGlobe-dev/SiaPLC-AiStudio)** · [releases](https://github.com/SiaGlobe-dev/SiaPLC-AiStudio/releases) | Local assistant for project requirements, hardware and wiring diagrams | C# / Avalonia |

## System Utilities (SiaGlobe) — [SiaSetup-Utils-SiaGlobe.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-Utils-SiaGlobe.exe)

| Program | Purpose | Stack |
|---|---|---|
| **[SiaSetup](https://github.com/SiaGlobe-dev/SiaSetup)** · [releases](https://github.com/SiaGlobe-dev/SiaSetup/releases) | Standalone installer and update manager for SiaGlobe programs (works without .NET) | Rust · Win32 |
| **[SiaAI-Status](https://github.com/SiaGlobe-dev/SiaAI-Status)** · [releases](https://github.com/SiaGlobe-dev/SiaAI-Status/releases) | Status monitor for local agents and system notifications | C# / Avalonia |
| **[SiaBlank](https://github.com/SiaGlobe-dev/SiaBlank)** · [releases](https://github.com/SiaGlobe-dev/SiaBlank/releases) | Reference application shell for SiaGlobe programs (Standards #1 and #2) | C# / Avalonia |

## User Utilities — [SiaSetup-Utils-User.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-Utils-User.exe)

| Program | Purpose | Stack |
|---|---|---|
| **[SiaTaskClock](https://github.com/SiaGlobe-dev/SiaTaskClock)** · [releases](https://github.com/SiaGlobe-dev/SiaTaskClock/releases) | Floating clock and weather panel over the taskbar with an editor and calendar | C# / Avalonia |
| **[SiaTaskRun](https://github.com/SiaGlobe-dev/SiaTaskRun)** · [releases](https://github.com/SiaGlobe-dev/SiaTaskRun/releases) | Local scheduler for tasks, scripts and voice reminders | C# / Avalonia |
| **[SiaEdit](https://github.com/SiaGlobe-dev/SiaEdit)** · [releases](https://github.com/SiaGlobe-dev/SiaEdit/releases) | Lightweight text and code editor for the ecosystem | C# / Avalonia |
| **[SiaMotion](https://github.com/SiaGlobe-dev/SiaMotion)** · [releases](https://github.com/SiaGlobe-dev/SiaMotion/releases) | Records a window client area to animated WebP | C# / Avalonia |

## CORE-SIADESK — [SiaSetup-CORE-SIADESK.exe](https://siaplc.ru/programs/SiaSetup/SiaSetup-CORE-SIADESK.exe)

| Program | Purpose | Stack |
|---|---|---|
| **[SiaDeskClient](https://github.com/SiaGlobe-dev/SiaDeskClient)** · [releases](https://github.com/SiaGlobe-dev/SiaDeskClient/releases) | SiaDesk remote desktop client: address book, screen, input and clipboard | C# / Avalonia |
| **[SiaDeskServer](https://github.com/SiaGlobe-dev/SiaDeskServer)** · [releases](https://github.com/SiaGlobe-dev/SiaDeskServer/releases) | SiaDesk service console: access, screen capture, network, logs and clipboard | C# / Avalonia |
| **[SiaDeskService](https://github.com/SiaGlobe-dev/SiaDeskService)** · [releases](https://github.com/SiaGlobe-dev/SiaDeskService/releases) | Windows service for SiaDesk screen capture and remote input | Rust / Win32 |
| **[SiaDeskAndroid](https://github.com/SiaGlobe-dev/SiaDeskAndroid)** · [releases](https://github.com/SiaGlobe-dev/SiaDeskAndroid/releases) | SiaDesk mobile address book: computers, folders, search and quick connect | Android / APK |

## Smart Home (SiaGlobeHome)

| Program | Purpose | Stack |
|---|---|---|
| **SiaGlobeHome** | Local integration and automation core for the home environment | Rust / Windows |

## Shared Ecosystem Standards

- **4 visual themes:** LUMA-1 (warm light), VECTRA-9 (dark graphite), KIBER-7 (cool light), QUBIT-11 (dark blue).
- **3 interface languages:** Russian (RU), English (EN), 中文 (ZH).
- **Determinism:** open JSON passports and templates — the same input always produces the same result.

## Repository Topics

- [`siaglobe`](https://github.com/orgs/SiaGlobe-dev/repositories?q=topic%3Asiaglobe) — the whole ecosystem.
- [`siaplc-core`](https://github.com/orgs/SiaGlobe-dev/repositories?q=topic%3Asiaplc-core) — core SiaPLC applications.
- [`siaglobe-tools`](https://github.com/orgs/SiaGlobe-dev/repositories?q=topic%3Asiaglobe-tools) — system and desktop utilities.
