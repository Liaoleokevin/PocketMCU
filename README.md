# PocketMCU

**手机端单片机开发 App（Android）**：用一根 OTG 数据线把开发板接到手机，在手机上写代码、一键编译、一键烧录、看串口输出，不依赖电脑。

当前版本：**4.1.3**（versionCode 50，minSdk 26 / Android 8.0+，targetSdk 28 为有意选择）
支持语言：**中文 / English**（App 内抽屉底部可一键切换，自动重启生效）

> English README: [README.en.md](README.en.md)

---

## 这是什么

PocketMCU 把真正的 `arduino-cli` + 官方 Arduino 核心 + GCC 工具链放进手机里：App 内置 `proot`，4.1.3 起安装包直接内置完整的 ESP32 离线运行环境（arduino-esp32 3.3.13 + arm64 工具链 + 5 款芯片预编译库 + 便携 Python），首次编译只需本地解压、无需联网下载；STM32 运行环境首次从 CDN 自动下载；烧录协议**全部用纯 Java 实现**（Cortex-M SWD 调试寄存器操作 + ST Flash 算法、ESP32 串口 ROM Bootloader），不需要电脑上的任何烧录工具。

主要面向 **蓝桥杯嵌入式竞赛板 CT117E-M4（STM32G431RBT6）**，同时内置 **STM32 系列** 与 **ESP32 系列**（ESP32 / S2 / S3 / C3 / C6）两个通用系列工具包。

| 板型系列 | 编译 | 烧录方式 |
|---|---|---|
| 蓝桥杯 CT117E-M4（STM32G431RBT6） | arduino-cli + STM32 核心 2.12.0 + arm-none-eabi-gcc 14.2.1（板载 24MHz 外部晶振、128KB Flash / 32KB RAM） | 板载 CMSIS-DAP (DAPLink) → SWD，ST Flash 算法（FLM） |
| STM32 系列（CMSIS-DAP 自动识别芯片） | 同上（FQBN 按检测到的芯片自动选择） | CMSIS-DAP → SWD，寄存器级直接操作 Flash（F0/F1/F3/F4/G0/G4/L0/L1，F7 只识别不烧录） |
| ESP32 系列（ESP32 / S2 / S3 / C3 / C6） | arduino-esp32 3.3.13（4.1.3 起安装包内置离线环境，首次编译本地解压，无需下载） | USB 串口 ROM Bootloader（esptool 协议，多镜像按 flash_args 偏移写入） |

---

## 4.1.3 功能一览

| 模块 | 说明 |
|---|---|
| 代码编辑器 | WebView + CodeMirror 5：C/C++ 高亮、括号匹配/自动闭合、当前行高亮、行号、自动保存；编辑区/输出区可拖动分隔条（高度记忆） |
| 文件与文件夹草图 | 抽屉管理文件；支持文件夹草图：一个文件夹里可以有多个 `.ino` / `.h` / `.cpp`，编译时**整文件夹合并**（每个文件的 `setup()/loop()` 都会真正跑起来），烧录同样针对整个文件夹 |
| 自动识别开发板 | 插上板子自动识别：SWD 读 `DBGMCU_IDCODE` / 芯片 ID；USB 串口按 esptool 协议读芯片 → 自动切到对应系列工具 |
| 编译/烧录前自检 | 输出面板逐项列出 ✓ / ⚠ / ✗；检测不通过**只提示、不擦写** |
| 编译信息 | 固件 Flash/RAM 占用、编译耗时、CPU 平均负载/峰值内存、各阶段耗时；固定 3 核并行（`--jobs 3`）；固定 `--build-path` 增量编译（改草图后只需几秒） |
| 晶振识别与切换 | 识别板子时用 SWD 实测外部 24MHz 晶振是否起振（HSERDY）；识别前「晶振」按钮灰色不可点；识别后可切换 7 档时钟预设（HSI/HSE：170 / 80 / 48 / 24 / 16 MHz）；切换后**自动生成一个文件夹草图**，里面是 `clock_config.ino`（`extern "C"` 重写 `SystemClock_Config()`）和主文件，直接往里面新建/导入程序即可 |
| 图片转代码 | 选择一张图片 → 缩到 160×120 RGB565 → 生成可在 CT117E-M4 240×320 LCD 上显示的 `.ino`（显示时放大 2 倍铺满）；中文/英文界面分别使用对应注释模板 |
| 烧录提速 | ESP32：烧录前尝试 `CHANGE_BAUDRATE` 切到 921600 bps（失败保持 115200）；SWD：连接后把 SWD 时钟从 1 MHz 提到 4 MHz（不行自动退回），批量写 + 批量读回校验 |
| 串口监视器 | 9600–115200 波特率，实时看板子输出 |
| 中英文切换 | 界面静态文案、输出日志、提示、生成文件注释全部双语；612 条 Java 文案 + 148 条前端文案内置字典，未命中自动回落中文 |
| 示例程序 | 首次启动自动写入 ESP32 LED 闪烁示例、CT117E-M4 LED 示例；`firmware/` 另附 LED、LCD CPU 信息、HSE 170MHz 时钟覆盖示例 |
| 崩溃记录 | 异常自动写入 `crash.log`，重启后可一键查看 |

