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
