# ESP32-S3 WROOM-1 N16R8 Pin Assignments

## Chip: ESP32-S3WROOM1 N16R8
- 16MB Flash (Quad SPI, internally connected)
- 8MB PSRAM (Octal SPI, internally connected)
- 44-pin module (usable GPIOs: IO0–IO21, IO35–IO48)

## Pins to AVOID
| Pin       | Reason                                      |
|-----------|---------------------------------------------|
| IO0       | Strapping pin (boot mode) — avoid as output |
| IO3       | Strapping pin                               |
| IO45      | Strapping pin                               |
| IO46      | Strapping pin (also LOG input)              |
| IO26–IO32 | Internally used for Octal PSRAM             |
| IO33–IO37 | Internally used for Flash (N16R8)           |
| IO19, IO20| USB D-, D+ (reserved for USB-OTG/JTAG)     |
| IO43, IO44| UART0 TX/RX (serial logging)               |

---

## SPI Bus — Display & Touch (shared bus, separate CS)

| Signal     | GPIO | Notes                              |
|------------|------|------------------------------------|
| SPI MOSI   | IO11 | Primary SPI data out               |
| SPI MISO   | IO13 | Touch readback                     |
| SPI CLK    | IO12 | SPI clock                          |
| Display CS | IO10 | ST7789 chip select (active low)    |
| Touch CS   | IO9  | XPT2046 chip select (active low)   |
| Display DC | IO8  | Data/Command select for ST7789     |
| Display RST| IO14 | Hardware reset for ST7789          |

> **SPI frequency:** Display at 40MHz; Touch at 2MHz (XPT2046 max ~2.5MHz)

---

## I2C Bus — ADXL345 Accelerometer

| Signal | GPIO | Notes                           |
|--------|------|---------------------------------|
| SDA    | IO17 | I2C data                        |
| SCL    | IO18 | I2C clock                       |

> ADXL345 I2C address: `0x53` (ALT ADDRESS pin low) or `0x1D` (high)
> INT1 interrupt pin from ADXL345 → IO16 (used for wake-on-motion)

---

## ADC — Battery Voltage Monitor

| Signal       | GPIO | Notes                                       |
|--------------|------|---------------------------------------------|
| Battery ADC  | IO7  | Voltage divider: 100k/100k (Vbat ÷ 2)      |

> ADC1 preferred (ADC2 unavailable when WiFi active)
> Full cell = 4.2V → pin sees 2.1V; empty = 3.0V → pin sees 1.5V
> Use attenuation: 11dB for 0–3.9V range

---

## PWM — Backlight Control

| Signal     | GPIO | Notes                                    |
|------------|------|------------------------------------------|
| Backlight  | IO15 | LEDC PWM channel, active high            |

---

## GPIO — Charging Status

| Signal      | GPIO | Notes                                               |
|-------------|------|-----------------------------------------------------|
| CHRG Detect | IO6  | TP4056 CHRG pin — LOW = charging, HIGH = done/idle  |

> Pull-up resistor required (internal or external 10k to 3.3V)

---

## ADXL345 Interrupt

| Signal    | GPIO | Notes                          |
|-----------|------|--------------------------------|
| ADXL INT1 | IO16 | Wake-on-motion interrupt input |

---

## Summary Table

| GPIO | Function        | Direction |
|------|-----------------|-----------|
| IO6  | CHRG detect     | Input     |
| IO7  | Battery ADC     | Analog In |
| IO8  | Display DC      | Output    |
| IO9  | Touch CS        | Output    |
| IO10 | Display CS      | Output    |
| IO11 | SPI MOSI        | Output    |
| IO12 | SPI CLK         | Output    |
| IO13 | SPI MISO        | Input     |
| IO14 | Display RST     | Output    |
| IO15 | Backlight PWM   | Output    |
| IO16 | ADXL INT1       | Input     |
| IO17 | I2C SDA         | Bidirect  |
| IO18 | I2C SCL         | Output    |

---

## Notes on PSRAM & Flash (N16R8)
- Octal PSRAM uses IO26–IO32 internally — **do not use these**
- Flash uses IO33–IO37 internally — **do not use these**
- Remaining safe GPIO range: IO0–IO21, IO35 excluded, IO38–IO48 (check module pinout for exposed pads)
- IO19/IO20 left free for future USB-OTG use
