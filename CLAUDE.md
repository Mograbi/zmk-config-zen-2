# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A ZMK firmware user-config repo for a Corne-ish Zen v2 split keyboard (3x6 Corne matrix, nRF52840, e-paper display, RGB underglow). There is no application code to run or test locally; the "build" is ZMK firmware compiled in CI.

## Building

- Every push/PR runs `.github/workflows/build.yml`, which calls ZMK's reusable `build-user-config.yml@v0.3.0`. The artifact contains `.uf2` files for each target in `build.yaml`: `corneish_zen_v2_left`, `corneish_zen_v2_right`, and a `nice_nano_v2` + `settings_reset` image (flash it to clear stored BLE pairings/settings).
- `config/west.yml` and the workflow are pinned to ZMK `v0.3.0` (Zephyr 3.5). Do not move them to `main`: ZMK main is on Zephyr 4.1, where these boards were renamed (`corneish_zen_left`/`corneish_zen_right` with a `//zmk` variant, `nice_nano//zmk`), and `build.yaml`, the overlays and the defconfigs would all need porting. When upgrading ZMK, bump both pins together. Check the GitHub Actions log with `gh run list` / `gh run view --log-failed`.
- Local builds need a full west/Zephyr toolchain (none is set up in the repo). The standard form is `west build -s zmk/app -b corneish_zen_v2_left -- -DZMK_CONFIG=<repo>/config`.
- Flashing: double-tap reset (or use `&bootloader` on the Fn layer) and copy the `.uf2` to the USB drive that appears. Flash both halves when the keymap changes. Left is the central half.

## Layout of `config/`

- `corneish_zen.keymap` is the file most changes touch. It holds custom behaviors (mod-morphs such as `U`→`{` and `J`→`[` when a modifier is held, `Z`→`=`, `Esc`→`` ` ``, and tap-dances for Shift/Caps and RGB on/off), combos, and the layers. Layer indices matter: 0 QWERTY, 1 NUMBER (lower), 2 SYMBOL (raise), 3 Fn (a conditional layer, active when layers 1 and 2 are both on), 4 Game. Combos refer to key positions (0–41, row-major, 12 per row with 6 thumb keys at 36–41) and to layer numbers (`&to 0`, `&to 4`), so reordering layers or keys means updating the combos and `conditional_layers` too. Keep the ASCII comment diagram above each `bindings` block in sync with the bindings.
- `corneish_zen.conf` holds user Kconfig settings (idle sleep timeout, RGB underglow defaults, BT TX power).
- `corneish_zen_v2_{left,right}.overlay` and `corneish_zen.dtsi` define the hardware (kscan matrix pins, e-paper display, battery, LED strip, matrix transforms). The `*_defconfig`, `Kconfig*`, `custom_status_screen.c` and `widgets/` files are copies of the board definition and its custom e-paper status screen (battery, output, layer and peripheral widgets with 1-bit icon bitmaps in `widgets/icons/`). Edit them only for display or hardware changes, and keep in mind that the board files proper come from upstream ZMK's `corneish_zen` board.
