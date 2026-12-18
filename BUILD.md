# Building the Womier SK87 firmware

Pre-built firmware is on the [Releases](https://github.com/Inevitable-Design/qmk_firmware/releases) page. This guide is for building it yourself.

## 1. Set up QMK

Install the QMK CLI and toolchain with QMK's [setup guide](https://docs.qmk.fm/newbs_getting_started). On Windows, use [QMK MSYS](https://msys.qmk.fm/) and run the commands below in its shell. You don't need upstream's `qmk_firmware` clone; you build from this fork.

## 2. Clone

```sh
git clone --recursive https://github.com/Inevitable-Design/qmk_firmware.git
cd qmk_firmware
```

`--recursive` fetches the submodules, including `modules/signalrgb`. The build fails without them. For the Snake build, add `-b sk87-snake-game` to the clone.

## 3. Compile

```sh
export QMK_HOME="$PWD"
qmk compile -kb womier/sk87 -km default
```

The firmware is written to `.build/womier_sk87_default.hex`.

On QMK MSYS, if you get `Could not determine home directory`, also run `export USERPROFILE="C:/Users/$(whoami)"`.

## 4. Flash

Put the keyboard in its bootloader: unplug it, hold **Esc**, and plug it back in. Then either:

- run `qmk flash -kb womier/sk87 -km default` to build and flash in one step, or
- flash `.build/womier_sk87_default.hex` with [QMK Toolbox](https://qmk.fm/toolbox), or run `wb32-dfu-updater_cli -D .build/womier_sk87_default.hex && wb32-dfu-updater_cli -R`.

The SK87 uses the WB32 DFU bootloader, so `dfu-util` does not work. If `wb32-dfu-updater_cli` is missing on Linux, build it from [WestberryTech/wb32-dfu-updater](https://github.com/WestberryTech/wb32-dfu-updater). To flash without root, install QMK's udev rules:

```sh
sudo cp util/udev/50-qmk.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
```

On Windows, if QMK Toolbox does not see the keyboard, install the WinUSB driver for `WB32 DFU` with [Zadig](https://zadig.akeo.ie/).

After flashing, replug the keyboard if it hasn't restarted, then press **Fn + Esc** once to clear the EEPROM so the new default keymap loads.
