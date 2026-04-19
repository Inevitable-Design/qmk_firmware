# SK87
[![SK87](https://s21.ax1x.com/2025/01/20/pEkH8wd.png)](https://imgse.com/i/pEkH8wd)
A customizable 80% multimodal keyboard.

* Keyboard Maintainer: [jonylee@hfd](https://github.com/jonylee1986)
* Hardware Supported: [SK87](https://womierkeyboard.com/products/womier-sk87)
* Hardware Availability: [womier](http://www.womierkeyboard.com)

Make example for this keyboard (after setting up your build environment):

    make womier/sk87:default

Flashing example for this keyboard:

    make womier/sk87:default:flash

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in 2 ways:

* **Bootmagic reset**: Hold down the top left key (commonly programmed as *Esc*) and plug in the keyboard
* **Keycode in layout**: Press the key mapped to `QK_BOOT` if it is available

## Fn layer

| Keys | Action |
|------|--------|
| Fn + Q / W / E | Bluetooth device 1 / 2 / 3 (hold 3 s to pair) |
| Fn + R | 2.4 GHz dongle (hold 3 s to pair) |
| Fn + T | USB |
| Fn + Space | Hold to show the battery level on F1–F10 |
| Fn + Tab | Switch between the Windows and Mac layouts |
| Fn + Esc | Clear the EEPROM |
| Fn + Win | Lock the Windows key (Windows layout) |
| Fn + F1–F12 | Media and app keys on Windows, plain F1–F12 on Mac |
| Fn + Backspace / Insert | Lighting on or off / next effect |
| Fn + Up / Down | Brightness up / down |
| Fn + Left / Right | Effect speed down / up |
| Fn + U / I | Saturation down / up |
| Fn + Delete | Hue up |
| Fn + S | Start or stop Snake |

The battery bar is green above 60%, yellow above 20% and red below that. It is only accurate on wireless.

Mouse keys are disabled. For how the port works, see [NOTES.md](NOTES.md).

## Snake

Fn + S starts Snake on a 14 × 4 grid that runs from the number row to the shift row. Arrow keys steer and Esc quits; after a game over, any other key restarts. Apart from modifiers, keys don't reach the PC while you play. Your lighting effect comes back when you quit.

Pause SignalRGB before playing; its stream paints over the game.
