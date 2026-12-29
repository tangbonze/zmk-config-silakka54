# zmk-config-silakka54

**English** · [简体中文](./README.zh-CN.md)

> **Current branch:** **`DYA`** — `cormoran/zmk` `main+dya` + Zephyr 4.1 + DYA Studio

Unified ZMK firmware repository for the **Silakka54** split keyboard, maintained across three branches: **`zmk-studio`** (default), **`DYA`**, and **`zmk-vial`**.

> **Common across all branches:** **BLE-preferred output** by default via [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) (automatic USB fallback whenever BLE is disconnected; `&out OUT_TOG` switches at runtime), plus **USB Raw HID (`0xFF69`)** via [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid) for automatic detection, version checking, and one-click DFU in **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**.

## Firmware Branches & Comparison

| Branch | ZMK Base | Configurator | Connection | Key Features | Variants |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (default)`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-studio) | Official ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB (unlocked by default) | Stable official ZMK release, visual keymap & layer editing, minimal footprint | FaceDown MCU |
| **`DYA`** (current) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB & Web Bluetooth | Runtime macros/combos/tap dance, BLE profile manager, OS detection & auto default layer, chatter diagnostics, watchdog, battery history, ZMK KeyTester (WebHID) | FaceDown MCU |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-vial) | Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial desktop | USB + BLE (Vial desktop) | QMK/Vial-compatible keymap, 16 macros, 8 tap dances, 8 combos, 8 key overrides, matrix tester, QMK settings | FaceDown MCU |

## About Silakka54

[Silakka54](https://github.com/Squalius-cephalus/silakka54) is a 54-key (6×4 + 3 thumb keys per half) split ergonomic keyboard.

This repository targets the **Reversible B FaceDown PCB** with chip-face-down Pro Micro nRF52840 (2×12 pin headers, USB-C facing the top edge). `MCU-F` / `MCU-B` in firmware filenames indicates which PCB side the controller module sits on.

| Half | Component Side | MCU Side | Solder Jumpers (ONLY this set) | Battery Header | Shield |
| --- | --- | --- | --- | --- | --- |
| Left (central) | `B.Cu` | `F.Cu` | `JP1`, `JP3`, `JP4` | `J2` | `silakka54_b_front` |
| Right (peripheral) | `F.Cu` | `B.Cu` | `JP6`, `JP7`, `JP8` | `J1` | `silakka54_b_back` |

USB / BLE Name: Product **`Silakka54 by Keebnerd`** · Manufacturer **`Keebnerd`** · BLE **`Silakka54`**

> Before attaching a battery, verify with a multimeter that battery `−` goes to `GND`, `+` goes through the power switch to `RAW`, and `RST` shorts to `GND` when pressed. Hardware references: [nRF52840 flashing guide](https://www.nologo.tech/product/otherboard/NRF52840.html) · [ZMK split troubleshooting](https://zmk.dev/docs/troubleshooting/connection-issues).

## Firmware Variants (`DYA`)

Download from **[GitHub Releases (`DYA-v1.1.3`)](https://github.com/tangbonze/zmk-config-silakka54/releases/tag/DYA-v1.1.3)**, **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**, or **GitHub Actions → latest run → Artifacts → `zmk-firmware`**:

| Artifact | Half | Description |
| --- | --- | --- |
| `silakka54-b-left-central-facedown-mcu-F-*.uf2` | Left (central · MCU-F) | Split central (also mirrored in `firmware/` where present) |
| `silakka54-b-right-peripheral-facedown-mcu-B-*.uf2` | Right (peripheral · MCU-B) | Split peripheral |
| `silakka54-b-settings-reset.uf2` | Either half | Clear saved pairing & runtime settings |

### Flashing Steps
1. Connect one half over USB and double-tap the Reset button to enter UF2 bootloader mode.
2. Drag the matching `.uf2` file onto the mounted USB drive (left = central, right = peripheral).
3. If the halves fail to pair after switching firmware branches, flash `settings_reset.uf2` on both halves first, then re-flash the normal firmware.

> ⚠️ Always flash each half's matching file (left = central, right = peripheral). Swapping central/peripheral firmware leaves the keyboard unresponsive.

## Using DYA Studio

1. Flash both halves (left = central, right = peripheral) and open <https://studio.dya.cormoran.works/> in Chrome/Edge (or Android Chrome / iOS Bluefy).
2. Connect to the **left half (MCU-F)** (`Silakka54 by Keebnerd`) via **USB (Web Serial)** or **Bluetooth (Web Bluetooth)**.
3. `CONFIG_ZMK_STUDIO_LOCKING=n` keeps Studio **unlocked by default**.

### DYA Extended Features
- **Keymap Editor** with live key highlighting
- **Runtime Macros, Combos & Tap Dance** edited in browser without reflashing
- **BLE Connection Management** (rename, switch, unpair profiles)
- **OS Detection & Automatic Default Layer**
- **Device Settings** (idle/sleep timeouts synced to peripheral half)
- **Diagnostics:** chatter detection, watchdog, battery history
- **ZMK KeyTester (WebHID Physical Matrix):** connect the left half (MCU-F) via USB and open
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-silakka54>

> ⚠️ `cormoran/zmk` (`main+dya`) is experimental; if stability matters most, use the default `zmk-studio` branch.

## Keymap Layout

Generated by [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) and automatically updated by `.github/workflows/keymap_drawer.yml`.
Full combined diagram: [`keymap-drawer/silakka54.svg`](keymap-drawer/silakka54.svg).

Adapted from `tangbonze/zmk-config-sofle` (`config/sofle.keymap`):

| Index | Layer | Contents | Activation |
| --- | --- | --- | --- |
| 0 | `default` | Base QWERTY, `` ` `` top-left, `ALT` top-right, thumbs `CTRL / MO 1 / RET / SPACE / LT 2 BSPC / GUI` | Base layer |
| 1 | `lower` | `F1`–`F12`, numbers, symbols | Hold left thumb #2 (`&mo 1`) |
| 2 | `raise` | BT profiles 0–4, `BT_CLR`, arrows (`I/J/K/L`), navigation, clipboard | Hold right thumb #2 (`&lt 2 BACKSPACE`) |
| 3 | `adjust` | `F1`–`F12`, brightness, media (`W/E/R`), volume (`I/O/P`), `&out OUT_TOG`, `&bootloader` | Hold `LOWER` + `RAISE` |

