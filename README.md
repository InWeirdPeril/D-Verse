# Project MCDU 360°

**Turn a cockpit control unit into programmable keys for your games.**

Project MCDU 360° is a free Windows app by D-Verse. It turns a cockpit control unit such as the WINCTRL MCDU-32 into a programmable key panel. The keys next to the screen get labels and actions, sorted into pages, and you switch between ready-made profiles, for example one per ship or aircraft. It works with any game that can be controlled by the keyboard, and with games that a plugin supports directly.

![Project MCDU 360° main window with the WINCTRL MCDU-32 and the Demo plugin](docs/preview.png)
![WINCTRL MCDU-32 and the Demo plugin](docs/preview2.jpg)

## Author's note

> I designed and built Project MCDU 360° myself. I have a formal education in software development and more than ten years of experience writing software, much of it in Delphi. Every design decision and every change to the code goes through me. I chose to get help from AI because it keeps development fast enough for this to stay viable as a side project.

## Download

**[Download the D-Verse Installer](https://github.com/InWeirdPeril/D-Verse/releases/download/installer-v1.3.0/DVerseInstaller.exe)** (recommended)

Start it, tick Project MCDU 360° and, below it, your devices and games, then choose Next. It downloads the newest versions, checks its signature and installs it for your Windows user only, so no administrator rights are needed. After that, the app keeps itself up to date and asks you before it installs anything. Step by step: [Installation](https://github.com/InWeirdPeril/D-Verse/wiki/Installation).

Prefer the plain setup? **[Download MCDU360-Setup-0.4.1.exe](https://github.com/InWeirdPeril/D-Verse/releases/download/mcdu360-v0.4.1/MCDU360-Setup-0.4.1.exe)**. The setup brings the app only: add your devices and games in the app under Tools > Settings, with the Install buttons on the tabs Devices and Plugins. Older versions and release notes are on the **[releases page](https://github.com/InWeirdPeril/D-Verse/releases)**. Plugin and device plugin authors find the **Developer Kit** (API documentation, C and Pascal declarations, Layout Designer) there and in the D-Verse Installer.

**If Windows warns you:** the first time you start a downloaded D-Verse program, Windows may show *Windows protected your PC*. It does that for programs it hasn't seen often yet, and D-Verse programs are not yet signed with a paid code signing certificate. Choose **More info**, then **Run anyway**. To make sure your file is genuine, download it only from the links here and compare its SHA-256 checksum (PowerShell: `Get-FileHash <file>`) with `SHA256SUMS.txt` on the releases page. The D-Verse Installer and the app's updates also check every setup against D-Verse's digital signature before they run it. This is only about that Windows message: if your antivirus program reports something, please write to inweirdperil@gmail.com instead of turning it off.

**System requirements:** Windows 10 (version 1803 or newer) or Windows 11. A supported device, or none at all: *Simulate* lets you try everything on screen.

## What it can do

- **Pages of actions:** every page shows labels next to the keys beside the screen. A key can press a key or key combination in your game, switch to another page, or go back.
- **Profiles:** a profile holds all pages of one setup. Plugins bring their own profiles; you can change them or build your own from scratch.
- **Live values:** a plugin can show values from the game on the screen.
- **Several devices at once:** for example a captain and a first officer unit side by side, or different games on different devices at the same time, each device with its own profile.
- **Cockpits:** keep a complete setup of all your devices and profiles for each game, and load all of it with one double-click.
- **Pictures and gauges:** touch keys, small displays and any part of a Windows monitor can show pictures and gauges that move with values from the game.
- **Try without hardware:** *Simulate* shows the device on screen, so you can click its keys and try a profile.
- **Your own look:** move keys around, change their captions and use a photo of your own device.
- **Safe plugins:** every plugin runs on its own with limited rights. The app asks you before a new plugin is used, and again whenever its file changes.

## Supported devices

| Name | Kind | What it does |
|---|---|---|
| WINCTRL MCDU-32 | Device | Supported (tested with the captain unit). |
| WINCTRL 32 ECAM | Device | Keys, key lights and backlight. Not tested on real hardware yet. |
| WINCTRL CarrierAce PTO 2 | Device | Keys, switches, handles, indicator lights and backlight. Not tested on real hardware yet. |
| WINCTRL ViperAce ICP | Device | Display, keys and thumbwheels. Not tested on real hardware yet; the keys have numbers instead of names until the key layout is known. |
| WINCTRL 32 TCAS | Device | Keys, switch positions, the code display and the ATC FAIL light. Not tested on real hardware yet. |
| Loupedeck Live | Device | Touch keys and touch strips with pictures, gauges and text, knobs, and round buttons with coloured lights. |
| AX206 USB Display | Device | Small USB displays often sold for showing temperatures with AIDA64: pictures, gauges and text. |
| Generic Monitor | Device | Up to eight screens on any Windows monitor, also over a game in windowed or borderless mode: pictures, gauges, text and buttons. Needs no hardware of its own. |

## Supported games (Plugins)

| Name | Kind | What it does |
|---|---|---|
| Use device without plugin | Plugin | No game plugin needed: keys send keys and key combinations to the game in front, switch pages and set the brightness. Works with any game that can be controlled by the keyboard. |
| Elite Dangerous | Plugin | Runs your own key bindings from the game's settings, lights lamps from the ship's state (landing gear, hardpoints, mass lock, heat, low fuel and more) and shows live values such as fuel, the current system and the jumps left on your route. Comes with a ready-made profile. |
| Arma 3 | Plugin | Lights lamps and shows live values from your soldier and vehicle (engine, lights, collision lights, auto hover, speed, altitude, fuel, damage, weapon, fire mode, rounds and more) and runs actions such as lights, engine, gear, flaps, stance and night vision from your device keys. Needs the client-side Arma 3 mod **Project MCDU 360° Link** in the game, which comes with the plugin (nothing on the server). Comes with a ready-made profile. |
| Star Citizen | Plugin | Lights lamps and shows live values from the game's own telemetry (landing gear, power, master mode, quantum drive, shields, warnings, fuel, location and more) and runs game actions from your device keys, one per key press. Needs *Game Telemetry* turned on in the game's options. Comes with a ready-made profile. Unofficial: neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. |

Each device plugin and game plugin is installed and updated on its own (Tools > Settings, or the D-Verse Installer), so you only get the ones you use. Plugins for individual games add actions and live values. What each game needs: [Game Plugins](https://github.com/InWeirdPeril/D-Verse/wiki/Game-Plugins).

More devices can be added through device plugins. Close the maker's own software for the device while Project MCDU 360° runs: two programs on one device get in each other's way.

## Documentation

Everything else is in the **[wiki](https://github.com/InWeirdPeril/D-Verse/wiki)**:

- [Installation](https://github.com/InWeirdPeril/D-Verse/wiki/Installation) and [Getting Started](https://github.com/InWeirdPeril/D-Verse/wiki/Getting-Started)
- [Profiles](https://github.com/InWeirdPeril/D-Verse/wiki/Profiles), [Game Plugins](https://github.com/InWeirdPeril/D-Verse/wiki/Game-Plugins) and [Troubleshooting](https://github.com/InWeirdPeril/D-Verse/wiki/Troubleshooting)
- [For Developers](https://github.com/InWeirdPeril/D-Verse/wiki/For-Developers): write your own plugins and device plugins in C, Pascal or any language that builds a Windows DLL, and design device layouts with the Layout Designer.

## Licence

Project MCDU 360° is free to use, also commercially, and may be passed on unchanged, under the Free Commercial Use & Redistribution License (FCURL-1.0). The full text comes with the app (Help > About > License). Plugins, device plugins, profiles and layouts you make yourself are yours. See [Legal](https://github.com/InWeirdPeril/D-Verse/wiki/Legal) for a short summary.

## Trademarks

All product names, company names and trademarks mentioned are the property of their respective owners and are used for identification only. D-Verse is not affiliated with them. WINCTRL and WinWing are names of their respective owners. Project MCDU 360° is an independent project and is not made, endorsed or supported by them or by the makers of any other device it works with. Elite Dangerous is a trademark of Frontier Developments plc; the Elite Dangerous plugin is not affiliated with or endorsed by Frontier Developments. Arma 3 is a trademark of Bohemia Interactive a.s.; the Arma 3 plugin and the Project MCDU 360° Link mod are not affiliated with or endorsed by Bohemia Interactive. Star Citizen, Roberts Space Industries and Cloud Imperium are trademarks of Cloud Imperium Games; the Star Citizen plugin is unofficial and independent, and neither endorsed nor supported by Roberts Space Industries or Cloud Imperium Games. Loupedeck and Logitech are trademarks of Logitech. AIDA64 is a trademark of FinalWire.

## Contact

D-Verse · [www.d-verse.net](https://www.d-verse.net)
