# Womier SK87: implementation notes

How this fork runs the SK87 (WB32FQ95) on current QMK with VIA and SignalRGB. For building and flashing, see [BUILD.md](../../../BUILD.md).

## USB endpoints

The WB32FQ95 has three USB endpoints besides EP0 (`USB_ENDOPOINTS_NUMBER` in ChibiOS-Contrib's WB32 USB driver). RAW HID, used by VIA and SignalRGB, needs one. The SignalRGB module also turns on the console, which needs another. `KEYBOARD_SHARED_EP = yes` in `rules.mk` moves the keyboard report onto the shared endpoint with the NKRO and media reports, so all three fit.

Mouse keys are disabled (`"mousekey": false` in `keyboard.json`).

## VIA and SignalRGB

VIA is enabled with `"via": true` in `keyboard.json`. VIA doesn't know this board, so load Womier's `sk87.json` in VIA's Design tab.

The firmware side of SignalRGB is the [SRGBmods QMK Community Module](https://github.com/SRGBmods/QMK_Community_Module), added as the `modules/signalrgb` submodule and enabled with `"modules": ["signalrgb"]`. It receives color frames over RAW HID and writes them to the RGB matrix. The host side is the [SignalRGB plugin](signalrgb-plugin/README.md).

## QMK API updates

The Womier board files were written for an older QMK. These changes make them build on current QMK (paths under `keyboards/womier/`):

| File | Change |
|------|--------|
| `common/wireless/lpwr_wb32.c` | Old pin macros (`setPinInputHigh` and friends) replaced with `gpio_*` functions. Fallback for `UART_RX_PAL_MODE`, which is no longer defined for WB32. |
| `common/wireless/transport.c` | The removed `keyboard_protocol` global replaced with `usb_device_state_set_protocol(USB_PROTOCOL_REPORT)`. |
| `common/wireless/md_raw.c`, `md_raw.h` | Removed a macro that redirected `raw_hid_send` by matching `__LINE__` in `raw_hid.h` and `via.c`, which broke whenever upstream edited those files. RAW HID now goes through QMK's host driver, which only sends it over USB. |
| `sk87/keymaps/default/keymap.c` | `RGB_*` keycodes renamed to `RM_*`. |

## Fixes in `sk87.c`

- **Dead after PC sleep**: on USB the board could enter deep sleep while the PC was suspended. Its wake path never restarted the USB driver, so it came back with no lights or input until replugged. `lpwr_is_allow_timeout_hook()` now blocks deep sleep on USB, where it saves no battery anyway.
- **Hang on NKRO reports**: `wireless_send_nkro()` busy-waited for the wireless module by calling `wireless_task()` from inside the report path, and hung if the module stopped acknowledging. The wait is removed; `smsg_push` already sends reports in order.

## Battery indicator

Holding `KC_BAT` (Fn + Space) draws the level from `md_getp_bat()` as a 10-segment bar on LEDs 1–10 (F1–F10), rounding up. It is drawn even when a keymap's `rgb_matrix_indicators_advanced_user()` returns false. The level is only polled on wireless, so on USB the bar can be out of date.

## Snake

`KC_SNAKE` (Fn + S) toggles the game. The code is in `sk87.c`.

- **Grid**: 14 × 4 cells from the number row to the shift row. LED order changes direction on each row, so `snake_grid` maps cells to LED indices by hand. `-1` marks a wall cell that pads the shift row.
- **Input**: while playing, `snake_process_record()` swallows every key except modifiers and layer keys, so Fn + S still works.
- **Timing**: the game steps inside the indicator callback every 180 ms, speeding up to 80 ms as the snake grows (40 segments max).
- **Lighting**: on start it saves the RGB matrix mode, HSV, speed and on/off state, then switches to solid black; on exit it restores them. A restart after a game over skips the save, so the saved state isn't overwritten.

## Known issues

- Use USB for VIA and SignalRGB. VIA can't work over 2.4 GHz or Bluetooth: the wireless host driver has no `send_raw_hid`, so its replies are dropped.
- `sk87.json` lists Womier's five custom keycodes in a different order from the firmware and has no `KC_BAT` or `KC_SNAKE`, so VIA shows the wrong names for those keys.
- A running SignalRGB stream can paint over the battery bar and the Snake game.
- QMK warns that `force_nkro` is deprecated in favor of `NKRO_DEFAULT_ON`. The build is unaffected.
