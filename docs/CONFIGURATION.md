# PocketMCU 配置参考

版本：**4.1.3**（versionCode 50）· applicationId `com.pocketmcu`
本文列出：硬件清单、开发板引脚、手机要求、编译工具链、烧录参数、晶振预设、构建环境、文件清单与第三方许可。

---

## 1. 硬件清单

### 1.1 必需

| # | 物品 | 规格 / 说明 |
|---|---|---|
| 1 | 开发板 | 国信长天 **CT117E-M4**（MCU **STM32G431RBT6**，LQFP64，Cortex-M4F 170 MHz，128 KB Flash / 32 KB SRAM，24 MHz HSE 无源晶振；板载 CMSIS-DAP/DAPLink 调试器；2.4 寸 240×320 TFT LCD；8 颗 LED；4 个按键；USB-UART） |
| 2 | 手机 | Android **8.0+ (API 26+)**，支持 **USB Host / OTG**；建议 4 核以上；STM32 编译预留 ≥ 900 MB，ESP32 首次预留 ≥ 3.5 GB |
| 3 | 数据线 | Type-C **数据线**（仅充电线无效）；Micro-USB 手机需 OTG 转接头 |
| 4 | 跳线帽 | 板载 **J6 / J7 / J8**（SWCLK / NRST / SWDIO 接调试器），缺任一调试器不可用 |

### 1.2 可选

| 物品 | 用途 |
|---|---|
| USB 直供电线（板子 USB DEVICE 口） | 仅供电；**切换前先拔 J7（最好 J6/J8 一并拔）**，否则未上电的 DAPLink 会把 NRST 拉低，MCU 一直复位 |
| PC | 仅用于看日志/参考资料，不参与手机端流程 |

### 1.3 两个 Type-C 口区分

| 口 | 丝印 | 连接到 | 用途 |
|---|---|---|---|
| 烧录口（CN2） | DAPLink 一侧 | 板载 CMSIS-DAP（USB VID `0xC251` / PID `0xF001`，复合设备：MI_00 = CDC 虚拟串口，MI_02 = HID 调试） | **手机接这里**：供电 + 烧录 + 调试 + 虚拟串口 |
| USB DEVICE | `USB DEVICE` | STM32 PA11/PA12（经 J13/J14） | 直供电 / STM32 原生 USB |

### 1.4 跳线帽

| 位号 | 功能 | 备注 |
|---|---|---|
| J6 | 调试器 / SWCLK (PA14) | 拔掉后调试器不可用 |
| J7 | 调试器 / NRST | 拔掉后调试器不可用；**切直供电前必须拔掉** |
| J8 | 调试器 / SWDIO (PA13) | 拔掉后调试器不可用 |
| J13 / J14 | USB D+ (PA12) / D− (PA11) | 供 USB DEVICE 口 |

---

## 2. CT117E-M4 引脚表

| 外设 | 引脚 | 电平 / 说明 |
|---|---|---|
| LED LD1–LD8 | **PC8–PC15** | 低电平点亮；经 **SN74HC573** 锁存，LE = **PD2**（先摆数据，PD2 高低脉冲锁存） |
| 按键 B1–B4 | **PB0 / PB1 / PB2 / PA0** | 按下为低（开上拉） |
| LCD 数据 D0–D15 | **PC0–PC15** | 8080 16 位并口；PC8–15 与 LED 共用，**驱动 LCD 时保持 PD2=0** |
| LCD 片选 CS# | **PB9** | 低有效 |
| LCD RS | **PB8** | 0 = 命令，1 = 数据 |
| LCD 写 WR# | **PB5** | 低有效 |
| LCD 读 RD | **PA8** | 低有效 |
| LCD 复位 RST | 板载复位 | 不占 GPIO |
| LCD 控制器 | uC8230 / ILI9325 兼容 | 240×320 RGB565；示例先读 ID（寄存器 0x00）：`0x8230` → 8230 序列，否则 932X |
| USART1（板载 USB-UART） | TX = **PA9**，RX = **PA10** | `HardwareSerial SerialU1(PA10, PA9);` |
| SWD | SWDIO = **PA13**，SWCLK = **PA14**，NRST | 经 J6/J7/J8 接板载 DAPLink |
| 原生 USB | D− = **PA11**，D+ = **PA12** | 经 J13/J14 接 USB DEVICE 口 |

