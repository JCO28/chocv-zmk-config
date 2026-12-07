# ChocV R18 firmware

ZMK v0.3.0 / nice!nano v2 / single ChocV shield. This is source, not compiled firmware. Both profiles use the same keymap. The host must use standard US Colemak, not Colemak-DH. Matrix wiring preserved from supplied overlay.

## Build without a local toolchain

1. Extract this archive. Create an empty GitHub repository (e.g. `chocv-zmk-config`), with no initial README. Commit the contents of this folder at the repository root, including `.github/workflows/build.yml` (hidden folder), `boards`, `config`, and `build.yaml`.
2. In GitHub, go to Actions > Build ChocV firmware. Enable workflows if prompted. A push starts a build; alternatively select Run workflow after committing.
3. Open the completed run and download the `firmware` artifact. It should contain `chocv-r18-performance.uf2` and `chocv-r18-balanced.uf2`. If a run fails, retain the logs and do not flash anything.
4. Keep the original working UF2 backup. Double-tap reset to enter the nice!nano bootloader, then copy only ONE of the generated UF2s to the mounted bootloader drive. Test USB first, then Bluetooth, then deep sleep and keypress wake. A wake key may not be delivered as a normal keystroke. Re-pair if necessary; do not clear bonds unless required.

## Profiles

Performance requests 7.5 ms connection interval (min/max 6 units) and zero peripheral latency. Balanced requests 7.5-15 ms and peripheral latency 30. Both use 1 ms press / 5 ms release debounce, interrupt-based matrix scan, 30 s idle, 15 min deep sleep, USB and BLE. Host determines actual connection interval. Performance overrides the shared balanced values via build.yaml CMake Kconfig arguments. Check the generated Kconfig in Actions to confirm effective values.

## Keymap

Host standard Colemak; firmware sends QWERTY position codes on BASE. NAV shortcuts include inverse mapping Ctrl+Y. GAME uses inverse host Colemak mapping for translated key events; raw-input games may require rebinding. Original thumb bindings and five layers retained. HOME-row mods on BASE and NUM: balanced flavor, 280 ms tapping term, 175 ms quick tap, 125 ms prior idle, opposite-hand plus thumb position triggers. Corrected invalid legacy RPA alias to RPAR, QUOT to SQT. MEDIA exists but original keymap has no direct layer activation; no new binding was added. No manual soft-off or Studio added in this build. Keep the host layout as Colemak on each Bluetooth host.

## Validation

Static checks only: five layers x 36 bindings, all 36 matrix positions and 14 GPIO entries preserved, YAML parsed. Firmware has not been compiled or tested on hardware. Version v0.3.0 deliberately pinned to match documented board identifier and avoid rolling changes. Review Actions logs for errors and effective Kconfig values before flashing. Test for accidental modifiers, dropped or duplicate keys, Bluetooth reconnection, wake-up, battery reporting, and actual autonomy.

References: https://v0-3-branch.zmk.dev/docs/user-setup ; https://v0-3-branch.zmk.dev/docs/config/kscan ; https://v0-3-branch.zmk.dev/docs/config/behaviors ; https://github.com/zmkfirmware/zmk/tree/v0.3.0
