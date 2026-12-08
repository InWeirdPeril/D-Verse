# To do

## Additional hardware

Check whether a device plugin can be created for each of these devices.
They are not available for testing, so each plugin is tested with a simulated
device only.

For each device, find out:

- the USB protocol: HID reports, LEDs and backlight, any displays;
- whether it fits the current Device API;
- what a simulated device needs for testing.

Throttles and collectives mostly work as ordinary game controllers (axes and
buttons). For those, a plugin probably only needs to handle the extras, such
as LEDs, backlight or displays.

### Panels

- [ ] [WINCTRL 32 ECAM](https://winctrl.com/view/goods-details.html?id=1565)
- [ ] [WINCTRL 32 FCU 1.0](https://winctrl.com/view/goods-details.html?id=550)
- [ ] [WINCTRL 32 EFIS L 1.0](https://winctrl.com/view/goods-details.html?id=845)
- [ ] [WINCTRL 32 EFIS R 1.0](https://winctrl.com/view/goods-details.html?id=865)
- [ ] [WINCTRL 32 RMP 1.0](https://winctrl.com/view/goods-details.html?id=2065)
- [ ] [WINCTRL 32 TCAS 1.0](https://winctrl.com/view/goods-details.html?id=1865)
- [ ] [WINCTRL 32 AGP Metal](https://winctrl.com/view/goods-details.html?id=1585)
- [ ] [WINCTRL 32 PAC Metal](https://winctrl.com/view/goods-details.html?id=1405)
- [ ] [WINCTRL 3N PAP T.STD 1.0](https://winctrl.com/view/goods-details.html?id=1065)
- [ ] [WINCTRL CarrierAce PTO 2.0](https://winctrl.com/view/goods-details.html?id=542)
- [ ] [WINCTRL CarrierAce HUD 1.0](https://winctrl.com/view/goods-details.html?id=412)
- [ ] [WINCTRL CarrierAce MFD 1.0](https://winctrl.com/view/goods-details.html?id=402)
- [ ] [WINCTRL ViperAce ICP 1.0](https://winctrl.com/view/goods-details.html?id=544)

### Throttles and collectives

- [ ] [WINCTRL Orion2 CarrierAce Throttle Combo](https://winctrl.com/view/goods-details.html?id=6885)
- [ ] [WINCTRL Orion2 ViperAce EX Throttle Combo](https://winctrl.com/view/goods-details.html?id=342)
- [ ] [WINCTRL URSA MINOR 32 Throttle Metal](https://winctrl.com/view/goods-details.html?id=1385)
- [ ] [URSA MINOR 32 Throttle Metal / 32 PAC Metal](https://winctrl.com/view/goods-details.html?id=1665)
- [ ] [WINCTRL Orion2 Black Shark Collective Combo](https://winctrl.com/view/goods-details.html?id=344)

## Technical and release

- [ ] D-Verse Installer: self-update does not replace the old exe.
- [ ] D-Verse Installer: its own update key and release script (on hold).
- [ ] Code signing certificate and `codesign.json`, to turn on the prepared signing step.
- [ ] Follow up on the Microsoft false positive, then reanalyze on VirusTotal.
- [ ] Developer Kit zip: entries use backslash paths.
- [ ] Release script: check the C headers against the wiki (only the Pascal units are checked today).
- [ ] Helper process is sometimes left running.
- [ ] Microsoft Store (later).