---

## 3. 手机要求与权限

| 项 | 值 |
|---|---|
| 最低系统 | Android 8.0（minSdk 26） |
| targetSdk | 28（有意：Android 10+ 的 W^X 限制禁止执行应用私有目录里的文件，而 proot 需要运行 rootfs 内工具） |
| 权限 | `INTERNET`、`ACCESS_NETWORK_STATE`、`WAKE_LOCK`；`uses-feature android.hardware.usb.host`（非必需） |
| 支持的板型 | 蓝桥杯 CT117E-M4（STM32G431RBT6）；STM32 系列（CMSIS-DAP 自动识别 F0/F1/F3/F4/G0/G4/L0/L1，F7 只识别）；ESP32 系列：ESP32 / ESP32-S2 / ESP32-S3 / ESP32-C3 / ESP32-C6 |
| 首次下载（STM32） | rootfs ≈ 34 MB + arduino15 ≈ 79 MB（解压后约 600 MB） |
| ESP32 环境（4.1.3） | 安装包内置离线环境：arduino-esp32 3.3.13 + arm64 工具链 + 5 款芯片预编译库 + 便携 Python 3.11；首次编译仅本地解压约 2.4 GB，无需联网下载（APK 约 523 MB） |

---

## 4. 编译管线（proot + arduino-cli）

| 组件 | 版本 / 说明 |
|---|---|
| 用户态 | **Ubuntu 22.04 arm64** base（rootfs，proot 内运行） |
| proot | 随 APK 附在 `assets/proot/`（proot、proot_loader、libtalloc.so.2、libandroid-shmem.so） |
| arduino-cli | **1.6.1**（aarch64 静态，`/usr/local/bin/arduino-cli`） |
| STM32 核心 | **STMicroelectronics:stm32 2.12.0**；交叉编译器 **xpack arm-none-eabi-gcc 14.2.1-1.1**（aarch64） |
| CT117E-M4 FQBN | `STMicroelectronics:stm32:Nucleo_64:pnum=NUCLEO_G431RB` |
| STM32 系列 FQBN | 按 SWD 读到的芯片由 `Stm32Catalog` 选（如 `GenF1:pnum=BLUEPILL_F103CB` 等） |
| ESP32 核心 | **esp32:esp32 3.3.13**，索引 `https://espressif.github.io/arduino-esp32/package_esp32_index.json`，4.1.3 起随安装包离线内置 |
| 便携 Python | 3.11.18（python-build-standalone，aarch64，约 29 MB）解压到 `/root/py3`，供 ESP32 构建脚本 `gen_esp32part.py` 使用 |
| 并行度 | `--jobs 3`（`ProotCompiler.COMPILE_JOBS = 3`） |
| 增量构建 | `--build-path /root/build/<草图名>` 持久化；`.pmcu_stamp` 记录 FQBN + 核心版本 + GCC 版本，变化时清空该目录 |
| 输出 | `--output-dir /buildout` → `<草图>.bin/.hex`（ESP32 另有多镜像与 `flash_args`） |
| 远程包地址 | `ProotCompiler.ROOTFS_URL`、`ARDUINO15_URL`、`PYTHON_URL`（当前为 CDN 短链，长期开源请自行转存替换） |
| 运行时目录 | `filesDir/`：`proot/`、`rootfs/`、`home/`（proot 内 `/root`，含 `.arduino15`、`py3/`）、`tmp/`、`dl/`、`out/`、`sketches/`、`build/` |

---

## 5. 烧录参数

### 5.1 CMSIS-DAP v1（HID，64 字节报告）

| 项 | 值 |
|---|---|
| 接口 | HID（usage_page 0xFF00），64 字节报告；写：`SET_REPORT(0x21,0x09,0x0200)`（回退 bulk OUT）；读：常驻 `UsbRequest` 中断 IN 线程（回退 `GET_REPORT`） |
| 命令码 | `DAP_Info 0x00` · `DAP_Connect 0x02` · `DAP_Disconnect 0x03` · `DAP_TransferConfigure 0x04` · `DAP_Transfer 0x05` · `DAP_ResetTarget 0x0A` · `DAP_SWJ_Pins 0x10` · `DAP_SWJ_Clock 0x11` · `DAP_SWJ_Sequence 0x12` |
| NRST | `DAP_SWJ_Pins` bit7（0x80） |
| 时钟 | 连接阶段 1 MHz；进入内核后 `boostClock()` 尝试 4 MHz（失败退 2 MHz，再退回 1 MHz） |