**Default layer (`default`)**

![default layer](keymap-drawer/layers/default.svg)

**LOWER layer (`lower`)**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE layer (`raise`)**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST layer (`adjust`)**

![adjust layer](keymap-drawer/layers/adjust.svg)

## Firmware Build

Prebuilt `.uf2` files are available under [GitHub Releases (`DYA-v1.1.3`)](https://github.com/tangbonze/zmk-config-silakka54/releases/tag/DYA-v1.1.3), [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/), or **Actions → latest `DYA` run → Artifacts → `zmk-firmware`**.

To build locally with `cormoran/zmk` (`main+dya`) + Zephyr 4.1:
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## Dependencies

- [cormoran/zmk](https://github.com/cormoran/zmk) (`main+dya` + Zephyr 4.1)
- DYA Studio modules: `zmk-module-runtime-input-processor`, `zmk-module-ble-management`, `zmk-module-settings-rpc`, `zmk-feature-custom-settings`, `zmk-feature-os-detection`, `zmk-feature-default-layer`, `zmk-feature-runtime-macro`, `zmk-feature-runtime-combo`, `zmk-feature-runtime-tapdance`, `zmk-feature-device-info`, `zmk-feature-watchdog`, `zmk-module-battery-history`
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester) (WebHID physical matrix)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid) (`0xFF69` USB Raw HID)
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority) (BLE-preferred output)

## License

MIT
