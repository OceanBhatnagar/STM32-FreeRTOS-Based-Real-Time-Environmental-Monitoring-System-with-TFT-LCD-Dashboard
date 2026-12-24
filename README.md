<div align="center">

# STM32 FreeRTOS Real-Time Environmental Monitoring System

### Multi-Sensor Embedded Firmware with Custom BSP Drivers & Flicker-Free ILI9488 TFT LCD Dashboard

[![MCU](https://img.shields.io/badge/MCU-STM32F410RB%20(Cortex--M4)-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)](STM_FREERTOS_PROJECT.ioc)
[![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS%20V10.3.1%20(CMSIS--V2)-2E8B57?style=for-the-badge)](Core/Inc/FreeRTOSConfig.h)
[![Display](https://img.shields.io/badge/Display-ILI9488%20320x480%20SPI-DC143C?style=for-the-badge)](BSP/Inc/bsp_lcd.h)
[![Clock](https://img.shields.io/badge/SYSCLK-84%20MHz%20PLL-0076A8?style=for-the-badge)](Core/Src/main.c)
[![IDE](https://img.shields.io/badge/IDE-STM32CubeIDE%20%2F%20CubeMX-1F4E79?style=for-the-badge)](STM_FREERTOS_PROJECT.ioc)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

<br>

<img src="Project%20Photograph.jpeg" alt="STM32F410RB Nucleo running FreeRTOS with DHT11, BMP280, MQ135, and live ILI9488 TFT LCD Dashboard" width="760" style="border-radius: 10px;" />

<sub><em>Live hardware prototype — Nucleo-F410RB driving DHT11, BMP280, MQ135, internal RTC, and a 320×480 ILI9488 TFT LCD dashboard in real time.</em></sub>

<br>

[Overview](#-overview) · [Architecture](#-system-architecture) · [FreeRTOS Tasks](#-freertos-task-architecture) · [Hardware & Pinout](#-hardware--pinout) · [TFT Dashboard](#-tft-lcd-dashboard-ui) · [BSP Drivers](#-custom-bsp-drivers) · [Structure](#-repository-structure) · [Build Guide](#-build--flash-guide)

</div>

---

## 🌟 Overview

A deterministic, real-time embedded environmental monitoring station engineered on an **STM32F410RB Nucleo** microcontroller running **FreeRTOS V10.3.1 (CMSIS-RTOS V2)**. Five custom bare-metal/HAL Board Support Package (BSP) drivers acquire **temperature, humidity, barometric pressure, air quality (CO₂ ppm estimate), and live RTC timekeeping**, synchronizing updates through a **mutex-protected shared state (`gData`)** and rendering a **flicker-free ILI9488 TFT LCD dashboard** using change-detection partial updates.

### At-a-Glance Specifications

| Parameter | Specification |
| --- | --- |
| **Microcontroller** | STM32F410RBTx (ARM Cortex-M4, Nucleo-F410RB) |
| **System Clock** | `84 MHz` (`HSI 16 MHz → PLL: M=16, N=336, P=4`) |
| **RTOS Kernel** | FreeRTOS V10.3.1 (CMSIS-RTOS V2 wrapper, `heap_4` = `8 KB`, `1 kHz` tick) |
| **HAL Timebase** | `TIM6` (decoupled from `SysTick` for clean RTOS preemption) |
| **Precision Delay Timer** | `TIM11` (`84-1` prescaler → `1 µs` tick for DHT11 1-wire protocol) |
| **Sensors** | DHT11 (Temp/Humidity) · BMP280 (Pressure) · MQ135 (Air Quality) · Internal RTC |
| **Display** | ILI9488 `320×480` TFT LCD (`RGB666` over `SPI1`, custom dirty-update UI) |
| **Debug Console** | `USART2` (`115200 8N1` via ST-LINK VCP) |

---

## 🏗️ System Architecture

<p align="center">
  <img src="docs/images/architecture_roadmap.png" alt="System Architecture & Engineering Stack" width="100%" />
</p>


---

## ⚡ FreeRTOS Task Architecture

Every task runs independently under preemptive scheduling (`configUSE_PREEMPTION = 1`, `configTICK_RATE_HZ = 1000`). Shared readings reside in a single `SystemData_t gData` structure guarded by `dataMutex`.

| Task | Function | Priority | Stack Size | Period / Behavior | Shared Data Written / Read |
| --- | --- | :---: | :---: | --- | --- |
| `Task1` | `Task_DHT` | `BelowNormal` ⇄ **`Realtime`** | `1024 B` (`256×4`) | `2000 ms` | Writes `temp`, `humidity` *(temporarily boosts priority during bit-banged 1-wire read)* |
| `Task2` | `Task_BMP` | `Normal` | `512 B` (`128×4`) | `1000 ms` | Writes `pressure` (24-bit ADC + factory calibration compensation) |
| `Task3` | `Task_MQ135` | `BelowNormal` | `512 B` (`128×4`) | `1000 ms` + `10×50 ms` | Writes `ppm` (10-sample moving average to suppress ADC noise) |
| `Task4` | `Task_RTC` | `AboveNormal` | `984 B` (`246×4`) | `1000 ms` | Writes `hr`, `min`, `sec` (unlocks STM32 shadow registers safely) |
| `Task5` | `Task_LCD` | `Normal` | `2048 B` (`512×4`) | `100 ms` (~10 FPS) | Reads snapshot via `memcmp` change detection; animates status bar |
| `defaultTask` | `StartDefaultTask` | `Normal` | `1024 B` (`256×4`) | `1 ms` | CubeMX idle placeholder thread |


- Note on DHT: Boost priority -> osPriorityRealtime
- Task_DHT → Task_DHT — Bit-bang 40-bit read using TIM11 (1 µs)
- Note on DHT: Restore priority -> osPriorityBelowNormal
- Task_DHT → dataMutex (gData) — osMutexAcquire(osWaitForever)
- Task_DHT → dataMutex (gData) — Update gData.temp & gData.humidity
- Task_DHT → dataMutex (gData) — osMutexRelease()
- Task_LCD (10 Hz) → dataMutex (gData) — osMutexAcquire(20 ms timeout)
- dataMutex (gData) → Task_LCD (10 Hz) — localCopy = gData
- Task_LCD (10 Hz) → dataMutex (gData) — osMutexRelease()
- alt memcmp(localCopy, prevData) != 0
- Task_LCD (10 Hz) → ILI9488 SPI1 — Redraw changed text fields only (trailing-space clear)
- end
- Task_LCD (10 Hz) → ILI9488 SPI1 — Update animated cyan bar (y=290)



> 📖 See **[docs/FREERTOS_ARCHITECTURE.md](#reference-freertos-architecture)** for full `FreeRTOSConfig.h` parameters, heap allocation, and interrupt priority boundaries.

---

## 🔌 Hardware & Pinout

| Module | Signal / Bus | STM32 Pin | Configuration |
| --- | --- | :---: | --- |
| **ILI9488 TFT LCD** | `SPI1_SCK` | `PA5` | `AF5`, Very High Speed, Prescaler `8` |
| **ILI9488 TFT LCD** | `SPI1_MISO` | `PA6` | `AF5` |
| **ILI9488 TFT LCD** | `SPI1_MOSI` | `PA7` | `AF5` |
| **ILI9488 TFT LCD** | `D/C` (Data/Cmd) | `PA4` | GPIO Output Push-Pull |
| **ILI9488 TFT LCD** | `CSX` (Chip Select) | `PA9` | GPIO Output Push-Pull (Manual CS) |
| **ILI9488 TFT LCD** | `RESX` (Reset) | `PA10` | GPIO Output Push-Pull |
| **BMP280** | `I2C2_SCL` | `PB10` | `AF4`, Open-Drain, `100 kHz`, Addr `0x76` |
| **BMP280** | `I2C2_SDA` | `PB11` | `AF4`, Open-Drain, `100 kHz`, Addr `0x76` |
| **DHT11** | `DATA` (1-Wire) | `PA8` | Switched Output/Input with `PULLUP`, `TIM11` |
| **MQ135** | `AOUT` (Analog) | `PA0` | `ADC1_IN0`, 12-bit (`0–4095`), `10 kΩ` `RL` |
| **ST-LINK VCP** | `USART2_TX / RX` | `PA2 / PA3` | `AF7`, `115200 8N1` |
| **SWD Debug** | `TMS / TCK / SWO` | `PA13 / PA14 / PB3` | Serial Wire Debug |

> 📖 See **[docs/HARDWARE.md](#reference-hardware)** for full peripheral initialization parameters and wiring guidance.

---

## 🖥️ TFT LCD Dashboard UI

Designed for `320×480` portrait mode (`RGB666` color space) with static labels drawn **once** at boot, **trailing-space clearing** instead of full-rectangle erases (eliminating flicker), and **conditional air-quality alert coloring** (green `≤ 400 ppm`, red `> 400 ppm`):

```text
┌──────────────────────────────────┐
│          ENV MONITOR             │  ← Cyan (0x00FFFF), Font24
│ ──────────────────────────────   │  ← White separator (y=45)
│                                  │
│  Time :   00:10:43               │  ← Green (0x00FF00)
│                                  │
│  Press:   101325 Pa              │  ← White (0xFFFFFF)
│                                  │
│  Air  :   2726 ppm               │  ← Green ≤400 / Red >400 ppm
│                                  │
│  Temp :   31 C                   │  ← Yellow (0xFFFF00)
│                                  │
│  Hum  :   39 %                   │  ← Cyan (0x00FFFF)
│                                  │
│  ████                            │  ← Animated heartbeat bar (10 FPS)
└──────────────────────────────────┘
        Background: 0x800000
```

---

## 🧩 Custom BSP Drivers

All hardware abstraction lives inside `BSP/Inc/` and `BSP/Src/` — zero third-party sensor libraries used:

| Driver | Files | Highlights |
| --- | --- | --- |
| **DHT11** | [`dht.h`](BSP/Inc/dht.h) · [`dht.c`](BSP/Src/dht.c) | Custom 1-wire handshake, 40-bit pulse decoding via `TIM11` (`1 µs`), checksum verification, timeout guards |
| **BMP280** | [`bmp.h`](BSP/Inc/bmp.h) · [`bmp.c`](BSP/Src/bmp.c) | Chip-ID check (`0x58`), soft reset, 24-byte factory calibration burst read (`0x88–0xA1`), temp/press/altitude compensation |
| **MQ135** | [`MQ135.h`](BSP/Inc/MQ135.h) · [`MQ135.c`](BSP/Src/MQ135.c) | 12-bit ADC voltage conversion, load-resistor `Rs/R0` model, power-law CO₂ ppm estimation clamped to `[0, 5000]` |
| **RTC** | [`rtc.h`](BSP/Inc/rtc.h) · [`rtc.c`](BSP/Src/rtc.c) | STM32 HAL RTC wrapper with mandatory `GetTime → GetDate` shadow-register unlock sequence |
| **ILI9488 LCD** | [`bsp_lcd.h`](BSP/Inc/bsp_lcd.h) · [`bsp_lcd.c`](BSP/Src/bsp_lcd.c) | SPI1 display init, RGB888→RGB666 conversion, address windowing, `Font16`/`Font24` glyph & string renderer |

> 📖 See **[docs/BSP_DRIVERS.md](#reference-bsp-drivers)** for full function signatures, formulas, and engineering notes.

---

## 📂 Repository Structure

All original CubeMX/CubeIDE directories remain in their exact paths so the project imports cleanly without breaking include paths:

```text
STM32-FreeRTOS-Based-Real-Time-Environmental-Monitoring-System-with-TFT-LCD-Dashboard/
├── BSP/                                # Custom Board Support Package drivers
│   ├── Inc/                            # bmp.h, bsp_lcd.h, dht.h, MQ135.h, rtc.h
│   └── Src/                            # bmp.c, bsp_lcd.c, dht.c, MQ135.c, rtc.c
├── Core/                               # Application & STM32CubeMX generated core
│   ├── Inc/                            # main.h, FreeRTOSConfig.h, fonts.h, HAL configs
│   ├── Src/                            # main.c (tasks & init), freertos.c, font16/24.c, MSP
│   └── Startup/                        # startup_stm32f410rbtx.s
├── Middlewares/                        # FreeRTOS V10.3.1 + CMSIS-RTOS V2 + heap_4
│   └── Third_Party/FreeRTOS/Source/
├── docs/                               # Deep-dive technical documentation
│   ├── HARDWARE.md                     # Wiring, pinout, buses & clock tree details
│   ├── FREERTOS_ARCHITECTURE.md        # RTOS config, tasks, mutex & timing strategy
│   └── BSP_DRIVERS.md                  # Driver API reference, equations & review notes
├── STM_FREERTOS_PROJECT.ioc            # STM32CubeMX project configuration
├── Project Photograph.jpeg             # Working hardware prototype photo
├── .gitignore                          # STM32CubeIDE / GCC build artifact rules
├── LICENSE                             # MIT License
└── README.md                           # This overview
```

---

## 🚀 Build & Flash Guide

### Prerequisites
- **STM32CubeIDE** (recommended) with STM32F4 firmware package installed
- **STM32 Nucleo-F410RB** board + USB Mini-B / Micro-B cable (onboard ST-LINK/V2-1)
- Sensors & display wired per **[Hardware & Pinout](#-hardware--pinout)**

### Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/OceanBhatnagar/STM32-FreeRTOS-Based-Real-Time-Environmental-Monitoring-System-with-TFT-LCD-Dashboard.git
   ```
2. **Import into STM32CubeIDE**
   - `File → Open Projects from File System...` (or create a CubeIDE project from `STM_FREERTOS_PROJECT.ioc`).
   - Verify **Include Paths** include: `Core/Inc`, `BSP/Inc`, `Middlewares/Third_Party/FreeRTOS/Source/include`, `Middlewares/Third_Party/FreeRTOS/Source/CMSIS_RTOS_V2`, and `Middlewares/Third_Party/FreeRTOS/Source/portable/GCC/ARM_CM4F`.
3. **Build & Flash**
   - Build (`Ctrl+B`), confirm zero errors.
   - Connect the Nucleo-F410RB and click **Run / Debug** to flash over SWD.
4. **Verify Operation**
   - The ILI9488 LCD initializes with the `ENV MONITOR` dashboard, live clock, sensor readings, and animated bottom status bar.
   - Optionally open a serial terminal on ST-LINK VCP at **`115200 baud`** for UART diagnostics.

---

## 🧠 Engineering Highlights & Future Roadmap

### Highlights
- **Real-time priority boosting** around the DHT11 microsecond read loop prevents preemption-induced checksum failures.
- **Zero-flicker partial redraw** combines `memcmp` change detection with trailing-space overwriting instead of clearing bounding boxes.
- **Noise-suppressed air quality readings** average 10 consecutive MQ135 samples spaced `50 ms` apart.
- **Modular BSP separation** isolates hardware register access cleanly from RTOS application tasks.

### Planned Enhancements
- [ ] **SPI + DMA double-buffering** using the existing `draw_buffer1` / `draw_buffer2` fields in `bsp_lcd_t` for higher frame rates.
- [ ] **FreeRTOS Message Queue** migration to decouple producer tasks from display reads and add timestamped logging.
- [ ] **Runtime MQ135 `R0` calibration & BMP280 pressure scaling audit** (see [docs/BSP_DRIVERS.md](#reference-bsp-drivers)).
- [ ] **SD card / UART CSV data logging** and threshold-based buzzer / LED alerts.
- [ ] **LVGL GUI migration** with live trend graphs for temperature, humidity, pressure, and air quality.

---

<div align="center">

Made with embedded C & FreeRTOS by **[Ocean Bhatnagar](https://github.com/OceanBhatnagar)** · Released under the [MIT License](LICENSE)

</div>


<a id="reference-bsp-drivers"></a>
<details>
<summary>Engineering reference — Bsp Drivers</summary>

# Custom BSP Drivers Reference & Engineering Notes

API summary and math reference for all five custom Board Support Package drivers under `BSP/Inc/` and `BSP/Src/`.

---

## 1. DHT11 Driver (`dht.h` / `dht.c`)
- `void DHT11_Init(void)` — Initializes `USART2` and starts `TIM11` (`1 µs` free-running timer).
- `int DHT11_ReadData(uint32_t pin, uint8_t *temp, uint8_t *humidity)` — Performs 18 ms start pulse, 30 µs release, presence handshake, 40-bit pulse-width decoding (sampled at `40 µs`), and 8-bit checksum verification.
  - Returns `0` on success, `-1` on handshake/bit timeout, `-2` on checksum mismatch.
- `void delay_us1(uint16_t us)` / `void delay_ms1(uint16_t ms)` — Microsecond/millisecond delays backed by `TIM11`.
- `void UART_ProcessData(uint8_t temp, uint8_t humidity, uint16_t second)` — Optional UART diagnostic printer.

---

## 2. BMP280 Driver (`bmp.h` / `bmp.c`)
- `void BMP_Init(void)` — Verifies chip ID `0x58` on `I2C2` (`0x76 << 1`), performs soft reset (`0xB6`), burst-reads 24-byte factory trimming parameters (`0x88–0xA1`), configures standby `1000 ms` + IIR filter off (`0xF5 = 0xA0`), and sets temp oversampling `×2`, pressure oversampling `×16`, normal mode (`0xF4 = 0x57`).
- `void BMP_ReadData(int32_t *temp_adc, int32_t *pressure_adc)` — Polls status register (`0xF3`), burst-reads 6 bytes from `0xF7–0xFC`, unpacks 20-bit raw ADC values.
- `void BMP_ProcessData(int32_t temp_adc, int32_t pressure_adc, int32_t *out_temp, int32_t *out_pressure, int32_t *out_alt)` — Applies Bosch compensation formulas and barometric altitude equation:
  $$h = 44330 \cdot \left(1 - \left(\frac{P_{\mathrm{hPa}}}{1013.25}\right)^{0.1903}\right)$$
  Outputs integer values scaled by `×100` to preserve 2 decimal places without passing floats through IPC.

---

## 3. MQ135 Gas Sensor Driver (`MQ135.h` / `MQ135.c`)
- `void MQ135_Init(void)` — Triggers initial `ADC1` conversion.
- `void MQ135_Read(int32_t *ppm)` — Reads 12-bit `ADC1_IN0`, converts to voltage (`0–3.3 V`), estimates sensor resistance using `RL = 10 kΩ` and nominal clean-air `R0 = 76 kΩ`:
  $$R_s = \frac{3.3 - V_{\mathrm{out}}}{V_{\mathrm{out}}} \cdot 10\text{ k}\Omega, \qquad \mathrm{ppm} = 116.6020682 \cdot \left(\frac{R_s}{R_0}\right)^{-2.769034857}$$
  Output is clamped to `[0, 5000] ppm`.

---

## 4. Internal RTC Driver (`rtc.h` / `rtc.c`)
- `void rtc_set_time(uint8_t hours, uint8_t minutes, uint8_t seconds)`
- `void rtc_set_date(uint8_t date, uint8_t month, uint8_t year, uint8_t weekday)`
- `void rtc_get_time_date(uint8_t *hour, uint8_t *min, uint8_t *sec, uint8_t *date, uint8_t *month, uint8_t *year)` — Calls `HAL_RTC_GetTime()` **before** `HAL_RTC_GetDate()` as required by STM32 HAL to properly unlock shadow registers.

---

## 5. ILI9488 TFT LCD Driver (`bsp_lcd.h` / `bsp_lcd.c`)
- Resolution: `320×480` portrait (`RGB666`, command `0x3A = 0x66`).
- Core APIs: `BSP_LCD_Init()`, `bsp_lcd_set_background_color()`, `bsp_lcd_fill_rect()`, `bsp_lcd_draw_pixel()`, `bsp_lcd_draw_char()`, `bsp_lcd_draw_string()`, `bsp_lcd_convert_rgb888_to_rgb666()`.
- Uses `Font16` (`Core/Src/font16.c`) and `Font24` (`Core/Src/font24.c`) declared in `Core/Inc/fonts.h`.
- `bsp_lcd_t` already includes `draw_buffer1` / `draw_buffer2` pointers to support future SPI-DMA double buffering.

---

## Engineering Notes & Potential Improvements

Reviewing the current firmware surfaced a few helpful items to revisit in future iterations (existing firmware files were left unchanged):

1. **BMP280 Pressure Unit Check**: In `bmp.c`, `BMP_ProcessData()` converts Pa → hPa and multiplies by `100` (giving `Pa` scale, ~`101325`). The prototype photo reads `15481 Pa` — double-check `bmp280_compensate_Pressure()` formatting/scaling and verify `BMP280` VCC/pull-ups & calibration bytes on hardware.
2. **Task4 Stack Size Typo**: `main.c` sets `Task4_Handle_attributes.stack_size = 246 * 4` (`984 B`), likely intended as `256 * 4` (`1024 B`).
3. **MQ135 5 V vs. 3.3 V Divider**: Many MQ135 breakout boards power the heater from `5 V`; verify the analog output is voltage-divided to stay `≤ 3.3 V` for `PA0` (`ADC1_IN0`).
4. **DHT11 GPIO Mode Comment**: `main.c` line 545 comments `// <--- Open Drain` while setting `GPIO_MODE_OUTPUT_PP`; `dht.c` reconfigures the pin between push-pull output and input during reads, so changing `MX_GPIO_Init` to match `GPIO_MODE_OUTPUT_OD` is only needed if keeping a single static mode.
5. **Minor Header Extern Cleanup**: `dht.h` declares `extern UART_HandleTypeDef uart2;` (actual handle is `huart2`), and both `dht.h` and `bmp.h` declare `extern TIM_HandleTypeDef htim6;` while their `.c` files use `htim11`.
6. **RTC Initial Time & Backup Domain**: `rtc_set_time()` / `rtc_set_date()` are implemented and ready to be called once at boot (guarded by a backup register flag) to initialize real wall-clock time.


</details>


<a id="reference-freertos-architecture"></a>
<details>
<summary>Engineering reference — Freertos Architecture</summary>

# FreeRTOS Architecture & Scheduling

Technical reference for the RTOS configuration in `Core/Inc/FreeRTOSConfig.h` and thread design in `Core/Src/main.c`.

---

## Kernel Configuration (`FreeRTOSConfig.h`)

| Macro | Value | Purpose |
| --- | :---: | --- |
| FreeRTOS Kernel | `V10.3.1` | CMSIS-RTOS V2 wrapper (`cmsis_os2.c`) |
| `configUSE_PREEMPTION` | `1` | Preemptive priority-based scheduler |
| `configTICK_RATE_HZ` | `1000` | `1 ms` OS tick resolution |
| `configMAX_PRIORITIES` | `56` | Full CMSIS-RTOS V2 priority range |
| `configTOTAL_HEAP_SIZE` | `8192 B` | Managed via `heap_4.c` (coalescing allocator) |
| `configUSE_MUTEXES` | `1` | Priority-inheriting mutexes enabled |
| `configUSE_NEWLIB_REENTRANT` | `1` | Thread-safe `snprintf` / C library usage |
| `configSUPPORT_STATIC_ALLOCATION` | `1` | Static allocation enabled alongside dynamic |
| `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` | `5` | Highest NVIC priority allowed to call `*FromISR` APIs |
| `configLIBRARY_LOWEST_INTERRUPT_PRIORITY` | `15` | `PendSV` / kernel lowest interrupt priority |
| `INCLUDE_uxTaskGetStackHighWaterMark` | `1` | Available for stack-usage profiling |

---

## Thread Inventory

| Handle | Name | Entry Function | Priority | Stack | Total Loop Time | Responsibility |
| --- | --- | --- | --- | :---: | :---: | --- |
| `defaultTaskHandle` | `defaultTask` | `StartDefaultTask` | `osPriorityNormal` | `1024 B` (`256×4`) | `1 ms` | CubeMX placeholder loop |
| `Task1_Handle` | `Task1` | `Task_DHT` | `osPriorityBelowNormal` → `osPriorityRealtime` | `1024 B` (`256×4`) | `2000 ms` | DHT11 1-wire read with priority boost |
| `Task2_Handle` | `Task2` | `Task_BMP` | `osPriorityNormal` | `512 B` (`128×4`) | `1000 ms` | BMP280 init, burst read & compensation |
| `Task3_Handle` | `Task3` | `Task_MQ135` | `osPriorityBelowNormal` | `512 B` (`128×4`) | `~1500 ms` (`10×50 ms + 1000 ms`) | 10-sample averaged CO₂ ppm reading |
| `Task4_Handle` | `Task4` | `Task_RTC` | `osPriorityAboveNormal` | `984 B` (`246×4`) | `1000 ms` | Internal RTC time & date read |
| `Task5_Handle` | `Task5` | `Task_LCD` | `osPriorityNormal` | `2048 B` (`512×4`) | `100 ms` (~10 FPS) | Mutex snapshot, partial redraw & bottom bar animation |

> **Stack Total:** `6,096 B` across all 6 task stacks out of `8,192 B` total `heap_4` heap (leaving headroom for TCBs, mutex, and timer task). Always check `uxTaskGetStackHighWaterMark()` before adding new features or larger `snprintf` buffers.

---

## Synchronization Design (`dataMutex` + `gData`)

All tasks communicate through a single global structure protected by a CMSIS-RTOS mutex (`dataMutex`, created after `osKernelInitialize()`):

```c
typedef struct {
    uint8_t hr, min, sec;   // Written by Task_RTC
    int32_t pressure;       // Written by Task_BMP
    int32_t ppm;            // Written by Task_MQ135
    uint8_t temp;           // Written by Task_DHT
    uint8_t humidity;       // Written by Task_DHT
} SystemData_t;
```

- **Producers** (`Task_DHT`, `Task_BMP`, `Task_MQ135`, `Task_RTC`) acquire `dataMutex` with `osWaitForever`, update only their owned fields, and release immediately (critical section < a few microseconds).
- **Consumer** (`Task_LCD`) acquires `dataMutex` with a **bounded `20 ms` timeout**, snapshots `gData` into `localCopy`, releases the mutex before any slow SPI transfers, and compares against `prevData` via `memcmp()` to skip redundant LCD redraws.

---

## Critical Timing Handling (`Task_DHT`)

The DHT11 single-wire protocol relies on `26–28 µs` (`0`) vs. `70 µs` (`1`) high pulses. To prevent preemption mid-frame without globally disabling interrupts across unrelated peripherals:

1. `osThreadSetPriority(Task1_Handle, osPriorityRealtime)` elevates `Task_DHT` immediately before `DHT11_ReadData()`.
2. `delay_us1()` busy-waits cleanly on `TIM11` (`1 µs` counter tick).
3. `osThreadSetPriority(Task1_Handle, normalPriority)` restores `osPriorityBelowNormal` right after the 40-bit frame completes and checksum is checked.


</details>


<a id="reference-hardware"></a>
<details>
<summary>Engineering reference — Hardware</summary>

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


</details>