### 5.2 SWD 建链顺序（connect-under-reset）

1. `DAP_Connect(SWD)` → `SWJ_Clock(1 MHz)` → `TransferConfigure(4, 800, 20)`
2. NRST 拉低 → SWJ 序列（51×0xFF、16 位 `0x9EE7`、51×0xFF、8×0x00）→ 读 DPIDR（`0x2BA01477`）→ `ABORT=0x1E` → `CTRL/STAT` → 读 AP IDR（`0x24770011`）→ 写 CSW
3. 复位仍保持时写 `DHCSR=0xA05F0003`、`DEMCR=0x1`（`VC_CORERESET`）
4. 释放 NRST → 等 150 ms → 确认 `S_HALT=1, S_LOCKUP=0` → 清 `DEMCR=0`、`DFSR=0x1F`、`DHCSR=0xA05F0003`
5. 读 `CPUID`，必要时再次复位 + 100 kHz 重连重试

### 5.3 SRAM 校准（每次烧录前）

| 项 | 本板实测 | 说明 |
|---|---|---|
| `readSkew` | **0** | 0 = 立即返回；1 = posted（丢弃首读，用 RDBUFF 尾读） |
| `writeBatch` | **8** | 每批 32 位字数；`calibrate` 测试缓冲按最大 12 字分配并双重限长（4.0.4 修复越界） |
| 流程 | `SwdTarget.calibrate(scratch)` | 写 4 种模式读回判 skew；批量 12→8→4→1 逐档尝试 |

### 5.4 CT117E-M4 专用烧录（G431Flasher，FLM 算法）

| 项 | 值 |
|---|---|
| 算法 | `assets/flm/stm32g4xx_128.bin`（ST 官方 STM32G4 128 KB Flash 算法） |
| 算法加载地址 | `ALGO_LOAD = 0x20006D54` |
| 算法栈顶 / 静态区 | `STACK_TOP = 0x20005D50`；`STATIC_BASE = 0x20006F50` |
| 流程 | 读 ID（`DBGMCU_IDCODE` 0xE0042000）/ Flash 容量 → 下载算法到 SRAM → 置 R9/SP 调 Init → 擦除扇区 → 编程 → 读回校验（批量读回，失败逐字重写）→ `releaseDebug()` + `SYSRESETREQ` 复位运行 |
| 芯片检测 | 仅 G431（DEV_ID 0x469）允许烧录；不兼容只提示不擦写 |
| 晶振实测（4.0.6） | 读 `RCC_CR(0x40021000)` → 写 `(orig｜1<<16)&~(1<<18)`（HSEON=1, HSEBYP=0）→ 轮询 HSERDY(bit17) ≤ 80 次（约 160 ms）→ 写回原值；同时读 `RCC_CFGR.SWS` / `RCC_PLLCFGR` 报告当前固件时钟源。结果字段 `hseTested / hseOk / hseMs` |

### 5.5 STM32 通用烧录（Stm32Flasher）

- 寄存器级直接操作 Flash（不依赖 FLM）：覆盖 **F0 / F1 / F3 / F4 / G0 / G4 / L0 / L1**；**F7 只识别不烧录**。
- 芯片目录 `Stm32Catalog`：按 `DBGMCU_IDCODE` DEV_ID 映射型号、Flash 大小寄存器地址、页面大小、STM32duino FQBN（部分型号仅识别无 FQBN，可烧 .bin）。

### 5.6 ESP32 系列（Esp32Flasher，esptool 协议）

