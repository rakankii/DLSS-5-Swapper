# DLSS 5 Swapper

**DLSS 5 Swapper** is a Windows utility designed to install, manage, and configure DLSS 5 Neural Rendering for compatible PC games and emulators. It provides a centralized game library, flexible installation options, add-on management, automatic backups, and an in-game overlay for adjusting supported rendering settings.

Whether you're using native DLSS games or compatible non-DLSS titles through DLSS5-Feeder, DLSS 5 Swapper makes managing your DLSS 5 setup easier.

[![Latest Release](https://img.shields.io/github/v/release/rakanki911/DLSS5-Swapper?color=8fd400&label=Latest%20Release)](https://github.com/rakanki911/DLSS5-Swapper/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/rakanki911/DLSS5-Swapper/total?color=8fd400&label=Downloads)](https://github.com/rakanki911/DLSS5-Swapper/releases)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-8fd400)
![Languages](https://img.shields.io/badge/Languages-38-8fd400)

---

## Download

Get the latest version of DLSS 5 Swapper from the official GitHub Releases page.

**Latest Version: 2.2.9**

| Download | Description |
|---|---|
| [Windows Installer](https://github.com/rakanki911/DLSS5-Swapper/releases/download/v2.2.1/DLSS5-Swapper-Setup-2.2.1.exe) | Standard Windows installation |
| [Portable Version](https://github.com/rakanki911/DLSS5-Swapper/releases/download/v2.2.1/DLSS5-Swapper-2.2.1-portable.exe) | Run without installing |
| [SHA256 Checksums](https://github.com/rakanki911/DLSS5-Swapper/releases/download/v2.2.1/SHA256SUMS.txt) | Verify downloaded files |

[**View All Releases →**](https://github.com/rakanki911/DLSS5-Swapper/releases)

## Screenshots

### Home

![DLSS 5 Swapper Home](https://raw.githubusercontent.com/rakanki911/DLSS5-Swapper/main/docs/screenshots/01-home.png)

## Features

DLSS 5 Swapper combines game management, DLSS installation, and rendering configuration in one application.

- **Easy DLSS Installation:** Install DLSS 5 for native DLSS-supported games or compatible non-DLSS games using DLSS5-Feeder.
- **Unified Game Library:** Automatically discover games from Steam, Epic Games, GOG, and modern Xbox Game Pass installations. You can also add games and emulators manually.
- **Advanced Search and Filters:** Find games by title, graphics API, DLSS status, DLSS version, and installed add-ons. Click library counters to filter games instantly.
- **Flexible Library Layout:** Organize games by store or display everything in one list, with game artwork and customizable light and dark themes.
- **Controlled Game Scanning:** Full-drive scanning is disabled by default. Configure scan folders, enable all-drive discovery, or remove unwanted scan locations through Settings.
- **Quick Game Management:** Right-click a game to open or copy its installation folder, rescan files, change artwork, restore original files, or hide the game.
- **Automatic Backups and History:** Keep track of installations, restore original files, and review or export installation records, activity logs, and history.
- **In-Game Overlay:** Press **F8** to open the DLSS 5 Swapper overlay while playing. Adjust supported DLSS Neural Rendering settings using interactive sliders without leaving the game.
- **Per-Game Graphics API Override:** Optionally select DirectX 8, 9, 10, 11, 12, Vulkan, or OpenGL for individual games. Automatic detection remains the default.
- **Custom Add-ons:** Manage additional DLSS-related add-ons through the dedicated Add-ons section alongside the integrated installation options.

## ☕ Support Dlss 5 Swapper

* **Official Website:** [dlss5swapper.org](https://dlss5swapper.org/)
* **Download:** [dlss5swapper.org/download](https://dlss5swapper.org/download)


---


## What's New in Version 2.2.9

Version 2.2.9, released September 29, 2026, fixes four tracker faults: an installer crash before the window opened, restore originals staying unavailable while the backups were still in the game, antivirus flags on dgVoodoo2, and ReShade never starting in a wrapped DirectX 8/9 game.

### Installer Crash on Startup

On some machines `DLSS5-Swapper-Setup.exe` died instantly with **0xc0000005** — no window — while the portable build was fine. The installer framework read past the end of the per-user Programs path. This release is built with the fixed version.

### Restore Originals

An interrupted restore, a moved folder, or a rolled-back install showed "nothing installed" and a greyed-out button even though the backups were still in the game. The app now offers the newest retired record whose files are still in the game, and the offer disappears once they are gone.

### dgVoodoo2 Flagged by Antivirus

DirectX 8/9 used dgVoodoo2 **2.87.4**, a build that antivirus engines flag. The app now downloads **2.87.5**, still pinned by digest.

### ReShade in Wrapped DirectX 8/9

Inside dgVoodoo the title becomes DirectX 11, and some setups load only `d3d11.dll`, never `dxgi.dll`, so ReShade never started. A ReShade file choice is offered for these games now; `dxgi.dll` stays the default.

[**Read the Full 2.2.9 Release Notes →**](https://github.com/rakanki911/DLSS5-Swapper/releases/tag/v2.2.9)

## What's New in Version 2.2.8

Version 2.2.8 adds a ReShade file choice for DirectX 11, a second application theme, current DLSS and add-on builds, and a second OptiScaler option per game.

### ReShade as d3d11.dll

Some DirectX 11 games never load `dxgi.dll`, so ReShade never started. The game page now has a ReShade file choice: pick `d3d11.dll` and press Install. A game that is already installed is switched over for you.

### A Second Theme

**Settings → Theme** holds two designs. Light and dark work inside either theme.

- **Theme 1 · Classic** is unchanged.
- **Theme 2 · Aperture** puts navigation across the top. A command bar searches everything (**Ctrl K**). A game opens as a full page with its own artwork, and motion uses the same spring.

### DLSS 310.9.1

DLSS **310.9.1** includes the second-generation Ray Reconstruction model (Preset F). Safe graphics mode in Settings draws without the graphics card if the window flickers while scrolling.

### Current Add-ons

Every add-on is brought up to date:

- **DLSS5-Feeder 1.17.0** — output stabiliser in the F8 panel, and cleaner DX9 / Vulkan-under-Wine shutdowns
- **RenoDX DLSS 5 6.5.3**
- **DLSS Tool** build of 2026-09-28 for Multipass

### A Second OptiScaler per Game

The pre-SR multipass fork **0.8.92** is on the OptiScaler build list. Nothing changes unless you pick it; the current build stays the default. Switching takes the other forwarder DLL away first so a leftover cannot silently stop the neural pass.

### Driver Warning

The driver warning is gone. **616.64+** faulted with the old v4.7 consumer, not the driver. The 6.x build passes the same self-test on **617.14**. The question is asked only about a build known to fault. Multipass is available for emulators such as PCSX2; Feeder is still the recommended route.

### Bug Fixes and Improvements

- Multipass copies Streamline into games that never shipped it.
- A newer DLSS already in the folder is left alone.
- Overlay copy names the real reason it cannot attach.
- **SWAPPER** on the icon.
- Community is the opt-in — nothing is requested from the server until then.
- OptiScaler download gets ten minutes and three attempts.
- A game card closes from the dimmed area.
- The F8 panel drives both RenoDX builds.
- DX11 and DX12 executables with the same name both appear in the picker.

[**Read the Full 2.2.8 Release Notes →**](https://github.com/rakanki911/DLSS5-Swapper/releases/tag/v2.2.8)

## Overlay Preview

### Overlay Themes

![DLSS 5 Swapper Overlay Themes](https://github.com/rakankii/DLSS-5-Swapper/blob/main/src/07-overlay.png)

### Create Your Own Theme

Choose an accent color and preview the resulting overlay appearance in real time.

![Create Custom Overlay Theme](https://github.com/rakankii/DLSS-5-Swapper/blob/main/src/08-overlay-create-theme.png)

### Interactive Preview

Preview the overlay interface and its controls before installing it.

![DLSS 5 Swapper Overlay Preview](https://github.com/rakankii/DLSS-5-Swapper/blob/main/src/09-overlay-preview.png)

## Compatibility

DLSS 5 Swapper supports different graphics APIs and installation methods depending on the game, GPU, and rendering configuration.

| Category | Compatibility |
|---|---|
| Operating System | Windows 10 / 11 (64-bit) |
| Game Architecture | Compatible 32-bit and 64-bit games |
| ReShade / Feeder GPUs | RTX 20, RTX 30, RTX 40, and RTX 50 series. Older GPU support is reported by the bundled modified runtime author. |
| OptiScaler GPUs | RTX 50 series only |
| OptiScaler Driver | NVIDIA driver 616.56 or newer |
| DirectX 12 | Native DLSS, Feeder, or eligible OptiScaler games |
| DirectX 11 | Feeder for 32-bit and 64-bit games; eligible OptiScaler games |
| DirectX 9 | 32-bit and 64-bit games through Feeder |
| DirectX 8 | 32-bit games through dgVoodoo2 → DX11 → Feeder |
| Vulkan / OpenGL | ReShade / Feeder; eligible Vulkan games can also use OptiScaler |
| DirectX 10 | Not directly supported by Feeder; use DX11 when available |
| In-Game Overlay | 64-bit DirectX 11 / 12 games with ReShade add-on support; DLSS5-Feeder and RenoDX v4.7 only |

**Important Compatibility Notes:**

- OptiScaler requires native DLSS support and 64-bit games.
- OptiScaler's DX11/Vulkan path uses a DX12 bridge with FSR output by default.
- Restore original files before changing Vulkan backend configurations.
- OptiScaler is not intended as a replacement for the Feeder route used with non-DLSS games and emulators.
- Compatibility depends on the individual game, GPU, graphics API, and installed components.

## Emulator Support

DLSS 5 Swapper also supports compatible emulators through the **ReShade / Feeder** installation route.

Select your emulator's installation folder and active graphics renderer before installing the required components.

| Emulators | Emulators | Emulators |
|---|---|---|
| DuckStation | PCSX2 | RPCS3 |
| Dolphin | PPSSPP | Xenia |
| Cemu | Ryujinx | yuzu / suyu / Eden / Citron / Sudachi |
| shadPS4 | Azahar / Citra / Lime3DS | melonDS |
| Flycast | xemu | Vita3K |
| RetroArch | mGBA | Snes9x |
| Play! | | |

**Note:** Emulator compatibility varies depending on the selected renderer and individual game. Xenia HUD correction is still experimental.

## Supported Languages

DLSS 5 Swapper includes support for 38 languages, making the application accessible to users around the world.

| | | | |
|---|---|---|---|
| English | العربية | 简体中文 | 繁體中文 |
| Español | Português | Русский | Deutsch |
| Français | 日本語 | 한국어 | Italiano |
| Türkçe | Polski | Українська | Nederlands |
| Čeština | Magyar | Română | Ελληνικά |
| Svenska | Dansk | Norsk | Suomi |
| ไทย | Tiếng Việt | Bahasa Indonesia | Bahasa Melayu |
| Filipino | हिन्दी | বাংলা | فارسی |
| اردو | Български | Српски | Hrvatski |
| Slovenčina | Català | | |

Arabic, Persian, and Urdu interfaces support right-to-left (RTL) layouts.

## More Screenshots

### Games Library

![DLSS 5 Swapper Games](https://github.com/rakankii/DLSS-5-Swapper/blob/main/src/02-games.png)

### Game Library Management

![DLSS 5 Swapper Library](https://github.com/rakankii/DLSS-5-Swapper/blob/main/src/03-library.png)

### Game Details

![DLSS 5 Swapper Game Details](https://github.com/rakankii/DLSS-5-Swapper/blob/main/src/04-game.png)

## Before Installing

Please review the following information before installing DLSS 5 Swapper.

### Anti-Cheat Compatibility

The application displays a warning when anti-cheat software is detected and provides an optional confirmation before proceeding. It does not bypass or disable anti-cheat systems.

Using injection-based rendering modifications in protected games may cause crashes, compatibility problems, or account bans. Use these modifications at your own risk.

### Required Components

DLSS5-Feeder requires the Microsoft Visual C++ Redistributable runtimes:

- Visual C++ Redistributable (x64)
- Visual C++ Redistributable (x86) for 32-bit games

Some additional components may be downloaded automatically during the first installation.

### Backups and Compatibility

- Always keep backups of your original game files.
- Existing mods and rendering modifications may conflict with DLSS 5 components.
- Compatibility is not guaranteed for every game or configuration.
- Not every game crash is caused by DLSS 5 Swapper or can be fixed by the application.

### Linux and Proton

Linux and Proton support is experimental and community-sourced. This release does not include official Linux binaries.


**DLSS 5 Swapper** — A convenient way to install, manage, and configure DLSS 5 Neural Rendering for compatible games and emulators.
