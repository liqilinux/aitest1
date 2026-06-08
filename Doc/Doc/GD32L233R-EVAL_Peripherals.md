# GD32L233R-EVAL 板载外设引脚映射

## 目标
整理 `GD32L233R-EVAL` 评估板上主要外设的 MCU 引脚映射，重点关注 SLCD、QSPI、I2S、USART、I2C、ADC、DAC、CMP 等接口。

## 板载外设摘要
- SLCD 液晶显示：COM/SEG 线直接由 MCU GPIO 提供
- QSPI Flash：QSPI0 接口
- I2S 音频：I2S1 接口
- USB：Mini-USB 口用于供电和 USB 设备接口
- USART1：USB 转串口调试接口
- I2C1：EEPROM / 扩展 I2C
- ADC/DAC/CMP：模拟功能演示引脚

## 外设引脚映射

### SLCD
| 片选/段号 | 板载信号 | MCU 引脚 |
|---|---|---|
| COM0 | COM0 | PA8 |
| COM1 | COM1 | PA9 |
| COM2 | COM2 | PA10 |
| COM3 | COM3 | PB9 |
| SEG6 | SEG6 | PB1 |
| SEG12 | SEG12 | PB12 |
| SEG13 | SEG13 | PB13 |
| SEG14 | SEG14 | PB14 |
| SEG15 | SEG15 | PB15 |
| SEG16 | SEG16 | PB8 |
| SEG18 | SEG18 | PC0 |
| SEG19 | SEG19 | PC1 |
| SEG20 | SEG20 | PC2 |
| SEG21 | SEG21 | PC3 |
| SEG22 | SEG22 | PC4 |
| SEG23 | SEG23 | PC5 |

### QSPI / SPI
| 外设 | 板载信号 | MCU 引脚 | 说明 |
|---|---|---|---|
| QSPI0_CS | SPI0_CS | PD2 | 片选 |
| QSPI0_SCK | SPI0_SCK | PB3 | 时钟 |
| QSPI0_MISO | SPI0_MISO | PB4 | 主输入从输出 |
| QSPI0_MOSI | SPI0_MOSI | PB5 | 主输出从输入 |
| QSPI0_IO2 | SPI0_IO2 | PB6 | IO2 |
| QSPI0_IO3 | SPI0_IO3 | PB7 | IO3 |

### I2S 音频
| 信号 | 板载引脚 | MCU 引脚 |
|---|---|---|
| I2S1_SD | SD 数据 | PC12 |
| I2S1_CK | 时钟 | PC10 |
| I2S1_WS | 采样选择 | PA15 |
| I2S1_MCK | 主时钟 | PC6 |

### USART / USB 转串口
| 外设 | 板载信号 | MCU 引脚 |
|---|---|---|
| USART1_TX | USB 串口 TX | PA2 |
| USART1_RX | USB 串口 RX | PA3 |

### I2C
| 外设 | 板载信号 | MCU 引脚 |
|---|---|---|
| I2C1_SCL | I2C 时钟 | PB10 |
| I2C1_SDA | I2C 数据 | PB11 |

### 模拟外设
| 外设 | 板载信号 | MCU 引脚 |
|---|---|---|
| ADC | ADC_IN1 | PA1 |
| DAC | DAC_OUT | PA4 |
| CMP | CMP0_IP | PA1 |

### 其他关键信号
| 功能 | 板载信号 | MCU 引脚 |
|---|---|---|
| USB_DM | USB D- | PA11 |
| USB_DP | USB D+ | PA12 |
| USB VBUS | VBUS | +5V |
| USB GND | GND | GND |

## 评估板外设资源说明
- `SLCD`：用于板载字符/符号液晶显示，采用 4 COM × 多 SEG 线方式。
- `QSPI`：用于外部 QSPI Flash 存储，可作为程序或数据存储扩展。
- `I2S`：用于音频输出/播放，可与板载音频芯片或扩展接口连接。
- `USART1`：用于 USB 串口调试与主机通信。
- `I2C1`：用于板载 EEPROM 或外部 I2C 传感器等扩展设备。
- `ADC`、`DAC`、`CMP`：用于模拟信号采集与输出演示。

## 建议
- 开发时优先使用中断与状态机管理 `SLCD` 更新、`USART` 数据收发和 `I2C` 事务。
- `QSPI` 与 `I2S` 通常占用复用 GPIO，使用前应确认 MCU 的 AF 功能配置。
- 对于 `SLCD`，请按手册配置 LCD 控制器的 COM/SEG 映射和驱动模式。