| 项 | 值 |
|---|---|
| 适配型号 | ESP32 / ESP32-S2 / ESP32-S3 / ESP32-C3 / ESP32-C6 |
| 复位 | DTR/RTS 组合（经典开发板）或 USB-Serial/JTAG 序列（VID 0x303A） |
| 同步 | `SYNC(0x08)` + 0x55 引导帧 |
| 认芯片 | 读 `0x40001000` magic（ESP32/S2）；`GET_SECURITY_INFO(0x14)` chip_id（S3/C3/C6） |
| 烧录 | `FLASH_BEGIN(0x02)` → `FLASH_DATA(0x03)`（0x400 字节/块，XOR 0xEF 校验）→ `SPI_FLASH_MD5(0x13)` → `FLASH_END(0x04)` |
| 提速 | 烧录前 `CHANGE_BAUDRATE(0x0F)` 尝试 921600 bps 并回读校验；失败保持 115200 |
| 多镜像 | 按 arduino-esp32 生成的 `flash_args` 偏移依次写入 bootloader / partitions / boot_app0 / app |

---

## 6. 晶振时钟预设（`clock/ClockPresets.java`）

STM32G4 PLL 约束：PLL 输入（源 / PLLM）2.66–16 MHz；VCO（输入 × PLLN）96–344 MHz；主频 = VCO / PLLR ≤ 170 MHz。

| key | 主频 | 时钟源 | 文件夹名 | PLLM / PLLN / PLLR / PLLP | Flash 等待周期 | 电压档 |
|---|---|---|---|---|---|---|
| `hsi_170` | 170 MHz | HSI16 | `clk_hsi_170m` | 4 / 85 / 2 / 4 | 8 | SCALE1_BOOST |
| `hse_170` | 170 MHz | HSE 24 MHz | `clk_hse_170m` | 6 / 85 / 2 / 4 | 8 | SCALE1_BOOST |
| `hsi_80` | 80 MHz | HSI16 | `clk_hsi_80m` | 4 / 40 / 2 / 2 | 4 | SCALE1 |
| `hse_80` | 80 MHz | HSE 24 MHz | `clk_hse_80m` | 6 / 40 / 2 / 2 | 4 | SCALE1 |
| `hse_48` | 48 MHz | HSE 24 MHz | `clk_hse_48m` | 6 / 24 / 2 / 2 | 2 | SCALE1 |
| `hse_24` | 24 MHz | HSE 直出 | `clk_hse_24m` | — | 0 | SCALE1 |
| `hsi_16` | 16 MHz | HSI16 直出 | `clk_hsi_16m` | — | 0 | SCALE1 |

- 生成的文件：`<folder>/<folder>.ino`（占位 `setup()/loop()` 主文件）+ `<folder>/clock_config.ino`（`extern "C" void SystemClock_Config(void)`，含 `g_clockIsHse` 标记，HSE 失败自动回退 HSI）。
- 文件夹已存在时不覆盖用户内容，只补缺失文件。
- 前端逻辑：未识别过板子时「晶振」按钮 `disabled` 灰色；只有 HSE 档需要本次识别实测 `hseOk=true` 才可选。

---

## 7. 国际化（4.1.0）

| 项 | 说明 |
|---|---|
| Java 侧 | `com.pocketmcu.i18n.I18n`：`public static volatile boolean EN`；`I18n.t("中文")` 在 `EN=true` 时查 `EnCatalog`（612 条 `HashMap`），未命中返回原文 |
| 启动顺序 | `MainActivity.onCreate` 第一行读 `SharedPreferences("pocketmcu").getBoolean("lang_en", false)` 赋 `I18n.EN`，保证 `BoardTarget` 等枚举/静态标签按新语言初始化 |
| 切换 | 抽屉底部 `#btnLang` → 写 `localStorage["pocketmcu.lang"]` → JS 桥 `setLanguage("en"/"zh")` → Java 写 `lang_en` 并延迟 700 ms 重启 Activity、随后结束旧进程 |
| 前端 | `app.js` 顶部 `LANG`、`EN_TEXT`（148 条）、`L10n()`；`index.html` 静态元素带 `data-en` / `data-en-ph`，`localizeHtml()` 在 `boot()` 应用 |
| 模板 | 图片转代码中文用 `image_sketch.tpl`，英文用 `image_sketch_en.tpl` |

---

## 8. App 构建环境

