# To do

## Additional hardware

Candidates for device plugins. They are not available for testing, so each
plugin is tested with a simulated device only.

### Findings (08.12.2026)

All devices are WINCTRL (formerly WinWing) devices, USB vendor ID 0x4098, like
the MCDU-32. The product pages were read, along with these public sources:

- **MobiFlight Connector** (MIT licence), `src/MobiFlightWwFcu` and
  `src/MobiFlightConnector/Joysticks/winwing`: product IDs, input maps, and the
  LED, backlight and segment-display output code for FCU, EFIS L/R, PAP3, RMP,
  TCAS, AGP, ECAM, PTO 2, the Airbus throttle with PAC, and NWS.
- **DedSharp** (MIT licence), github.com/broosa/DedSharp: the ViperAce ICP/DED
  display.
- **Linux kernel `drivers/hid/hid-winwing.c`** (GPL): the Orion 2 base
  backlight and A-A/A-G lamps. Use it as a reference only; do not copy code
  into an MIT plugin.

**What the Device API 0.01 already covers:** keys, including the positions of
toggle and rotary switches; on/off lamps; backlights; encoders and double
knobs with push; potentiometers (`MCDU_DIAL_POT`); and the GetBlocker check
for SimAppPro.

**What is missing:**

1. ~~Segment displays.~~ **Done** (changes71): Device API 0.02 has segment
   displays, with the display types 1 = character screen and 2 = segment
   display. FCU, EFIS, PAP3, RMP, TCAS, AGP and PAC have fixed number fields
   with dots, signs and labels, not a character grid.
2. Two-colour lamps (ECAM, AGP gear, PAP buttons). Workaround: one lamp per
   colour, as MobiFlight does it.
3. Outputs other than lamps: vibration motors (URSA MINOR), the A/T solenoid
   (PAP3), and the PTO 2 percent lights. Not in the API.
4. The app side. Decided (08.12.2026): when a device has no screen, the screen
   options (the pages) are not available, neither in the Layout Designer nor
   in the app. Still open: how the app and the game plugins use the keys,
   lamps and displays of such a panel.

Axes (throttle levers, PAC levers, gear handles) stay ordinary game-controller
axes. A plugin does not need to take them over.

### Panels