---

## 快速开始（CT117E-M4）

1. 从 [Releases](https://github.com/Liaoleokevin/PocketMCU/releases) 下载 `PocketMCU-4.1.3.apk`（约 523 MB，Android 8.0+，手机需支持 USB Host / OTG；ESP32 环境已内置，首次编译无需下载；STM32 基础环境首次需联网约 113 MB，建议 Wi-Fi）。
2. 用 **Type-C 数据线**把开发板的**烧录口（CN2，DAPLink 一侧）**接到手机（OTG），确认板上 **J6 (SWCLK) / J7 (NRST) / J8 (SWDIO)** 跳线帽都在；首次使用允许“访问 USB 设备”。
3. 顶部开发板下拉选择 **蓝桥杯 CT117E-M4（STM32G431RBT6）**（插板后点「识别」也可自动选），然后写代码或导入 `firmware/led_blink.ino`。
4. 点「编译」：首次会自动下载并解压运行环境与工具链（rootfs 约 34 MB + 工具链约 79 MB）；之后为增量编译，成功后输出 Flash/RAM 占用。
5. 点「烧录」：检测 → 连接 SWD → 下载 Flash 算法到 SRAM → 擦除 → 编程 → 读回校验 → 复位运行。

使用说明与 FAQ 见 **[docs/USAGE.md](docs/USAGE.md)**；硬件引脚、工具链版本、编译/烧录参数见 **[docs/CONFIGURATION.md](docs/CONFIGURATION.md)**；版本记录与已知问题见 **[docs/CHANGELOG.md](docs/CHANGELOG.md)**。

---

## 仓库结构

```
.
├── README.md / README.en.md      # 中文 / 英文说明
├── LICENSE                       # 本项目代码 MIT；第三方组件各自许可
├── .gitignore
├── docs/
│   ├── USAGE.md                  # 安装、接线、编译、烧录、串口、晶振切换、FAQ
│   ├── CONFIGURATION.md          # 硬件清单 / 引脚表 / 工具链 / 烧录参数 / 构建环境
│   ├── CHANGELOG.md              # 版本记录 + 已知问题 + 验证状态
│   ├── PocketMCU-使用说明书.docx  # 使用说明书（Word 版）
│   └── PocketMCU-软件介绍.docx    # 软件介绍（Word 版）
├── firmware/                     # CT117E-M4 示例草图
│   ├── README.md
│   ├── led_blink.ino             # LED + 按键最小验证（寄存器级）
│   ├── lcd_cpu_info.ino          # LCD 8080 并口驱动 + CPU/芯片信息显示
│   └── clock_hse_170m.ino        # 外部 24MHz HSE → PLL → 170MHz 时钟覆盖示例
└── PocketMCU/                    # Android 工程（Gradle 7.6.4 / AGP 7.4.2 / Java 11）
    ├── build.gradle / settings.gradle / gradle.properties
    └── app/
        ├── build.gradle
        └── src/
            ├── main/
            │   ├── AndroidManifest.xml
            │   ├── java/com/pocketmcu/
            │   │   ├── MainActivity.java      WebView 外壳 + JS 桥 + USB 权限 + 串口监视
            │   │   ├── series/                系列工具包（按所选板型路由）
            │   │   │   ├── SeriesTool.java / SeriesTools.java
            │   │   │   ├── ct117e/Ct117eTool.java   CT117E-M4（G431 专用 SWD）
            │   │   │   ├── stm32/Stm32Tool.java     STM32 通用（CMSIS-DAP 自动识别）
            │   │   │   └── esp32/Esp32Tool.java     ESP32 系列（串口 ROM）
            │   │   ├── swd/                   CMSIS-DAP v1 + SWD + G431 FLM 烧录 + 通用 STM32 烧录 + 芯片目录
            │   │   ├── flash/                 ESP32 串口 ROM 烧录（esptool 协议）+ 串口传输 + 板型定义
            │   │   ├── toolchain/             proot + arduino-cli 编译管线 + 资源采样
            │   │   ├── diag/                  自动识别 + 编译/烧录前自检
            │   │   ├── clock/                 晶振时钟预设与 SystemClock_Config 代码生成
            │   │   ├── compiler/              Intel HEX 解析 / 编译异常
            │   │   ├── usb/                   USB 串口适配
            │   │   └── i18n/                  I18n.t() 运行时翻译 + EnCatalog 英文词典
            │   ├── assets/
            │   │   ├── www/                   index.html / style.css / app.js / CodeMirror 5
            │   │   ├── proot/                 proot 运行时（proot / proot_loader / libtalloc / libandroid-shmem）
            │   │   ├── flm/stm32g4xx_128.bin  STM32G4 128KB Flash 算法
            │   │   ├── image_sketch.tpl       图片转代码模板（中文注释）
            │   │   └── image_sketch_en.tpl    图片转代码模板（英文注释）
            │   └── res/
            └── test/java/com/pocketmcu/       单元测试（22 项：时钟预设 / ESP32 协议 / Intel HEX / 系列路由 / STM32 目录）
```

---

## 从源码构建

环境要求：**JDK 17**、**Android SDK Platform 33**、**Build-Tools 33.0.2**、**Gradle 7.6.4**。

```bash
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/android-sdk
cd PocketMCU
# 首次需创建 local.properties（已被 .gitignore 忽略）：sdk.dir=/path/to/android-sdk

gradle --no-daemon testDebugUnitTest   # 22 项单元测试
gradle --no-daemon assembleDebug       # debug 构建
```

发布签名（可选；未提供时 release 退化为 debug 签名，仅本地测试用）：

```bash
export POCKETMCU_KEYSTORE=/path/to/your.jks
export POCKETMCU_KEYSTORE_PASSWORD=...
export POCKETMCU_KEY_ALIAS=...
export POCKETMCU_KEY_PASSWORD=...
gradle --no-daemon assembleRelease     # → app/build/outputs/apk/release/app-release.apk（约 523 MB）
```

> 构建说明：ESP32 离线环境包 `esp32env.tar.xz`（约 499 MB）超过 GitHub 单文件 100 MB 限制，未直接入库；`app/build.gradle` 的 `fetchEsp32Env` 任务会在构建前自动从 CDN 下载到 `app/src/main/assets/esp32env.tar.xz`（已存在则跳过）。便携 Python 包 `python3.tar.xz` 已随仓库提供。

> 仓库**不包含**任何 keystore、签名密码或本地 SDK 路径。远程环境包（rootfs / arduino15 / Python）的下载地址在 `ProotCompiler.ROOTFS_URL`、`ARDUINO15_URL`、`PYTHON_URL`，如需长期开源部署请自行转存并替换为稳定镜像。

---

## 验证状态（如实说明）

| 项目 | 状态 |
|---|---|
| STM32 设备内编译（proot + arduino-cli + STM32 核心 2.12.0） | ✅ 真机验证 |
| CT117E-M4 SWD 烧录（擦除 → 编程 → 校验 → 复位运行） | ✅ 真机验证（直供电场景已验证可正常运行） |
| 多 `.ino` 文件夹草图整文件夹合并编译 | ✅ 代码完成、单测覆盖；真机编译按实际项目持续验证 |
| 图片转代码（CT117E LCD 显示） | ✅ 生成代码可用（160×120 RGB565 放大 2 倍）；显示方向受屏幕个体差异影响，模板里预留 `IMG_FLIP_H/V` |
| 晶振识别（HSERDY 实测）与 7 档时钟切换 | ⚠️ 代码完成、配置代码通过语法检查与单元测试；**HSE 起振读数与各频档实际运行未真机验证** |
| 中英文切换（4.1.0） | ⚠️ 构建通过；**真机切换与英文界面排版未验证**（若自动重启未生效，手动重开 App 即生效） |
| ESP32 系列（编译 + 921600 提速烧录） | ⚠️ 代码完成、协议单测通过；未在真实 ESP32 板卡上验证 |
| STM32 通用系列（非 G431 的寄存器级烧录） | ⚠️ 代码完成、单测通过；未在真实板卡上验证 |
| 直供电口（USB DEVICE）供电 | 使用前请先拔掉 **J7（NRST）** 跳线帽（必要时 J6/J8 一并拔掉），否则未上电的板载 DAPLink 会把 NRST 拉低导致 MCU 一直复位 |
| 已知限制 | 无在线库管理器（额外库需以 `.h/.cpp` 放进草图文件夹）；不支持 ST-Link / DFU / RDP 解锁；F7 仅识别不烧录 |

---

## 第三方组件与许可

- 本项目自身代码：**MIT**（见 `LICENSE`）。
- 内置或运行时下载的第三方组件保留各自许可：**proot**（GPL-2.0）、**Ubuntu 22.04 arm64 rootfs**、**arduino-cli**（GPL-3.0）、**STMicroelectronics STM32 Arduino 核心**（LGPL-2.1 等）、**xpack arm-none-eabi-gcc**（GPL-3.0 等）、**espressif arduino-esp32 核心与工具链**、**便携 Python 3.11**（PSF）、**stm32g4xx_128.bin**（ST 官方 Flash 算法，仅用于 STM32 器件烧录）、**CodeMirror 5**（MIT）、**usb-serial-for-android**（LGPL-2.1）、**Apache Commons Compress**（Apache-2.0）、**XZ for Java**（Public Domain）。
- 代码中参考了公开开源实现（如 esptool、pyOCD、Emirfs/mobile-stm32-programmer 等）的协议流程，均按其各自许可使用。

> 商标声明：Arduino、ESP8266、ESP32、STMicroelectronics、蓝桥杯 / CT117E-M4 归各自权利人所有，此处仅作兼容性说明。本项目为个人学习/验证性质的工程，非官方产品。