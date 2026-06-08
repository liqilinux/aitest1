# GD32L233R-EVAL 引脚接线表

## 项目开发基准
- 芯片型号：GD32L233
- 开发库：GD32 标准固件库（C 语言）
- 代码风格：`.c` / `.h` 分离，驱动函数规范注释；优先使用中断和状态机，避免阻塞式 `while(1)` 死循环。

## 主要硬件引脚映射

| 功能 | 板载信号 / 接口 | MCU 引脚 | 说明 |
|---|---|---|---|
| SWD 调试 | SWDIO | PA13 | JTMS/SWDIO |
|  | SWCLK | PA14 | JTCK/SWCLK |
|  | RESET | NRST | 复位信号 |
| USB Mini-B | D- | PA11 | USB0_DM |
|  | D+ | PA12 | USB0_DP |
|  | VBUS | +5V | USB 供电 |
|  | ID | USB_ID | USB ID 检测 |
|  | GND / Shell | GND | USB 地 |
| Boot 引导 | BOOT0 | PD2 | 板载 BOOT0 |
|  | BOOT1 | PB2 | 板载 BOOT1 |
| 串口 UART1 | USART1_TX | PA2 | USB 转串口 / 调试 TX |
|  | USART1_RX | PA3 | USB 转串口 / 调试 RX |
| I2C 总线 | I2C1_SCL | PB10 | 板载 I2C 时钟 |
|  | I2C1_SDA | PB11 | 板载 I2C 数据 |
| 高速晶振 | HXTAL IN | PD0 | OSC_IN |
|  | HXTAL OUT | PD1 | OSC_OUT |
| 低速晶振 | LXTAL IN | PC14 | OSC32_IN |
|  | LXTAL OUT | PC15 | OSC32_OUT |
| 板载指示灯 | LED1 | PA9 | 板载 LED1 |
|  | LED2 | PB14 | 板载 LED2 |
| 电源 | 3.3V | +3V3 | 主电源 |
| 接地 | GND | GND | 地 |

## 板载外设与 SLCD 映射

### SLCD
- COM0 = PA8
- COM1 = PA9
- COM2 = PA10
- COM3 = PB9
- SEG6 = PB1
- SEG12 = PB12
- SEG13 = PB13
- SEG14 = PB14
- SEG15 = PB15
- SEG16 = PB8
- SEG18 = PC0
- SEG19 = PC1
- SEG20 = PC2
- SEG21 = PC3
- SEG22 = PC4
- SEG23 = PC5

### 其他主要外设
- ADC: PA1 = ADC_IN1
- DAC: PA4 = DAC_OUT
- CMP: PA1 = CMP0_IP
- SPI / QSPI: PD2 = SPI0_CS；PB3 = SPI0_SCK；PB4 = SPI0_MISO；PB5 = SPI0_MOSI；PB6 = SPI0_IO2；PB7 = SPI0_IO3
- I2S: PC12 = I2S1_SD；PC10 = I2S1_CK；PA15 = I2S1_WS；PC6 = I2S1_MCK
- USB: PA11 = USB_DM；PA12 = USB_DP
- USART1: PA2 = USART1_TX；PA3 = USART1_RX
- I2C1: PB10 = I2C1_SCL；PB11 = I2C1_SDA

## 备注
- 上述映射基于 `Doc/Schematic/GD32L233R-EVAL_Rev1.1.pdf` 和 `Doc/User Guide/GD32L233R-EVAL_User_Guide_Rev1.2.pdf` 的硬件信息。
- 评估板拥有 SLCD、QSPI Flash、I2C EEPROM、USBD Keyboard / Virtual COM、Button Key、LED、USB、USART 转 USB 等外设资源。
- 由于评估板原理图包含多个复用信号，请在开发时优先参考实际板载连线与芯片手册。
- 如果需要，我可以继续生成更详细的 `GPIO` 复用与外设接口表，或输出 `SLCD` 片选与显示段信号的接线图。
