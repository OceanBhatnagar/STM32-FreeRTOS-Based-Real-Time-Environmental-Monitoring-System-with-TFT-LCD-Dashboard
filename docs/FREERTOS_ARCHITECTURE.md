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
