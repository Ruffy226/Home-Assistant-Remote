# HA Bedside Remote

An ESPHome-based nightstand remote for Home Assistant, built on an ESP32-S3 with a 2.4" touchscreen, LVGL UI, wake-on-motion via ADXL345, and a built-in LiPo battery.

---

## Hardware

| Component | Part |
|-----------|------|
| MCU | ESP32-S3WROOM1 N16R8 (16MB Flash, 8MB PSRAM) |
| Display | 2.4" TFT LCD — ST7789 driver, 320×240, SPI |
| Touch | XPT2046 resistive touch controller, SPI |
| Motion / Wake | ADXL345 3-axis accelerometer, I2C |
| Battery | 2000mAh single-cell LiPo |
| Charger | TP4056 USB-C module with protection circuit |
| Battery monitor | 100kΩ/100kΩ voltage divider → ESP32-S3 ADC |

---

## Project Structure

```
.
├── nightstand-remote.yaml   # Main ESPHome config
├── lvgl-ui.yaml             # LVGL UI widgets (included as package)
├── secrets.yaml.template    # Secrets template (copy → secrets.yaml)
├── docs/
│   └── pin-assignments.md   # Full GPIO mapping & rationale
├── fonts/                   # Custom LVGL fonts (add .c files here)
└── images/                  # Custom LVGL images (add .c files here)
```

---

## Features

- **Touch UI** — large tap targets for lights, thermostat, and sleep timer
- **Auto-sleep** — backlight turns off after 15 s of no touch activity
- **Wake on motion** — ADXL345 detects pickup/movement and wakes the display
- **Night mode** — automatically dims backlight after configurable hours (default 21:00–07:00)
- **Battery gauge** — reads LiPo voltage via ADC, shows percentage on screen
- **Charging indicator** — TP4056 CHRG pin shows charging state on screen
- **OTA updates** — standard ESPHome OTA via WiFi
- **HA Native API** — encrypted connection to Home Assistant

---

## Getting Started

### 1. Clone & set up secrets

```bash
cp secrets.yaml.template secrets.yaml
# Edit secrets.yaml with your WiFi password and API key
```

### 2. Install ESPHome

```bash
pip install esphome
```

### 3. Flash (first time, via USB)

```bash
esphome run nightstand-remote.yaml
```

### 4. Subsequent updates (OTA)

```bash
esphome upload nightstand-remote.yaml
```

---

## Pin Assignments (summary)

See [`docs/pin-assignments.md`](docs/pin-assignments.md) for the full table with rationale.

| GPIO | Function |
|------|----------|
| IO6 | TP4056 CHRG detect (input, pull-up) |
| IO7 | Battery ADC (100k/100k divider) |
| IO8 | Display DC |
| IO9 | Touch CS |
| IO10 | Display CS |
| IO11 | SPI MOSI |
| IO12 | SPI CLK |
| IO13 | SPI MISO |
| IO14 | Display RST |
| IO15 | Backlight PWM |
| IO16 | ADXL345 INT1 (wake interrupt) |
| IO17 | I2C SDA |
| IO18 | I2C SCL |

---

## UI Layout (320×240 landscape)

```
┌────────────────────────────────────────┐
│ Batt: 87%  ⚡ Charging        21:45   │  ← Status bar (28px)
├──────────────┬─────────────────────────┤
│  LIGHTS      │  THERMOSTAT             │
│  [Bedroom ]  │  72°F current           │
│  [Bedside ]  │  [–] 72° [+]           │
│  [All Off ]  ├─────────────────────────┤
│              │  SLEEP TIMER            │
│              │  [15] [30] [Off]        │
└──────────────┴─────────────────────────┘
```

---

## Home Assistant Entities Expected

| Entity | Purpose |
|--------|---------|
| `light.bedroom` | Bedroom light toggle |
| `light.bedside_lamp` | Bedside lamp toggle |
| `light.all` | All lights off |
| `climate.thermostat` | Thermostat control |
| `sensor.thermostat_current_temperature` | Current temperature display |
| `script.sleep_timer` | Sleep timer script (accepts `minutes` parameter) |

---

## Night Mode

Night mode activates automatically at 21:00 and deactivates at 07:00 (configurable via `substitutions` in `nightstand-remote.yaml`). During night mode, brightness is reduced to 15% to avoid disrupting sleep.

---

## 3D Printed Case

- Nightstand form factor, landscape orientation
- ~10–15° backward tilt for comfortable bedside viewing
- USB-C passthrough cutout on back edge for TP4056 charging port
- Case design files to be added to `case/` directory

---

## TODO / Known Issues

- [ ] Touch CS IRQ pin (`GPIOXX` in config) — assign a free GPIO once wired
- [ ] Calibrate XPT2046 touch (`x_min`, `x_max`, `y_min`, `y_max`) after assembly
- [ ] Add ADXL345 activity threshold tuning (currently uses default sensitivity)
- [ ] Design and add 3D printable case files
- [ ] Add custom LVGL fonts to `fonts/` for crisper text rendering
- [ ] Validate PSRAM allocation with `esphome logs` during first boot
