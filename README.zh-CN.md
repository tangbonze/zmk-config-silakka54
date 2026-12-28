# zmk-config-silakka54

[English](./README.md) · **简体中文**

> **当前分支：** **`DYA`** — `cormoran/zmk`（`main+dya`，Zephyr 4.1）+ DYA Studio + ZMK KeyTester

**Silakka54** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 显示 / 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，精简省空间 | 无屏（FaceDown 共板） |
| **`DYA`**（当前） | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | 无屏（FaceDown 共板） |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-silakka54/tree/zmk-vial) | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置 | 无屏（FaceDown 共板） |

## 关于 Silakka54

[Silakka54](https://github.com/Squalius-cephalus/silakka54) 是一款 54 键（每半 6×4 + 3 枚拇指键）分体人体工学键盘。

本仓库适配 **Reversible B FaceDown 共板 PCB**（芯片面朝下的 Pro Micro nRF52840，2×12 针，USB-C 朝板上沿）。固件名中的 `MCU-F` / `MCU-B` 表示主控模块本体所在的面。

| 半边 | 元件焊接面 | 主控模块安装面 | 只闭合这一组焊桥 | 电池座 | Shield |
| --- | --- | --- | --- | --- | --- |
| 左手（主机） | `B.Cu` | `F.Cu` | `JP1`、`JP3`、`JP4` | `J2` | `silakka54_b_front` |
| 右手（从机） | `F.Cu` | `B.Cu` | `JP6`、`JP7`、`JP8` | `J1` | `silakka54_b_back` |

> 接电池前，请用万用表确认电池座负极通 `GND`、正极经电源开关通 `RAW`、按下 Reset 时 `RST` 通 `GND`。参考资料：[无名 nRF52840 刷写资料](https://www.nologo.tech/product/otherboard/NRF52840.html) · [ZMK 分体配对排查](https://zmk.dev/docs/troubleshooting/connection-issues)。

## 固件变体（`DYA`）

前往 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `silakka54-b-left-central-facedown-mcu-F-dya.uf2` | 左手（主机 · MCU-F） | DYA Studio + ZMK KeyTester（Actions 构建产物） |
| `silakka54-b-right-peripheral-facedown-mcu-B-dya.uf2` | 右手（从机 · MCU-B） | 分体从机（支持设置中继） |
| `silakka54-b-settings-reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 → 主机，右手 → 从机）。
3. 切换固件分支后若左右手无法配对，请先给两半各刷一次 `settings_reset`，再重新刷入正常固件。

> ⚠️ 请务必将**左手**固件刷到左手（主机），**右手**固件刷到右手（从机）。刷反会导致分体无法配对、键盘无响应。

## 使用 DYA Studio

1. 分别刷入左右手固件（左手 = 主机，右手 = 从机），用 Chrome / Edge（或 Android Chrome / iOS Bluefy）打开 <https://studio.dya.cormoran.works/>。
2. 通过 **USB（Web Serial）** 或 **蓝牙（Web Bluetooth）** 连接**左手**（`Silakka54 by Keebnerd`）。
3. 主机端已设置 `CONFIG_ZMK_STUDIO_LOCKING=n`，**默认常开解锁**。

### DYA 扩展功能
- **可视化键位编辑**与实时按键高亮
- **运行时宏与组合键**（网页创建，无需重编固件）
- **蓝牙连接管理**（配置档重命名、切换、解绑）
- **主机 OS 识别与自动默认层切换**
- **设备设置**（休眠/待机超时自动中继到右手）
- **诊断工具：** 抖键检测、看门狗、电池历史曲线
- **ZMK KeyTester（WebHID 物理矩阵测试）：** USB 连接左手后打开
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-silakka54>

> ⚠️ `cormoran/zmk`（`main+dya`）为实验性分支；若追求极致稳定，建议使用默认的 `zmk-studio` 分支。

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

可直接前往 **Actions → 最新 `DYA` 分支构建 → Artifacts → `zmk-firmware`** 下载 `.uf2` 固件。

本地编译（`cormoran/zmk` `main+dya` + Zephyr 4.1，`west zmk-build`）：
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## 上游依赖

- [cormoran/zmk](https://github.com/cormoran/zmk) (`main+dya`) & DYA Studio feature modules
- [cormoran/zephyr](https://github.com/cormoran/zephyr) (`v4.1.0+zmk-fixes+nrf-half-duplex-uart`)
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester) (WebHID physical matrix tester)

## 许可证

MIT
