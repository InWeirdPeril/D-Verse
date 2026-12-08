# Project MCDU 360°

**Turn a cockpit control unit into programmable keys for your games.**

Project MCDU 360° is a free Windows app by D-Verse. It turns a cockpit control unit such as the WINCTRL MCDU-32 into a programmable key panel. The keys next to the screen get labels and actions, sorted into pages, and you switch between ready-made profiles, for example one per ship or aircraft. It works with any game that can be controlled by the keyboard, and with games that a plugin supports directly.

![Project MCDU 360° main window with the WINCTRL MCDU-32 and the Demo plugin](docs/preview.png)

## Author's note

> I designed and built Project MCDU 360° myself. I have a formal education in software development and more than ten years of experience writing software, much of it in Delphi. Every design decision and every change to the code goes through me. I chose to get help from AI because it keeps development fast enough for this to stay viable as a side project.

## Download

**[Download the D-Verse Installer](https://github.com/InWeirdPeril/D-Verse/releases/download/installer-v1.0.0/DVerseInstaller.exe)** (recommended)

Start it, tick Project MCDU 360° and choose Next. It downloads the newest version, checks its signature and installs it for your Windows user only, so no administrator rights are needed. After that, the app keeps itself up to date and asks you before it installs anything. Step by step: [Installation](https://git.d-verse.net/D-Verse/D-Verse/wiki/Installation).

Prefer the plain setup? **[Download MCDU360-Setup-0.1.0.exe](https://github.com/InWeirdPeril/D-Verse/releases/download/mcdu360-v0.1.0/MCDU360-Setup-0.1.0.exe)**. Older versions and release notes are on the **[releases page](https://github.com/InWeirdPeril/D-Verse/releases)**. Plugin and device plugin authors find the **Developer Kit** (API documentation, C and Pascal declarations, Layout Designer) there and in the D-Verse Installer.

**System requirements:** Windows 10 (version 1803 or newer) or Windows 11. A supported device, or none at all: *Simulate Device* lets you try everything on screen.

## What it can do

- **Pages of actions:** every page shows labels next to the keys beside the screen. A key can press a key or key combination in your game, switch to another page, or go back.
- **Profiles:** a profile holds all pages of one setup. Plugins bring their own profiles; you can change them or build your own from scratch.
- **Live values:** a plugin can show values from the game on the screen.
- **Several devices at once:** for example a captain and a first officer unit side by side, each with its own profile.
- **Try without hardware:** *Simulate Device* shows the device on screen, so you can click its keys and try a profile.
- **Your own look:** move keys around, change their captions and use a photo of your own device.
- **Safe plugins:** every plugin runs on its own with limited rights. The app asks you before a new plugin is used, and again whenever its file changes.

## Supported devices and plugins

| Name | Kind | What it does |
|---|---|---|
| WINCTRL MCDU-32 | Device | Supported (tested with the captain unit). |
| Use device without plugin | Plugin (built in, the default) | No game plugin needed: keys send keys and key combinations to the game in front, switch pages and set the brightness. Works with any game that can be controlled by the keyboard. |

Plugins for individual games add actions and live values; they go into the plugin folder.

More devices can be added through device plugins. Close the maker's own software for the device while Project MCDU 360° runs: two programs on one device get in each other's way.

## Documentation

Everything else is in the **[wiki](https://git.d-verse.net/D-Verse/D-Verse/wiki)**:

- [Installation](https://git.d-verse.net/D-Verse/D-Verse/wiki/Installation) and [Getting Started](https://git.d-verse.net/D-Verse/D-Verse/wiki/Getting-Started)
- [Profiles](https://git.d-verse.net/D-Verse/D-Verse/wiki/Profiles) and [Troubleshooting](https://git.d-verse.net/D-Verse/D-Verse/wiki/Troubleshooting)
- [For Developers](https://git.d-verse.net/D-Verse/D-Verse/wiki/For-Developers): write your own plugins and device plugins in C, Pascal or any language that builds a Windows DLL, and design device layouts with the Layout Designer.

## Licence

Project MCDU 360° is free to use, also commercially, and may be passed on unchanged, under the Free Commercial Use & Redistribution License (FCURL-1.0). The full text comes with the app (Help > About > License). Plugins, device plugins, profiles and layouts you make yourself are yours. See [Legal](https://git.d-verse.net/D-Verse/D-Verse/wiki/Legal) for a short summary.

## Trademarks

All product names, company names and trademarks mentioned are the property of their respective owners and are used for identification only. D-Verse is not affiliated with them. Project MCDU 360° is an independent project and is not made, endorsed or supported by the makers of the devices it works with.

## Contact

D-Verse · [www.d-verse.net](https://www.d-verse.net) · inweirdperil@gmail.com
