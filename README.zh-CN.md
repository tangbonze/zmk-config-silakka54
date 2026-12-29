# zmk-config-silakka54

[English](./README.md) · **简体中文**

> **当前分支：** **`DYA`** — `cormoran/zmk` `main+dya` + Zephyr 4.1 + DYA Studio

**Silakka54** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

> **全分支通用特性：** 通过 [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) 默认启用 **蓝牙优先输出**（BLE 未连接时自动回退 USB，`&out OUT_TOG` 可运行时切换）；内置 [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid)（**USB Raw HID `0xFF69`**），支持在 **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 中自动识别机型/分支/版本与一键进 DFU。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，精简省空间 | FaceDown MCU 单版本 |
| **`DYA`**（当前） | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键/Tap Dance、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | FaceDown MCU 单版本 |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-vial) | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置 | FaceDown MCU 单版本 |

## 关于 Silakka54

[Silakka54](https://github.com/Squalius-cephalus/silakka54) 是一款 54 键（每半 6×4 + 3 枚拇指键）分体人体工学键盘。

本仓库适配 **Reversible B FaceDown PCB**（主控芯片朝下焊接的 Pro Micro nRF52840，2×12 排针，USB-C 朝向上边缘）。固件文件名中的 `MCU-F` / `MCU-B` 表示主控所在的 PCB 面。

| 半边 | 元件面 | 主控面 | 焊盘跳线（仅焊这一组） | 电池座 | Shield |
| --- | --- | --- | --- | --- | --- |
| 左手（主机） | `B.Cu` | `F.Cu` | `JP1`, `JP3`, `JP4` | `J2` | `silakka54_b_front` |
| 右手（从机） | `F.Cu` | `B.Cu` | `JP6`, `JP7`, `JP8` | `J1` | `silakka54_b_back` |

USB / BLE 名称：产品名 **`Silakka54 by Keebnerd`** · 厂商名 **`Keebnerd`** · 蓝牙短名 **`Silakka54`**

> 接电池前请用万用表确认：电池 `−` 通往 `GND`，`+` 经开关通往 `RAW`，按下 `RST` 时短接到 `GND`。硬件参考：[nRF52840 刷写指南](https://www.nologo.tech/product/otherboard/NRF52840.html) · [ZMK 分体排障](https://zmk.dev/docs/troubleshooting/connection-issues)。

## 固件变体（`DYA`）

前往 **[GitHub Releases（`DYA-v1.1.3`）](https://github.com/tangbonze/zmk-config-silakka54/releases/tag/DYA-v1.1.3)**、**[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 或 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `silakka54-b-left-central-facedown-mcu-F-*.uf2` | 左手（主机 · MCU-F） | 分体主机 |
| `silakka54-b-right-peripheral-facedown-mcu-B-*.uf2` | 右手（从机 · MCU-B） | 分体从机 |
| `silakka54-b-settings-reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 = 主机，右手 = 从机）。
3. 切换固件分支后若两半无法配对，请先在两半上刷写 `settings_reset.uf2`，再重新刷写正常固件。

> ⚠️ 请务必刷入对应半边的固件（左手 = 主机，右手 = 从机），主从刷反会导致键盘无响应。

## 使用 DYA Studio

1. 按主从角色刷写两半固件（左手 = 主机，右手 = 从机），在 Chrome/Edge（或 Android Chrome / iOS Bluefy）打开 <https://studio.dya.cormoran.works/>。
2. 通过 **USB（Web Serial）** 或 **蓝牙（Web Bluetooth）** 连接 **左手（MCU-F）**（`Silakka54 by Keebnerd`）。
3. `CONFIG_ZMK_STUDIO_LOCKING=n` 保持 **默认免解锁**。

### DYA 扩展功能
- **键位编辑器**（带实时按键高亮）
- **运行时宏、组合键与 Tap Dance**（浏览器内修改，无需重编译）
- **BLE 连接管理**（重命名、切换、解除配对）
- **OS 识别与自动默认层**
- **设备设置**（待机/休眠时间同步到从机）
- **诊断工具：** 抖键检测、看门狗、电池历史曲线
- **ZMK KeyTester（WebHID 物理矩阵测试）：** 用 USB 连接左手（MCU-F）后打开
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-silakka54>

> ⚠️ `cormoran/zmk`（`main+dya`）属于实验性分支；追求极致稳定建议使用默认的 `zmk-studio` 分支。

## 键位布局

由 [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) 生成并通过 `.github/workflows/keymap_drawer.yml` 自动更新。
完整总览图：[`keymap-drawer/silakka54.svg`](keymap-drawer/silakka54.svg)。

键位适配自 `tangbonze/zmk-config-sofle`（`config/sofle.keymap`）：

| 索引 | 层名 | 内容 | 激活方式 |
| --- | --- | --- | --- |
| 0 | `default` | 基础 QWERTY，左上 `` ` ``、右上 `ALT`，拇指 `CTRL / MO 1 / RET / SPACE / LT 2 BSPC / GUI` | 默认基础层 |
| 1 | `lower` | `F1`–`F12`、数字、符号 | 按住左手第 2 枚拇指键（`&mo 1`） |
| 2 | `raise` | 蓝牙配置档 0–4、`BT_CLR`、方向键（`I/J/K/L`）、导航、剪贴板 | 按住右手第 2 枚拇指键（`&lt 2 BACKSPACE`） |
| 3 | `adjust` | `F1`–`F12`、亮度、媒体（`W/E/R`）、音量（`I/O/P`）、`&out OUT_TOG`、`&bootloader` | 同时按住 `LOWER` + `RAISE` |

**默认层（`default`）**

![default layer](keymap-drawer/layers/default.svg)

**LOWER 层（`lower`）**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE 层（`raise`）**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST 层（`adjust`）**

![adjust layer](keymap-drawer/layers/adjust.svg)

## 固件构建

预编译 `.uf2` 可在 [GitHub Releases（`DYA-v1.1.3`）](https://github.com/tangbonze/zmk-config-silakka54/releases/tag/DYA-v1.1.3)、[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/) 或 **Actions → 最新 `DYA` 构建 → Artifacts → `zmk-firmware`** 下载。

使用 `cormoran/zmk`（`main+dya`）+ Zephyr 4.1 本地构建：
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## 依赖模块

- [cormoran/zmk](https://github.com/cormoran/zmk)（`main+dya` + Zephyr 4.1）
- DYA Studio 模块：`zmk-module-runtime-input-processor`、`zmk-module-ble-management`、`zmk-module-settings-rpc`、`zmk-feature-custom-settings`、`zmk-feature-os-detection`、`zmk-feature-default-layer`、`zmk-feature-runtime-macro`、`zmk-feature-runtime-combo`、`zmk-feature-runtime-tapdance`、`zmk-feature-device-info`、`zmk-feature-watchdog`、`zmk-module-battery-history`
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester)（WebHID 物理矩阵测试）
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid)（`0xFF69` USB Raw HID）
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority)（默认蓝牙优先）

## 许可证

MIT