| 项 | 值 |
|---|---|
| 语言 / 构建 | Java 11 源码兼容；AGP **7.4.2**；Gradle **7.6.4** |
| JDK / SDK | JDK 17；compileSdk 33；buildToolsVersion 33.0.2；minSdk 26；targetSdk 28 |
| 依赖 | `com.github.mik3y:usb-serial-for-android:3.8.1`、`org.apache.commons:commons-compress:1.21`、`org.tukaani:xz:1.9`；测试 `junit:junit:4.13.2` |
| 仓库 | `google()`、`mavenCentral()`、`jitpack.io`（usb-serial-for-android） |
| 签名 | `app/build.gradle` 通过环境变量 `POCKETMCU_KEYSTORE / POCKETMCU_KEYSTORE_PASSWORD / POCKETMCU_KEY_ALIAS / POCKETMCU_KEY_PASSWORD`（或同名 Gradle 属性）读取；未提供时 release 退化为 debug 签名 |
| 单元测试 | 22 项：`ClockPresetsTest`(4)、`Esp32FlasherTest`(8)、`IntelHexTest`(1)、`SeriesToolsTest`(4)、`Stm32CatalogTest`(5)（另有 `FakeTransport` 辅助） |

---

## 9. 仓库文件清单

```
README.md / README.en.md
LICENSE
.gitignore
docs/USAGE.md · CONFIGURATION.md · CHANGELOG.md
firmware/README.md · led_blink.ino · lcd_cpu_info.ino · clock_hse_170m.ino
PocketMCU/
  build.gradle · settings.gradle · gradle.properties
  app/build.gradle · app/src/main/AndroidManifest.xml
  app/src/main/java/com/pocketmcu/
    MainActivity.java
    series/{SeriesTool,SeriesTools}.java, series/{ct117e,stm32,esp32}/*.java
    swd/{CmsisDap,SwdTarget,G431Flasher,Stm32Flasher,Stm32Catalog}.java
    flash/{BoardTarget,Esp32Flasher,Io,Transport,BaudChangeable,Resettable,FlashException}.java
    toolchain/{ProotCompiler,ResourceMonitor}.java
    diag/{BoardDetector,Preflight}.java
    clock/ClockPresets.java
    compiler/{IntelHex,CompileException}.java
    usb/UsbSerialTransport.java
    i18n/{I18n,EnCatalog}.java
  app/src/main/assets/www/{index.html,style.css,app.js,lib/CodeMirror}
  app/src/main/assets/proot/{proot,proot_loader,libtalloc.so.2,libandroid-shmem.so}
  app/src/main/assets/flm/stm32g4xx_128.bin
  app/src/main/assets/{image_sketch.tpl,image_sketch_en.tpl}
  app/src/main/res/...
  app/src/test/java/com/pocketmcu/...
```

---

## 10. 第三方组件与许可

| 组件 | 位置 / 获取方式 | 许可 |
|---|---|---|
| proot | `assets/proot/` | GPL-2.0 |
| Ubuntu 22.04 arm64 rootfs | 运行时下载 | 各软件包各自许可 |
| arduino-cli 1.6.1 | rootfs 内 | GPL-3.0 |
| STM32 Arduino 核心 2.12.0 | 运行时下载（arduino15 包） | LGPL-2.1 等 |
| xpack arm-none-eabi-gcc 14.2.1 | 运行时下载（arduino15 包） | GPL-3.0 等 |
| espressif arduino-esp32 3.3.13 及工具链 | 运行时设备内安装 | LGPL-2.1 / GPL 等 |
| 便携 Python 3.11 | 运行时下载 | PSF License |
| `stm32g4xx_128.bin` | `assets/flm/` | STMicroelectronics 许可，仅用于 STM32 烧录 |
| CodeMirror 5 | `assets/www/lib/` | MIT |
| usb-serial-for-android | Gradle 依赖 | LGPL-2.1 |
| Apache Commons Compress / XZ for Java | Gradle 依赖 | Apache-2.0 / Public Domain |

---

## 11. 发布前自查清单

- [ ] 仓库中无 `*.jks`、`key.properties`、`local.properties`、`*.apk`、`.gradle/`、`build/`
- [ ] `app/build.gradle` 里没有硬编码签名密码（已改为环境变量读取）
- [ ] `versionCode / versionName` 与 `MainActivity.VERSION_TEXT`、前端欢迎语三处一致（当前 50 / 4.1.3）
- [ ] 远程环境包 URL 稳定可用（或已换成自己的镜像）
- [ ] 已决定 License 与是否添加 Issue 模板 / 仓库简介 / Release 附件
- [ ] 推送后检查 GitHub 默认分支不包含个人构建产物与历史大文件