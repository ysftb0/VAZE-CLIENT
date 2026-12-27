<div align="center">

<img src=".github/assets/banner.png" alt="Vaze Client" width="100%">

### Touch-first Minecraft Fabric client for Amethyst and PojavLauncher on iOS

![Minecraft](https://img.shields.io/badge/Minecraft-26.2-2f2f2f?style=for-the-badge)
![Fabric](https://img.shields.io/badge/Loader-Fabric_0.18.4%2B-2f2f2f?style=for-the-badge)
![iOS](https://img.shields.io/badge/iOS-Amethyst_%7C_Pojav-2f2f2f?style=for-the-badge&logo=apple&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-8a8a8a?style=for-the-badge&logo=gnu&logoColor=white)

[Features](#features) · [Gallery](#gallery) · [Compatibility](#compatibility) · [Install](#install) · [Credits](#license-and-credits)

</div>

## Features

| ⚔️ Combat | 🏃 Movement | 👁️ Visuals |
|:-:|:-:|:-:|
| KillAura, TriggerBot,<br>WTap, AutoSTap | InvMove, Fly,<br>Speed, NoSlow | ESP, Nametags,<br>Hats, Wings |

| 📱 Touch menu | 🧩 HUD editor | 💾 Config sharing |
|:-:|:-:|:-:|
| Tap, scroll, search,<br>module descriptions | Move every<br>HUD element | Clipboard<br>or file |

## Gallery

<img src=".github/assets/preview-menu.png" alt="Vaze menu preview" width="100%">
<img src=".github/assets/preview-nametag.png" alt="Vaze name tag preview" width="100%">
<img src=".github/assets/preview-cape.png" alt="Vaze cape" width="100%">

<sub>Previews drawn from the client's own assets, not in-game screenshots.</sub>

## Compatibility

| Component | Version | Required |
|---|---|:-:|
| Minecraft | newer than 26.1.2, older than 26.3 | ✅ |
| Fabric Loader | 0.18.4+ | ✅ |
| Fabric Language Kotlin | 1.13.12+kotlin.2.4.0+ | ✅ |
| Fabric API | 0.153.0+26.2+ | ➖ suggested |
| ViaFabricPlus | 4.6.1+ | ➖ optional |

## Install

```mermaid
flowchart LR
    A[Install Fabric Loader] --> B[Download the jar from Releases]
    B --> C[Copy it to the mods folder]
    C --> D[Add Fabric Language Kotlin]
    D --> E[Launch and play]
```

> [!TIP]
> Updating from an older build? **Settings → Restore default settings** applies the gray colors. It resets all settings, so export your config first.

> [!WARNING]
> Most servers ban combat and movement cheats. Use them only in single player or on servers that allow them.

## License and credits

Released under **GPL-3.0**. Vaze Client is a modified, unofficial build based on [LiquidBounce](https://github.com/CCBlueX/LiquidBounce) by CCBlueX, and is not affiliated with or endorsed by CCBlueX. Icons in the client: Lucide (see `LICENSE_lucide_icons`).
