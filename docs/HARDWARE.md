# Hardware, Clock Tree & Pinout Reference

Complete hardware specification derived directly from `Core/Src/main.c`, `Core/Src/stm32f4xx_hal_msp.c`, and `BSP/Inc/bsp_lcd.h`.

---

## Bill of Materials

- **STM32 Nucleo-F410RB** (`STM32F410RBTx`, ARM Cortex-M4, integrated ST-LINK/V2-1)
- **ILI9488 3.5" TFT LCD** (`320×480`, 4-wire SPI interface)
- **BMP280** Barometric Pressure & Temperature Sensor (`I2C`, address `0x76`)
- **DHT11** Digital Temperature & Humidity Sensor (single-wire bus)
- **MQ135** Air Quality / Gas Sensor Module (analog output with onboard `10 kΩ` load resistor)
- Breadboard, jumper wires, USB cable

---

## Clock Tree Configuration (`SystemClock_Config`)

| Clock / Bus | Frequency / Setting | Source |
| --- | --- | --- |
| `HSI` | `16 MHz` | Internal RC oscillator |
| `LSI` | `~32 kHz` | Internal low-speed oscillator (feeds `RTC`) |
| `PLL` | `PLLM=16, PLLN=336, PLLP=4, PLLQ=4, PLLR=2` | `16 / 16 × 336 / 4 = 84 MHz` |
| `SYSCLK` / `HCLK` | `84 MHz` | `PLLCLK` (`AHB / 1`, Flash latency `2 WS`) |
| `APB1` (`PCLK1`) | `42 MHz` | `HCLK / 2` |
| `APB2` (`PCLK2`) | `84 MHz` | `HCLK / 1` |
| `TIM11` | `1 MHz` (`1 µs/tick`) | Prescaler `84 - 1`, period `65535` |
| `TIM6` | HAL `uwTick` (`1 ms`) | Dedicated HAL timebase (avoids `SysTick` conflict with FreeRTOS) |

---

## Complete Pinout Map

### 1. ILI9488 TFT LCD (`SPI1`)
| LCD Pin | STM32 Pin | Mode | Notes |
| --- | :---: | --- | --- |
| `SCK` | `PA5` | `AF5_SPI1` | Push-pull, Very High Speed |
| `MISO` | `PA6` | `AF5_SPI1` | Push-pull, Very High Speed |
| `MOSI` | `PA7` | `AF5_SPI1` | Push-pull, Very High Speed |
| `D/C` | `PA4` | Output PP | `0` = command, `1` = data |
| `CS` | `PA9` | Output PP | Manual chip-select (`BSP_LCD_CS_MANAGE = MANUAL`) |
| `RESET` | `PA10` | Output PP | Active-low hardware reset |

**SPI1 Settings:** Master, 2-line full duplex, 8-bit, CPOL=Low, CPHA=1Edge (Mode 0), MSB first, `SPI_BAUDRATEPRESCALER_8`, Software NSS.

### 2. BMP280 Pressure Sensor (`I2C2`)
| BMP280 Pin | STM32 Pin | Mode | Notes |
| --- | :---: | --- | --- |
| `SCL` | `PB10` | `AF4_I2C2` Open-Drain | `100 kHz` standard mode |
| `SDA` | `PB11` | `AF4_I2C2` Open-Drain | 7-bit address `0x76` (`0x76 << 1` in HAL) |

> Ensure external pull-up resistors are present on `SCL`/`SDA` (typically integrated on BMP280 breakout boards).

### 3. DHT11 Sensor (`GPIO`)
| DHT11 Pin | STM32 Pin | Mode | Notes |
| --- | :---: | --- | --- |
| `DATA` | `PA8` | Output PP ↔ Input | Dynamically toggled during start pulse & 40-bit read; `GPIO_PULLUP` set in `MX_GPIO_Init` |

### 4. MQ135 Gas Sensor (`ADC1`)
| MQ135 Pin | STM32 Pin | Mode | Notes |
| --- | :---: | --- | --- |
| `AOUT` | `PA0` | Analog (`ADC1_IN0`) | 12-bit single-conversion software-triggered, `PCLK/4`, `3 cycles` sampling |

### 5. Debug & Serial (`USART2` + `SWD`)
| Function | STM32 Pin | Notes |
| --- | :---: | --- |
| `USART2_TX` | `PA2` | `AF7`, `115200 8N1` (ST-LINK Virtual COM Port) |
| `USART2_RX` | `PA3` | `AF7`, `115200 8N1` |
| `SWDIO / SWCLK / SWO` | `PA13 / PA14 / PB3` | Debug / flashing interface |
