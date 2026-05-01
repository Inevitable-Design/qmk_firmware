# SignalRGB plugin for the Womier SK87

Lets [SignalRGB](https://signalrgb.com/) control all 105 LEDs (92 key LEDs and 13 underglow) individually. It needs firmware from this fork; the stock firmware doesn't implement SignalRGB's protocol.

## Install

1. Copy `WomierSK87.js` to `%USERPROFILE%\Documents\WhirlwindFX\Plugins\`. Create the folder if it doesn't exist.
2. Quit SignalRGB from its tray icon (**Exit**, not just close) and start it again.
3. Connect the keyboard over USB (Fn + T). It appears under **Devices** as **Womier SK87 QMK**.

If it doesn't appear, replug the keyboard and search SignalRGB's logs for VID `342D`, PID `E401`.

## Settings

| Setting | Effect |
|---------|--------|
| Lighting Mode | `SignalRGB` shows the active effect. `Hardware` shows the Forced Color. |
| Forced Color | The single color used in `Hardware` mode. |
| Shutdown Color | Shown when SignalRGB exits in `SignalRGB` mode. In `Hardware` mode the keyboard goes back to its own effect. When the PC sleeps, the LEDs turn off. |

## Notes

- Use USB. RAW HID over 2.4 GHz and Bluetooth isn't supported.
- The plugin uses USB interface 1 (RAW HID) and sends each frame in packets of 9 LEDs.
- LED order follows `rgb_matrix.layout` in `keyboards/womier/sk87/keyboard.json`, which changes direction on each row.
