# 示例草图（CT117E-M4 / STM32G431RBT6）

把 `.ino` 完整内容粘贴进 PocketMCU 编辑器（或导入 / 放进文件夹草图），顶部开发板选择 **蓝桥杯 CT117E-M4（STM32G431RBT6）**，再「编译」→「烧录」。

## led_blink.ino —— 最小验证（LED + 按键）

- 纯寄存器操作（不依赖 STM32duino 引脚映射）：`RCC->AHB2ENR`、`GPIOC->BSRR`、`GPIOD->MODER`
- 上电：8 颗 LED 全亮 0.8 s
- 循环：全亮 300 ms → 全灭 300 ms
- 按住 B1（PB0，按下为低）：全亮不闪
- LED 经 SN74HC573 锁存：**LE = PD2**；先写 PC8–15，再给 PD2 一个高→低脉冲锁存（LD1–LD8 低电平点亮）

## lcd_cpu_info.ino —— LCD 显示 CPU/芯片信息 + LED 心跳

- 8080 16 位并口：D0–D15 = PC0–PC15，CS=PB9，RS=PB8，WR=PB5，RD=PA8，RST 接板载复位
- 读 LCD 寄存器 0 判控制器：`0x8230` → uC8230 初始化序列，否则 ILI9325（932X）序列
- 内置 16×24 点阵字库（ASCII 32–126，数组直接内嵌，无外部库）
- 启动先闪 LED 3 次（与 LCD 无关，用于确认 MCU 确实在跑），再初始化 LCD 显示芯片与时钟信息；全程 PD2=0 隔离 LED
- 已在真机 LCD 确认文字显示

## clock_hse_170m.ino —— 外部 24MHz 晶振 170MHz 时钟覆盖

- 背景：STM32duino 核心对 `NUCLEO_G431RB` 的默认 `SystemClock_Config()` 用内部 HSI16 → PLL → 170MHz，不开启外部晶振；该函数是 WEAK 的，草图里用 `extern "C"` 重写同名函数即可覆盖，无需改核心
- 时钟路径：HSE 24MHz / PLLM(6) = 4MHz → ×PLLN(85) = 340MHz → /PLLR(2) = 170MHz
- 外部晶振起振失败时自动回退 HSI16 默认方案
- 用法：把「时钟覆盖」整段粘到草图最前面即可；在 App 里也可以通过抽屉底部「晶振」切换自动生成带 `clock_config.ino` 的文件夹草图
- 状态：语法检查通过；实际运行效果属于「晶振切换」未真机验证项