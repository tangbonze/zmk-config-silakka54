# Silakka54 FaceDown · ZMK-Vial

适用于芯片面朝下的 FaceDown 共板 PCB、无名 Pro Micro nRF52840 和原厂 UF2 bootloader。固件文件名中的 MCU-F / MCU-B 指主控模块本体所在的面。主控芯片面朝向键盘 PCB，使用 2×12 针，USB-C 朝板上沿。主控与轴座、二极管、电源开关、Reset、电池座分装在 PCB 两面。

| 半边 | 元件焊接面 | 主控模块安装面 | 只闭合这一组焊桥 | 电池座 | 固件 |
| --- | --- | --- | --- | --- | --- |
| 左手 | B.Cu | F.Cu | JP1、JP3、JP4 | J2 | [左手 Vial · MCU-F](firmware/silakka54-b-left-central-facedown-mcu-F-vial.uf2) |
| 右手 | F.Cu | B.Cu | JP6、JP7、JP8 | J1 | [右手从机 · MCU-B](firmware/silakka54-b-right-peripheral-facedown-mcu-B-vial.uf2) |

焊桥只按主控模块所在面选择。接电池前，用万用表确认电池座丝印负脚通主控 GND，正脚经电源开关通主控 RAW，按下 Reset 时 RST 通 GND。本包固件对应芯片面朝下版本。

## 刷写

1. 分别用 USB 连接每片主控，连续按两次侧边 Reset 进入 UF2 模式。
2. 把对应的 UF2 拷入出现的 USB 磁盘。重启后，两半通电会自动建立分体连接。
3. 用左半边连接 USB，或在电脑、手机的蓝牙设置中配对 `Silakka54`。
4. 如果主控曾配对过其他分体并且现在连不上，可以先给两片各刷一次 [清配对固件](firmware/silakka54-b-settings-reset.uf2)，然后分别刷回正常固件。清配对会清除已保存的连接。

## 默认键位

按 [Sofle 四层键位](https://github.com/tangbonze/zmk-config-sofle/blob/ff3449963394f2dc7cffca5b526ceb0ba379a9ff/config/sofle.keymap) 适配。右上角为 Alt，左上角为反引号，Esc 在 Q 左侧，Tab 在 A 左侧。拇指键从左到右为 Ctrl、Lower、回车、空格、退格（长按 Raise）、GUI。

- 按住 Lower 使用 F 键和符号。
- 按住 Raise 后按 1–5 选择蓝牙槽位，按反引号清除当前槽位。I/J/K/L 为上、左、下、右。
- 同时按住 Lower 和 Raise 进入 Adjust。按左拇指 Ctrl 切换 USB/蓝牙输出，右拇指 GUI 进入刷写模式。W/E/R 控制上一曲、播放暂停、下一曲，I/O/P 控制静音、音量减、音量加。

已保存的改键可能覆盖新默认值。需要恢复时先备份自定义键位，再在改键工具中恢复默认。

## Vial

先给左右手分别刷本分支的 UF2。用 USB 数据线连接左手主机，在 [Vial](https://vial.rocks/) 里选择 Silakka54。界面要求解锁时，按提示同时按住左手左上角的两个键（默认反引号和 1）。通过蓝牙使用时，键盘会继续使用已经保存的键位。

Vial 采用 [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial) 模块，版本固定在 `config/west.yml`。54 个有键位置和 6 个空位来自 PCB 的 5×12 分体矩阵。布局源为 `config/ft_vial/silakka54_facedown/` 下的两个 JSON 文件。修改布局后用模块自带的生成脚本更新头文件，传入 `--no-encoders`。

## 编译

`_front` 和 `_back` 分别表示主控装 F 面和 B 面。构建基于 ZMK v0.3.0 和 `nice_nano_v2`，仓库内附 GitHub Actions 构建矩阵。从已初始化并且执行过 `west update`、`west zephyr-export` 的 ZMK v0.3.0 工作区运行以下命令，替换配置包的绝对路径。

```sh
silakka_config=/absolute/path/to/Silakka54-ZMK
west build -s zmk/app -b nice_nano_v2 -d build/silakka-front -- -DSHIELD=silakka54_b_front -DZMK_CONFIG="$silakka_config/config" -DZMK_EXTRA_MODULES="$silakka_config"
west build -s zmk/app -b nice_nano_v2 -d build/silakka-back -- -DSHIELD=silakka54_b_back -DZMK_CONFIG="$silakka_config/config" -DZMK_EXTRA_MODULES="$silakka_config"
```

UF2 输出在相应目录的 `zephyr/zmk.uf2`。已核对编译后的 GPIO、54 个键位坐标、分体角色和 UF2 格式。尚未在实物上刷写测试。

[无名 nRF52840 刷写资料](https://www.nologo.tech/product/otherboard/NRF52840.html) · [Silakka54 原版键图](https://github.com/Squalius-cephalus/silakka54/blob/75d168c5eaea4bdb635313a8fbcdd6d7009b212f/firmware/keymaps/default/keymap.c) · [ZMK 分体配对排查](https://zmk.dev/docs/troubleshooting/connection-issues)
