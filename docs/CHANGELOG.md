# 版本记录与已知问题

## 版本里程碑

| 版本 | 主要内容 |
|---|---|
| 1.0.0 | 首个版本：纯 Java AVR 编译器 PocketC + 纯 Java 烧录器（STK500v1 / AVR109 / ESP ROM）+ WebView 编辑器 |
| 2.0.x | 路线 B：proot + Ubuntu 22.04 arm64 + arduino-cli 1.6.1 + STM32 核心 2.12.0 + GCC 14.2.1；底部弹层 UI；编译信息；CT117E-M4（STM32G431RBT6）支持 |
| 2.1.0 | 自动识别开发板；编译/烧录前自检并入识别流程 |
| 3.0.0–3.0.8 | 编译统计（Flash/RAM、CPU/内存峰值、阶段耗时）；输出面板拖拽调高；`--jobs 3`；固定 `--build-path` 增量编译；修复 `DAP_Connect` 响应解析；崩溃记录 `crash.log` |
| 3.0.9–3.2.1 | SWD 调试期：HID 常驻读线程、connect-under-reset、SWD 时钟下调、SRAM 算法自测与批量写校准（本板 readSkew 0 / writeBatch 8） |
| 3.2.2 | 反汇编 `stm32g4xx_128.bin` 修正 `STATIC_BASE`（0x20006F54 → 0x20006F50），实现首次真机端到端烧录（擦除→编程→校验→复位） |
| 3.2.3 | LOCKUP 修复（复位保持期间置 `VC_CORERESET` 并确认 `S_HALT=1` 后再释放，结束用 `releaseDebug()` + `SYSRESETREQ`，LOCKUP 诊断与自动重试）；直供电场景验证可正常运行 |
| 3.3.x | 文件夹草图（多 `.ino` 整文件夹合并编译）；免选板自动识别与检测流程完善（不兼容只提示不擦写）；界面与输出面板调整 |
| 4.0.0 | 单 APK 内置三大系列工具包并按板型路由（`series/`）：`ct117e`（G431 专用 FLM）、`stm32`（CMSIS-DAP 自动识别，寄存器级通用烧录 F0/F1/F3/F4/G0/G4/L0/L1）、`esp32`（arduino-esp32 3.3.13 + 串口 ROM Bootloader 多镜像烧录）；移除旧 AVR 编译器/烧录器 |
| 4.0.1 | 修复 `importFile` JS 桥接参数异常 |
| 4.0.2 | 烧录提速：ESP32 尝试 921600 bps；SWD 时钟 1MHz→4MHz 提速；批量读回校验；等待位优化 |
| 4.0.3 | 新增「图片转代码 · LCD 显示」（160×120 RGB565，放大 2 倍铺满） |
| 4.0.4 | 修复 SWD 批量写数组越界（`SwdTarget.calibrate` 测试缓冲扩到 12 字 + `rawWrite` 双重限长） |
| 4.0.5 | 抽屉底部按钮改上下满宽布局 |
| 4.0.6 | 晶振识别（SWD 实测 HSERDY）+ 切换晶振：识别前按钮灰色；7 档时钟预设；选中自动生成文件夹草图（`clock_config.ino` + 主文件），外部晶振失败自动回退 HSI |
| 4.1.0 | 中英文双语：`I18n.t()` 运行时翻译 + 612 条 `EnCatalog` + 前端 `L10n`/`EN_TEXT` 148 条；抽屉底部语言切换按钮，切换后自动重启；`image_sketch_en.tpl` 英文模板 |
| 4.1.1 | 修复 `arduino-cli.yaml` 写入空 `network.proxy` 导致所有索引/下载报 `proxyconnect tcp: dial tcp :0: connect: connection refused` 的问题，并自动重写旧配置 |
| 4.1.2 | 预置最小 `package_index.json` / `library_index.json` 占位，跳过被 DNS 劫持的 `downloads.arduino.cc` 官方索引仍可继续；ESP32 附加索引成功时不再因官方索引失败中断 |
| 4.1.3 | APK 内置完整 ESP32 离线环境：arduino-esp32 3.3.13、arm64 `esp-x32` / `esp-rv32`、`esptool 5.3.1`、`mklittlefs` / `mkspiffs` / `openocd` / `dfu-util`、ESP32/S2/S3/C3/C6 预编译库与便携 Python 3.11；首次编译本地解压 2.4 GB、不再联网下载；自动清理失败残留；预检空闲空间要求调整到约 3.5 GB |

## 新增示例（`firmware/`）

| 文件 | 内容 | 验证 |
|---|---|---|
| `led_blink.ino` | 寄存器级：上电全亮 0.8s → 300ms 闪烁；按住 B1 常亮 | 真机验证 |
| `lcd_cpu_info.ino` | 8080 并口 + 自动识别 uC8230/ILI9325 + 16×24 字库，显示 CPU/芯片信息 | LCD 文字在真机确认 |
| `clock_hse_170m.ino` | 外部 24MHz HSE → PLL → 170MHz 的 `SystemClock_Config()` 覆盖示例（失败回退 HSI） | 语法检查通过；运行效果对应「晶振切换」未真机验证项 |

## 已知问题 / 未真机验证项

1. 晶振识别（HSERDY 实测）与各频档（170/80/48/24/16 MHz）的实际运行尚未真机验证。
2. 4.1.0 语言切换后的进程自动重启在部分 ROM 上可能被拦截；英文界面排版未全面验证。
3. ESP32 系列编译与 921600 烧录、STM32 通用系列烧录均未在真实板卡上验证（协议单测通过）。
4. 无在线库管理器：第三方库需以 `.h/.cpp` 放入文件夹草图。
5. 仅支持 CMSIS-DAP 调试器；不支持 ST-Link / DFU / RDP 解锁；STM32F7 只识别不烧录。
6. 远程环境包当前托管于 CDN 短链（`ProotCompiler.ROOTFS_URL` / `ARDUINO15_URL` / `PYTHON_URL`），长期开源建议自行转存并替换。

## 提交 Issue 时请附上

- 手机型号、Android 版本、PocketMCU 版本
- 开发板系列/型号（SWD 芯片型号或 ESP32 型号）
- 输出面板完整日志、必要的 `crash.log`
- 能否稳定复现、复现步骤