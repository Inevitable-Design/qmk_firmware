# QMK firmware for the Womier SK87

A fork of [QMK](https://github.com/qmk/qmk_firmware) for the Womier SK87, a wireless tenkeyless keyboard (WB32FQ95 MCU; USB, 2.4 GHz and Bluetooth). It runs the board on current QMK and adds:

- **VIA**: remap keys live at [usevia.app](https://usevia.app), after loading [`sk87.json`](keyboards/womier/sk87/sk87.json) in VIA's Design tab.
- **SignalRGB**: per-key lighting from the SignalRGB app, through a [host plugin](keyboards/womier/sk87/signalrgb-plugin/README.md).
- **Battery indicator**: hold Fn + Space to show the charge on F1–F10.
- **Fixes**: the keyboard no longer goes dead after the PC wakes from sleep, and no longer hangs on wireless NKRO reports.
- **Snake** (`sk87-snake-game` branch only): play Snake on the LEDs with Fn + S.

## Download

| Build | Branch | Firmware |
|-------|--------|----------|
| Normal | `master` | [![Download normal](https://img.shields.io/badge/download-normal-2ea44f?logo=github)](https://github.com/Inevitable-Design/qmk_firmware/releases/tag/latest-master) |
| Snake | `sk87-snake-game` | [![Download snake](https://img.shields.io/badge/download-snake-blue?logo=github)](https://github.com/Inevitable-Design/qmk_firmware/releases/tag/latest-sk87-snake-game) |

Each release has the firmware `.hex`, the SignalRGB plugin and its README, `BUILD.md`, and a `-bundle.zip` of all of them. CI rebuilds a branch's release when its firmware changes. To build it yourself, see [BUILD.md](BUILD.md).

## Flash

1. Unplug the keyboard, hold **Esc**, and plug it back in. It enters the WB32 DFU bootloader and stops typing.
2. Flash the `.hex` (`womier-sk87.hex`, or `womier-sk87-snake-game.hex` for Snake) with [QMK Toolbox](https://qmk.fm/toolbox), or run `wb32-dfu-updater_cli -D <file>.hex && wb32-dfu-updater_cli -R`. On Windows, if Toolbox does not see the keyboard, install the WinUSB driver for `WB32 DFU` with [Zadig](https://zadig.akeo.ie/).
3. Replug the keyboard if it hasn't restarted, then press **Fn + Esc** once. This clears the EEPROM so the new default keymap loads. The keyboard comes back in USB mode.

To go back to stock, repeat these steps with Womier's [stock firmware](https://womierkeyboard.com/pages/softwares). The WB32 DFU bootloader is in ROM, so flashing can't erase it.

## Docs

- [BUILD.md](BUILD.md): building and flashing from source.
- [keyboards/womier/sk87/readme.md](keyboards/womier/sk87/readme.md): the Fn layer.
- [keyboards/womier/sk87/NOTES.md](keyboards/womier/sk87/NOTES.md): how the port works (USB endpoints, QMK API changes, fixes, known issues).
- [SignalRGB plugin](keyboards/womier/sk87/signalrgb-plugin/README.md): install and settings.

## Disclaimer

This is an unofficial fork, not affiliated with Womier. It comes with no warranty, and flashing it may void yours. You flash it at your own risk.

## Credits

- [QMK](https://github.com/qmk/qmk_firmware), which this is built on.
- [SRGBmods QMK Community Module](https://github.com/SRGBmods/QMK_Community_Module), the firmware side of SignalRGB, included as the `modules/signalrgb` submodule.
- The Womier board files by [@yelishang](https://github.com/yelishang) and [@jonylee1986](https://github.com/jonylee1986), and the wireless code by [@isuua](https://github.com/isuua).

## License

GPL-2.0-or-later, like QMK. See [license_GPLv2.md](license_GPLv2.md) and [license_GPLv3.md](license_GPLv3.md).