| Device | Verdict | Notes |
|---|---|---|
| [32 ECAM](https://winctrl.com/view/goods-details.html?id=1565) | **Done** (changes67; simulate-only, not tested on hardware) | Keys and lamps only, no display. Protocol in MobiFlight. Easiest start. |
| [32 FCU 1.0](https://winctrl.com/view/goods-details.html?id=550) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | One USB for FCU plus EFIS (product IDs BB10, BC1D, BC1E, BA01). Push/pull knobs map to encoder plus keys. Lamps AP1, AP2, A/THR and others. Protocol in MobiFlight. |
| [32 EFIS L 1.0](https://winctrl.com/view/goods-details.html?id=845) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Not standalone: it connects through the FCU. Baro display, knobs, switches. |
| [32 EFIS R 1.0](https://winctrl.com/view/goods-details.html?id=865) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Same as EFIS L. |
| [32 RMP 1.0](https://winctrl.com/view/goods-details.html?id=2065) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Two 6-digit frequency fields, double knob with push (fits `MCDU_DIAL_DOUBLE`), SEL lamp. Protocol in MobiFlight. Users report some trouble with it. |
| [32 TCAS 1.0](https://winctrl.com/view/goods-details.html?id=1865) | **Done** (changes71; simulate-only, not tested on hardware: keys, code display as segment display, ATC FAIL light, 3 backlights) | 4-digit code display, ATC FAIL lamp, rotary switches as keys. Protocol in MobiFlight. |
| [32 AGP Metal](https://winctrl.com/view/goods-details.html?id=1585) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Clock (CHR, UTC, ET), gear lamps (green and red), auto-brake lamps, rotary pushes as dials. Protocol in MobiFlight. |
| [32 PAC Metal](https://winctrl.com/view/goods-details.html?id=1405) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Cascaded through the throttle's USB. Rudder trim display. Levers stay joystick axes. |
| [3N PAP T.STD 1.0](https://winctrl.com/view/goods-details.html?id=1065) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Many number fields, two-colour buttons, A/T solenoid. Protocol in MobiFlight. |
| [CarrierAce PTO 2.0](https://winctrl.com/view/goods-details.html?id=542) | **Done** (changes67; simulate-only, not tested on hardware) | Switches as keys; master caution, gear, flap and hook lamps; backlight. Protocol in MobiFlight. |
| [CarrierAce HUD 1.0](https://winctrl.com/view/goods-details.html?id=412) | Unclear | Connects only through the UFC (SATA cable, no own USB). No open protocol found for its lamps and backlight. Potentiometers fit `MCDU_DIAL_POT`. |
| [CarrierAce MFD 1.0](https://winctrl.com/view/goods-details.html?id=402) | Partly | Buttons and encoder work as a game controller. No screen. Backlight protocol not public. Some closed tools drive it, so a USB capture would be needed. |
| [ViperAce ICP 1.0](https://winctrl.com/view/goods-details.html?id=544) | **Done** (changes70; simulate-only, not tested on hardware; keys named Button 1..32 until someone with an ICP maps them; backlight protocol unknown) | The DED (200×65 dot matrix) fits the API's character screen: about 5 lines × 24 characters. 23 keys and 4 thumbwheel axes (`MCDU_DIAL_POT`). Protocol in DedSharp (MIT). |

### Throttles and collectives

| Device | Verdict | Notes |
|---|---|---|
| [Orion2 CarrierAce Throttle Combo](https://winctrl.com/view/goods-details.html?id=6885) | Little use | Axes and buttons are a game controller. Only extras: backlight plus A-A/A-G lamps (kernel driver as reference). |
| [Orion2 ViperAce EX Throttle Combo](https://winctrl.com/view/goods-details.html?id=342) | Little use | Same Orion 2 base as above. |
| [URSA MINOR 32 Throttle Metal](https://winctrl.com/view/goods-details.html?id=1385) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | FIRE and FAULT lamps, backlight; vibration is not in the API. Protocol in MobiFlight. |
| [URSA MINOR 32 Throttle Metal / 32 PAC Metal](https://winctrl.com/view/goods-details.html?id=1665) | **Done** (released with 0.5.0; simulate-only, not tested on hardware) | Throttle plus PAC on one USB: lamps and trim display (needs segment displays). |
| [Orion2 Black Shark Collective Combo](https://winctrl.com/view/goods-details.html?id=344) | Little use | Collective grip on the Orion 2 base; only the base backlight and lamps. |

### Suggested order

1. ECAM and PTO 2: these work with the current API.
2. ViperAce ICP: it fits the screen model of the app.
3. Device API 0.02 with segment displays and the TCAS: done (changes71). Next
   on it: FCU with EFIS, RMP, AGP and PAP3.
4. URSA MINOR with PAC.
5. The rest only if there is demand: HUD, MFD and the Orion 2 base.

## Technical and release

- [x] D-Verse Installer: self-update does not replace the old exe. Works: tested 16.12.2026, the update from 1.1.0 to 1.2.0 replaced the exe.
- [x] D-Verse Installer: its own update key and release script (Installer 1.1.0).
- [ ] Code signing certificate and `codesign.json`, to turn on the prepared signing step.
- [x] Follow up on the Microsoft false positive, then reanalyze on VirusTotal. Closed 28.12.2026: no answer from Microsoft, but no reports of problems either.
- [x] Developer Kit zip: entries use backslash paths. Fixed: Release.ps1 builds every zip with "/" (New-Zip).
- [x] Release script: check the C headers against the wiki (only the Pascal units are checked today). Done: Release.ps1 compares the records and functions of both headers with the wiki.
- [x] Helper process is sometimes left running. Fixed in Project MCDU 360 6520bb7 (job object from process creation, --parent, leftover cleanup at start); retested 08.12.2026: 50 hard kills during startup, no helper left.

## After the release: new features

New ideas wait here during the pre-release feature stop (since 23.12.2026).

- [x] vJoy support, optional: our app acts as a game controller. Two new
  actions, "Controller button" and "Controller axis", so that keys, dials and
  touch sliders can drive real buttons and smooth axes (throttle, mining laser
  power, zoom). Greyed out unless the user has installed vJoy; we do not ship
  the driver. Done, released with 0.5.0. Still to try: the real driver,
  anti-cheat of the games, and whether an extra controller mixes up existing
  bindings.
- [x] First real extension for a game plugin: OBS, see below. Done with 0.6.0.
- [x] Extensions for every game plugin (decided 27.12.2026). Done with 0.6.0:
  `Extends = '*'` (plugin
  API 0.05). Such an extension can be ticked for each game plugin and for
  devices without one. Older app versions are not offered the package.
- [x] OBS extension (for every game plugin): scenes, streaming, recording, replay
  buffer, microphone, volume and sources; live values for lamps and text.
  Done with 0.6.0, version 0.1.0. Tested with OBS 30.0.2 on Linux; the
  connection works on Windows, too. Still to try: a real stream, the virtual
  camera. The WebSocket connection (`X9WebSocket` in Common) is
  ready for Voicemod too.
- [x] A profile that does not fit the device must not start by itself. Done with
  0.6.1. Check it before a ship or aircraft starts a profile, warn at program start
  when the saved profile does not fit, and ask which device a profile is for
  when it is saved on a different one.
- [x] DCS World plugin: version 0.1.0, released with 0.6.1. Tested with a stand-in and the control lists of DCS-BIOS 0.11.9.
  Still to try: the real game.
- [x] Microsoft Flight Simulator plugin (2020 and 2024): version 0.1.0,
  released with 0.6.1. Tested with a stand-in only. Still to try:
  the real simulator (is port 500 open by default, does the pipe work for a program with
  low rights), the CDU of the PMDG 737 and 777, the FlyByWire A32NX with
  SimBridge, and a simulator on a second PC.
- [x] X-Plane plugin: version 0.1.0, released with 0.6.1. Tested with a
  stand-in and X-Plane's own list of values and commands. Still to try: the real game (the free
  demo of X-Plane 12 is enough for X-Plane's own aircraft), above all the CDUs of add-on aircraft
  and the keys of the second CDU.
- [ ] Voicemod extension (for every game plugin). Uses the official Control API: voices, voice
  changer, hear myself, mute, bleep, soundboard. First ask Voicemod whether one
  key may ship with the extension and whether the name may be used, and test
  the interface with the current Voicemod version.
- [x] Full-screen content from a plugin (needed for Microsoft Flight Simulator
  and DCS). A game plugin should be able to fill a whole character screen, for
  example with an aircraft's own CDU: colour and text size per character, and
  updates quick enough for typing. Today each part of a page row has one colour
  and one size, and pages with live values redraw about once a second. The
  device API can already do it (`McduScreenCell`); the plugin API cannot. Done,
  released with 0.5.0 (plugin API 0.04, text screens).
- [x] Automatic profile per aircraft (needed for Microsoft Flight Simulator and
  DCS). A game plugin should be able to tell the app which aircraft is loaded,
  so that the matching profile starts by itself. Today the user switches by
  hand. Done, released with 0.5.0; Star Citizen, Elite Dangerous and Arma 3
  report the vehicle.
- [ ] Game plugin for Assetto Corsa (the original, Competizione and EVO; Rally
  if it works the same way). The games share live data in memory, no mod
  needed: speed, revs, gear, fuel, lap times, tyre temperatures; Competizione
  also pit limiter, TC, ABS, flags, lights and wipers. Actions go through the
  game's keyboard shortcuts. Test first: may a plugin with low rights read this
  memory? EVO's data layout still changes with game updates.
- [ ] Game plugin for Farming Simulator 22 and 25. Needs a small mod of our own
  that sends the vehicle data to the plugin over a named pipe, the same setup
  as Arma 3. Actions go through the game's keyboard shortcuts.

## Nice to have (no priority)

- [ ] Photoshop extension (for every game plugin): tools, brush size and
  hardness, layers, undo, the user's own Photoshop actions; live values for
  lamps and text. Needs a small plugin of our own inside Photoshop (UXP), which
  can only call out, so our side needs a WebSocket server (`X9WebSocket` is a
  client only). Name: only "for Adobe Photoshop", no Adobe logos.
- [ ] DaVinci Resolve extension (for every game plugin), for the free and the
  Studio version: read the user's keyboard shortcuts from Resolve, offer its
  commands by name and send the keys. Later, if people ask for it: live values
  (page, timecode, render progress). They need Resolve Studio and a 64-bit
  helper program.
