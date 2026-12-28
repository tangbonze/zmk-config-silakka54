# zmk-config-silakka54

[English](./README.md) · **简体中文**

> **当前分支：** **`zmk-vial`** — ZMK + `tangbonze/zmk-vial`（Vial 协议支持）

**Silakka54** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 显示 / 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，精简省空间 | 无屏（FaceDown 共板） |
| [`DYA`](https://github.com/tangbonze/zmk-config-silakka54/tree/DYA) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | 无屏（FaceDown 共板） |
| **`zmk-vial`**（当前） | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置 | 无屏（FaceDown 共板） |

## 关于 Silakka54

[Silakka54](https://github.com/Squalius-cephalus/silakka54) 是一款 54 键（每半 6×4 + 3 枚拇指键）分体人体工学键盘。

本仓库适配 **Reversible B FaceDown 共板 PCB**（芯片面朝下的 Pro Micro nRF52840，2×12 针，USB-C 朝板上沿）。固件名中的 `MCU-F` / `MCU-B` 表示主控模块本体所在的面。

| 半边 | 元件焊接面 | 主控模块安装面 | 只闭合这一组焊桥 | 电池座 | Shield |
| --- | --- | --- | --- | --- | --- |
| 左手（主机） | `B.Cu` | `F.Cu` | `JP1`、`JP3`、`JP4` | `J2` | `silakka54_b_front` |
| 右手（从机） | `F.Cu` | `B.Cu` | `JP6`、`JP7`、`JP8` | `J1` | `silakka54_b_back` |

> 接电池前，请用万用表确认电池座负极通 `GND`、正极经电源开关通 `RAW`、按下 Reset 时 `RST` 通 `GND`。参考资料：[无名 nRF52840 刷写资料](https://www.nologo.tech/product/otherboard/NRF52840.html) · [ZMK 分体配对排查](https://zmk.dev/docs/troubleshooting/connection-issues)。

## 固件变体（`zmk-vial`）

前往 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `silakka54-b-left-central-facedown-mcu-F-vial.uf2` | 左手（主机 · MCU-F） | ZMK-Vial USB（同时附带于 `firmware/`） |
| `silakka54-b-right-peripheral-facedown-mcu-B-vial.uf2` | 右手（从机 · MCU-B） | 分体从机（同时附带于 `firmware/`） |
| `silakka54-b-settings-reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 → 主机，右手 → 从机）。
3. 切换固件分支后若左右手无法配对，请先给两半各刷一次 `settings_reset`，再重新刷入正常固件。

> ⚠️ 请务必将**左手**固件刷到左手（主机），**右手**固件刷到右手（从机）。刷反会导致分体无法配对、键盘无响应。

## 使用 Vial（ZMK-Vial）

1. 分别刷入左右手固件（左手 = 主机，右手 = 从机）。
2. 用 **USB** 连接**左手**（`Silakka54 by Keebnerd`），打开 [Vial](https://vial.rocks/) 或 Vial 桌面客户端。
- **键盘名称：** `Silakka54 by Keebnerd`（蓝牙名：`Silakka54`，USB 厂商名：`Keebnerd`；定义文件：`config/ft_vial/silakka54_facedown/ft_vial_keyboard.h`）
- **解锁组合键：** Vial 提示解锁时，按住左手左上角两颗键（默认 `` ` `` 和 `1`）

### Vial 功能
- 实时键位与层级编辑（写入 ZMK 运行时键位存储，USB 与蓝牙共用）
- **16 个宏**（1024 B）、**8 个 Tap Dance**、**8 个组合键**、**8 个 Key Override**
- 内置**矩阵测试（Matrix tester）**、蓝牙控制键（在 **User** 分类）及部分 QMK 设置

## 键位布局

键位图由 [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) 自动生成，并通过 `.github/workflows/keymap_drawer.yml` 保持同步。
完整四层总图：[`keymap-drawer/silakka54.svg`](keymap-drawer/silakka54.svg)。

按 `tangbonze/zmk-config-sofle` 四层键位适配：

| 编号 | 层名 | 内容 | 触发方式 |
| --- | --- | --- | --- |
| 0 | `default` | 基础 QWERTY，左上角 `` ` ``，右上角 `ALT`，拇指 `CTRL / MO 1 / RET / SPACE / LT 2 BSPC / GUI` | 默认层 |
| 1 | `lower` | `F1`–`F12`、数字、符号 | 按住左手第 2 枚拇指键（`&mo 1`） |
| 2 | `raise` | 蓝牙槽位 0–4、`BT_CLR`、方向键（`I/J/K/L`）、导航、剪贴板 | 长按右手第 2 枚拇指键（`&lt 2 BACKSPACE`） |
| 3 | `adjust` | `F1`–`F12`、亮度、媒体（`W/E/R`）、音量（`I/O/P`）、`&out OUT_TOG`、`&bootloader` | 同时按住 `LOWER` + `RAISE` |

**默认层（`default`）**

![default layer](keymap-drawer/layers/default.svg)

**LOWER 层（`lower`）**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE 层（`raise`）**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST 层（`adjust`）**

![adjust layer](keymap-drawer/layers/adjust.svg)

## 固件编译

可直接前往 **Actions → 最新 `zmk-vial` 分支构建 → Artifacts → `zmk-firmware`** 下载 `.uf2` 固件。

本地编译（ZMK `v0.3.0` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial)）：
```bash
west init -l config
west update
west zephyr-export
# 按 build.yaml 参数编译（board: nice_nano_v2）
```

## 上游依赖

- [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) (`v0.3.0`)
- [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial)

## 许可证

MIT
