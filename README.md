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

```mermaid
flowchart TB
    subgraph Sensors["Sensors & Peripherals"]
        DHT["DHT11\nGPIO PA8 + TIM11 (1 µs)"]
        BMP["BMP280\nI2C2 (PB10/PB11, 0x76)"]
        MQ["MQ135 Gas Sensor\nADC1_IN0 (PA0, 12-bit)"]
        RTC["STM32 Internal RTC\nLSI Clock Source"]
    end

    subgraph RTOS["FreeRTOS V10.3.1 (CMSIS-RTOS V2)"]
        T1["Task_DHT (2000 ms)\nDynamic Priority Boost"]
        T2["Task_BMP (1000 ms)\nNormal"]
        T3["Task_MQ135 (10x avg)\nBelowNormal"]
        T4["Task_RTC (1000 ms)\nAboveNormal"]
        MTX[("dataMutex\nSystemData_t gData")]
        T5["Task_LCD (100 ms)\n~10 FPS UI + Animation"]
    end

    subgraph Output["User Interface"]
        LCD["ILI9488 TFT LCD\n320×480 RGB666 · SPI1\nPartial Change-Detection UI"]
    end

    DHT --> T1
    BMP --> T2
    MQ --> T3
    RTC --> T4

    T1 -->|"osMutexAcquire"| MTX
    T2 -->|"osMutexAcquire"| MTX
    T3 -->|"osMutexAcquire"| MTX
    T4 -->|"osMutexAcquire"| MTX
    MTX -->|"20 ms timeout snapshot"| T5
    T5 --> LCD
```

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

```mermaid
sequenceDiagram
    participant DHT as Task_DHT
    participant MTX as dataMutex (gData)
    participant LCD as Task_LCD (10 Hz)
    participant TFT as ILI9488 SPI1

    Note over DHT: Boost priority -> osPriorityRealtime
    DHT->>DHT: Bit-bang 40-bit read using TIM11 (1 µs)
    Note over DHT: Restore priority -> osPriorityBelowNormal
    DHT->>MTX: osMutexAcquire(osWaitForever)
    DHT->>MTX: Update gData.temp & gData.humidity
    DHT->>MTX: osMutexRelease()

    LCD->>MTX: osMutexAcquire(20 ms timeout)
    MTX-->>LCD: localCopy = gData
    LCD->>MTX: osMutexRelease()
    alt memcmp(localCopy, prevData) != 0
        LCD->>TFT: Redraw changed text fields only (trailing-space clear)
    end
    LCD->>TFT: Update animated cyan bar (y=290)
```

> 📖 See **[docs/FREERTOS_ARCHITECTURE.md](docs/FREERTOS_ARCHITECTURE.md)** for full `FreeRTOSConfig.h` parameters, heap allocation, and interrupt priority boundaries.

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

> 📖 See **[docs/HARDWARE.md](docs/HARDWARE.md)** for full peripheral initialization parameters and wiring guidance.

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

> 📖 See **[docs/BSP_DRIVERS.md](docs/BSP_DRIVERS.md)** for full function signatures, formulas, and engineering notes.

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
- [ ] **Runtime MQ135 `R0` calibration & BMP280 pressure scaling audit** (see [docs/BSP_DRIVERS.md](docs/BSP_DRIVERS.md#engineering-notes--potential-improvements)).
- [ ] **SD card / UART CSV data logging** and threshold-based buzzer / LED alerts.
- [ ] **LVGL GUI migration** with live trend graphs for temperature, humidity, pressure, and air quality.

---

<div align="center">

Made with embedded C & FreeRTOS by **[Ocean Bhatnagar](https://github.com/OceanBhatnagar)** · Released under the [MIT License](LICENSE)

</div>
