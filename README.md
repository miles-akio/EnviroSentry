# EnviroSentry 🌡️

**A solderable Arduino environmental monitoring station that tracks temperature, humidity, air quality, and light levels in real time.**

EnviroSentry is a complete hardware + firmware project designed to be built on a solderable protoboard. It reads four environmental sensors, displays live data on a 0.96" OLED screen, triggers alerts via a piezo buzzer and RGB LED when conditions exceed configurable thresholds, and logs all data over serial for analysis. It uses an Arduino Nano as the microcontroller and costs roughly $25–35 in parts.

This project is designed for intermediate makers who are comfortable with a soldering iron and want to build something genuinely useful — not another blinking LED tutorial.

---

## Table of Contents

1. [What It Does](#what-it-does)
2. [Hardware Overview](#hardware-overview)
3. [Bill of Materials](#bill-of-materials)
4. [Wiring Diagram](#wiring-diagram)
5. [Soldering Guide](#soldering-guide)
6. [Firmware Overview](#firmware-overview)
7. [Installation & Upload](#installation--upload)
8. [Calibration](#calibration)
9. [Configuration](#configuration)
10. [Usage](#usage)
11. [Enclosure](#enclosure)
12. [Project Structure](#project-structure)
13. [Troubleshooting](#troubleshooting)
14. [Contributing](#contributing)
15. [License](#license)

---

## What It Does

EnviroSentry continuously monitors four environmental parameters and takes action when any of them goes out of range:

**Temperature** (DHT22 sensor) — Measures ambient temperature from -40°C to 80°C with ±0.5°C accuracy. Default alert thresholds: below 15°C or above 35°C.

**Humidity** (DHT22 sensor) — Measures relative humidity from 0–100% with ±2% accuracy. Default alert threshold: above 70% RH.

**Air Quality** (MQ-135 sensor) — Detects harmful gases including ammonia, benzene, CO₂, and smoke particulates. Outputs an analog reading from 0–1023 which is mapped to a quality tier (Good / Moderate / Poor / Hazardous). Default alert threshold: "Poor" or above.

**Ambient Light** (Photoresistor / LDR) — Measures light intensity from dark to bright sunlight via a voltage divider. Used for context (e.g., distinguishing day vs. night patterns in logs).

**Display** — All four readings are shown on a 128×64 OLED screen with a cycling dashboard that updates every 2 seconds. Status icons indicate alert states.

**Alerts** — When a reading exceeds its threshold, the RGB LED changes color (green → yellow → red) and the piezo buzzer sounds a configurable alert pattern. Alerts are also logged over serial.

**Data Logging** — All readings are output over serial (9600 baud) as CSV-formatted lines with timestamps, making it easy to capture data with a terminal program or Python script.

---

## Hardware Overview

```
                            ┌─────────────────────┐
                            │                     │
    ┌──────────┐            │   ARDUINO NANO      │            ┌───────────┐
    │  DHT22   │──data──────│ D2              A0  │────────────│  MQ-135   │
    │ Temp/Hum │            │                     │            │ Air Qual. │
    └──────────┘            │                 A1  │───┐        └───────────┘
                            │                     │   │
    ┌──────────┐            │ A4 (SDA)            │   │  ┌────────────┐
    │ SSD1306  │──SDA───────│ A5 (SCL)            │   └──│ LDR + 10kΩ │
    │  OLED    │──SCL───────│                     │      │ Volt. Div. │
    └──────────┘            │ D5   D6   D9        │      └────────────┘
                            │  │    │    │        │
                            └──│────│────│────────┘
                               │    │    │
                           ┌───┘    │    └───┐
                           R(red) G(grn)  BUZZER
                           LED    LED     (piezo)
```

All components are soldered onto a 5×7cm double-sided protoboard with the Arduino Nano mounted via female header strips (so it can be removed for reprogramming or reuse).

---

## Bill of Materials

| # | Component | Specification | Qty | Est. Cost | Source |
|---|-----------|--------------|-----|-----------|--------|
| 1 | Arduino Nano | ATmega328P, CH340/FTDI USB | 1 | $3–5 | AliExpress, Amazon |
| 2 | DHT22 sensor | AM2302, 3-pin or 4-pin module | 1 | $2–4 | Adafruit, Amazon |
| 3 | MQ-135 sensor | Gas sensor breakout board | 1 | $2–3 | AliExpress, Amazon |
| 4 | SSD1306 OLED | 0.96", 128×64, I²C (4-pin) | 1 | $2–4 | Amazon, eBay |
| 5 | Photoresistor (LDR) | GL5528 or similar, 5mm | 1 | $0.10 | Any electronics store |
| 6 | 10kΩ resistor | ¼W, 5% tolerance (LDR divider) | 1 | $0.05 | Any electronics store |
| 7 | 4.7kΩ resistor | ¼W, 5% tolerance (DHT22 pull-up) | 1 | $0.05 | Any electronics store |
| 8 | 220Ω resistors | ¼W, 5% tolerance (LED current limiting) | 2 | $0.10 | Any electronics store |
| 9 | RGB LED or 2× LEDs | Common cathode RGB, or 1 red + 1 green 5mm | 1 | $0.20 | Any electronics store |
| 10 | Piezo buzzer | Passive, 5V, 12mm | 1 | $0.30 | Amazon, AliExpress |
| 11 | Protoboard | 5×7cm double-sided, through-hole | 1 | $0.50 | Amazon, AliExpress |
| 12 | Female header strips | 2.54mm pitch, 15-pin × 2 (for Nano) | 2 | $0.30 | Any electronics store |
| 13 | Hookup wire | 22–26 AWG solid core, assorted colors | 1 set | $3–5 | Amazon, Adafruit |
| 14 | USB Mini-B cable | For programming and power | 1 | $1–2 | Amazon |

**Total estimated cost: $15–30** depending on where you source parts.

### Tools Required

- **Soldering iron** (temperature-controlled recommended, 300–370°C)
- **Solder** (60/40 or 63/37 rosin-core, 0.8mm diameter)
- **Wire strippers** (for 22–26 AWG)
- **Flush cutters** (for trimming leads)
- **Multimeter** (for continuity checks and debugging)
- **Solder wick or desoldering pump** (for fixing mistakes)
- **Helping hands / PCB holder** (strongly recommended)
- **Safety glasses** (always wear when soldering)

---

## Wiring Diagram

Full pin-by-pin wiring. Every connection you need to make on the protoboard.

### Power Bus

```
Arduino 5V  ──────┬──── DHT22 VCC
                   ├──── MQ-135 VCC
                   ├──── OLED VCC
                   └──── LDR voltage divider (top)

Arduino GND ──────┬──── DHT22 GND
                   ├──── MQ-135 GND
                   ├──── OLED GND
                   ├──── LDR voltage divider (bottom)
                   ├──── RGB LED cathode (common GND)
                   └──── Buzzer GND
```

### Signal Connections

```
Arduino Pin │ Connects To          │ Wire Color (suggested)  │ Notes
────────────┼──────────────────────┼─────────────────────────┼──────────────────────────
D2          │ DHT22 DATA           │ Yellow                  │ 4.7kΩ pull-up to 5V
D5          │ Red LED anode        │ Red                     │ Through 220Ω resistor
D6          │ Green LED anode      │ Green                   │ Through 220Ω resistor
D9          │ Piezo buzzer (+)     │ Orange                  │ PWM pin for tone()
A0          │ MQ-135 AOUT         │ Blue                    │ Analog signal
A1          │ LDR midpoint         │ White                   │ Junction of LDR + 10kΩ
A4 (SDA)    │ OLED SDA            │ Green                   │ I²C data
A5 (SCL)    │ OLED SCL            │ Yellow                  │ I²C clock
```

### DHT22 Wiring Detail

```
    ┌───────────┐
    │  DHT22    │
    │ (front)   │
    │           │
    │ 1  2  3  4│    (4-pin version)
    └─┬──┬──┬──┬┘
      │  │  │  │
     VCC │ NC GND     Pin 1: VCC (5V)
         │            Pin 2: DATA → D2 (+ 4.7kΩ pull-up to VCC)
        DATA          Pin 3: Not connected
                      Pin 4: GND

    If using a 3-pin module (with built-in pull-up):
    VCC ── 5V
    DATA ── D2
    GND ── GND
    (No external pull-up needed; it's on the module PCB)
```

### LDR Voltage Divider

```
    5V ──────┐
             │
           [LDR]         (resistance decreases with more light)
             │
             ├──── A1    (analog read point = voltage midpoint)
             │
          [10kΩ]
             │
    GND ─────┘
```

In bright light the LDR has low resistance, so the voltage at A1 is high (closer to 5V). In darkness, LDR resistance is high, so voltage at A1 drops toward 0V.

### RGB LED (Common Cathode)

```
                220Ω
    D5 ────[████]────┐
                     │ (Red anode)
                220Ω │
    D6 ────[████]──┐ │
                   │ │ (Green anode)
                   │ │
                   └─┤  ← Common cathode → GND
                     │
                     └──── GND
```

If using two separate LEDs instead of an RGB LED, wire each one identically with its own 220Ω resistor and shared GND.

### MQ-135 Breakout Module

```
    ┌───────────────┐
    │   MQ-135      │
    │   Module      │
    │               │
    │ VCC GND AOUT DOUT│
    └──┬───┬───┬────┬──┘
       │   │   │    │
      5V  GND  A0  (not used — DOUT is digital threshold, we use analog)
```

**Important:** The MQ-135 needs a 24–48 hour burn-in period when first powered on. During this time, its readings will drift and stabilize. See the Calibration section.

---

## Soldering Guide

See `docs/SOLDERING_GUIDE.md` for the full step-by-step soldering instructions with order of operations and tips. The summary:

**Phase 1: Headers** — Solder the female header strips for the Arduino Nano first. This is the foundation everything else references.

**Phase 2: Power Rails** — Run 5V and GND bus wires along the edges of the protoboard.

**Phase 3: Passive Components** — Solder the resistors (4.7kΩ pull-up, 10kΩ divider, 220Ω LED limiters).

**Phase 4: Sensors** — Mount and wire the DHT22, MQ-135 (use header pins so the module is removable), LDR, and OLED.

**Phase 5: Output Components** — Solder the RGB LED (or two LEDs) and piezo buzzer.

**Phase 6: Signal Wires** — Run all signal wires from component pads to the corresponding Arduino header pins.

**Phase 7: Inspection** — Visual inspection under good light, continuity test all connections, check for solder bridges.

---

## Firmware Overview

The firmware is a modular Arduino sketch split across multiple files for maintainability:

```
firmware/enviro_sentry/
├── enviro_sentry.ino    Main sketch: setup(), loop(), orchestration
├── config.h             All configurable values (thresholds, pins, timing)
├── sensors.h / .cpp     Sensor reading abstraction (DHT22, MQ-135, LDR)
├── display.h / .cpp     OLED display rendering (dashboard pages, icons)
└── alerts.h / .cpp      Alert state machine (LED colors, buzzer patterns)
```

### Dependencies (Arduino Libraries)

Install these via the Arduino IDE Library Manager (Sketch → Include Library → Manage Libraries):

- **DHT sensor library** by Adafruit (v1.4+)
- **Adafruit Unified Sensor** by Adafruit (v1.1+) — required by DHT library
- **Adafruit SSD1306** by Adafruit (v2.5+)
- **Adafruit GFX Library** by Adafruit (v1.11+) — required by SSD1306

No other libraries are needed. The MQ-135, LDR, LED, and buzzer are all driven with built-in Arduino functions (`analogRead`, `digitalWrite`, `tone`).

---

## Installation & Upload

### Step 1: Install Arduino IDE

Download and install from [arduino.cc/en/software](https://www.arduino.cc/en/software). Version 2.0+ recommended.

### Step 2: Install Libraries

Open Arduino IDE → Sketch → Include Library → Manage Libraries. Search for and install:
1. "DHT sensor library" by Adafruit
2. "Adafruit Unified Sensor" by Adafruit
3. "Adafruit SSD1306" by Adafruit
4. "Adafruit GFX Library" by Adafruit

### Step 3: Select Board

Tools → Board → Arduino AVR Boards → Arduino Nano.

If your Nano uses a CH340 USB chip (common with clones): Tools → Processor → ATmega328P (Old Bootloader).

### Step 4: Upload Test Sketch First

Before uploading the main firmware, upload `firmware/test_hardware/test_hardware.ino` to verify all your solder connections are good. It tests each component individually and reports results over serial. See the file's comments for what to expect.

### Step 5: Upload Main Firmware

Open `firmware/enviro_sentry/enviro_sentry.ino` in the Arduino IDE. It will automatically pull in the other files in the same directory. Click Upload.

### Step 6: Open Serial Monitor

Tools → Serial Monitor. Set baud rate to 9600. You should see CSV-formatted data lines:

```
millis,temp_c,humidity,air_quality_raw,air_quality_tier,light_raw,light_pct,alert_active
12000,23.5,45.2,187,GOOD,612,59.8,0
14000,23.6,45.1,192,GOOD,608,59.4,0
```

---

## Calibration

### MQ-135 Sensor

The MQ-135 requires special attention:

1. **Burn-in**: Power the sensor continuously for 24–48 hours on first use. The heating element needs to stabilize.

2. **Baseline calibration**: After burn-in, run `firmware/calibration/calibrate_mq135.ino`. Place the sensor in clean, well-ventilated air. The sketch will sample for 60 seconds and output the baseline average. Enter this value as `MQ135_BASELINE` in `config.h`.

3. **Threshold tuning**: The default air quality tiers are:
   - GOOD: raw reading < baseline + 100
   - MODERATE: raw reading < baseline + 250
   - POOR: raw reading < baseline + 450
   - HAZARDOUS: raw reading ≥ baseline + 450

   Adjust these offsets in `config.h` based on your environment and testing.

### DHT22 Sensor

The DHT22 is factory-calibrated. No user calibration needed. If you suspect inaccuracy, compare against a known-good thermometer and apply an offset in `config.h` (`TEMP_OFFSET_C` and `HUMIDITY_OFFSET`).

### LDR

The LDR requires no calibration. Raw readings (0–1023) are mapped to a 0–100% scale. The mapping is linear and approximate — if you need accurate lux measurements, replace the LDR with a BH1750 digital light sensor (I²C, same bus as the OLED).

---

## Configuration

All user-configurable values are in `firmware/enviro_sentry/config.h`. The file is thoroughly commented. Key settings:

```
TEMP_ALERT_HIGH_C     35.0     // Temperature alert ceiling (°C)
TEMP_ALERT_LOW_C      15.0     // Temperature alert floor (°C)
HUMIDITY_ALERT_HIGH   70.0     // Humidity alert ceiling (%)
AQ_TIER_MODERATE      100      // MQ-135 offset for "moderate" tier
AQ_TIER_POOR          250      // MQ-135 offset for "poor" tier
AQ_TIER_HAZARDOUS     450      // MQ-135 offset for "hazardous" tier
MQ135_BASELINE        120      // Your calibrated clean-air baseline
READING_INTERVAL_MS   2000     // How often to sample sensors
DISPLAY_CYCLE_MS      4000     // How often to switch display pages
BUZZER_ENABLED        true     // Enable/disable buzzer alerts
SERIAL_LOG_ENABLED    true     // Enable/disable CSV serial output
```

---

## Usage

### Daily Operation

Plug EnviroSentry into any USB power source (phone charger, laptop, power bank). It begins monitoring immediately. The OLED cycles through three display pages:

**Page 1 — Temperature & Humidity**
```
┌──────────────────┐
│ TEMP     23.5°C  │
│ ████████░░  OK   │
│ HUMID    45.2%   │
│ ██████░░░░  OK   │
└──────────────────┘
```

**Page 2 — Air Quality**
```
┌──────────────────┐
│ AIR QUALITY      │
│                  │
│    ★ GOOD ★      │
│   raw: 187       │
└──────────────────┘
```

**Page 3 — Light Level**
```
┌──────────────────┐
│ LIGHT    59.8%   │
│ ██████░░░░       │
│                  │
│ ☀ Daylight       │
└──────────────────┘
```

### Alert Behavior

When a reading exceeds its threshold:

- **Green LED** → steady: all readings normal
- **Yellow (red+green)** → blinking: one or more readings in warning range
- **Red LED** → fast blink + buzzer: critical alert (hazardous air quality or extreme temp)

The buzzer sounds a short beep pattern (configurable) and stops after 10 seconds unless the condition worsens. Press the reset button on the Nano to silence and restart.

### Data Logging

Connect to a computer via USB and open a serial terminal at 9600 baud. Data streams as CSV. To log to a file on macOS/Linux:

```bash
screen -L /dev/ttyUSB0 9600
```

Or with Python:

```python
import serial

ser = serial.Serial('/dev/ttyUSB0', 9600)
with open('enviro_log.csv', 'w') as f:
    f.write('millis,temp_c,humidity,aq_raw,aq_tier,light_raw,light_pct,alert\n')
    while True:
        line = ser.readline().decode('utf-8').strip()
        if not line.startswith('millis'):  # skip header on reset
            f.write(line + '\n')
            f.flush()
```

---

## Enclosure

The `enclosure/` directory contains a printable template for a simple laser-cut or 3D-printed enclosure. If you don't have access to a laser cutter or 3D printer, the project works well in:

- A small plastic project box (e.g., Hammond 1591XXSSBK) with holes drilled for the OLED, sensors, and USB port
- An open-air mount using standoffs screwed into the protoboard corners
- A simple cardboard or foam-core enclosure for prototyping

**Important ventilation note:** The MQ-135 and DHT22 sensors must be exposed to ambient air. Do not seal them inside an airtight enclosure. Drill ventilation holes or use a mesh-covered opening.

---

## Project Structure

```
enviro-sentry/
├── README.md                            Full project documentation (this file)
├── LICENSE                              MIT license
│
├── docs/
│   ├── SOLDERING_GUIDE.md               Step-by-step soldering instructions
│   ├── BOM.csv                          Bill of materials in spreadsheet format
│   └── TROUBLESHOOTING.md               Common problems and fixes
│
├── firmware/
│   ├── enviro_sentry/                   Main firmware (upload this)
│   │   ├── enviro_sentry.ino            Entry point: setup() and loop()
│   │   ├── config.h                     All user-configurable values
│   │   ├── sensors.h                    Sensor reading interface
│   │   ├── sensors.cpp                  Sensor reading implementation
│   │   ├── display.h                    OLED display interface
│   │   ├── display.cpp                  OLED display implementation
│   │   ├── alerts.h                     Alert system interface
│   │   └── alerts.cpp                   Alert system implementation
│   │
│   ├── calibration/
│   │   └── calibrate_mq135.ino          MQ-135 baseline calibration tool
│   │
│   └── test_hardware/
│       └── test_hardware.ino            Hardware verification sketch
│
└── enclosure/
    └── dimensions.md                    Enclosure dimensions and layout reference
```

---

## Troubleshooting

See `docs/TROUBLESHOOTING.md` for the full guide. Quick fixes for common issues:

**OLED shows nothing:** Check I²C address. Most SSD1306 modules are 0x3C but some are 0x3D. Update `OLED_I2C_ADDR` in `config.h`. Run `test_hardware.ino` to scan for I²C devices.

**DHT22 reads NaN:** Check the 4.7kΩ pull-up resistor. If using a 3-pin module, the pull-up is onboard — adding an external one can cause problems. Check your wiring.

**MQ-135 reads 0 or 1023:** If 0, check VCC connection. If 1023, the sensor may not be heated yet (needs 24–48h burn-in) or AOUT is disconnected.

**Buzzer won't stop:** Press the reset button on the Nano. Check that the alert condition has actually cleared. If the buzzer fires immediately after reset, your thresholds in `config.h` are too tight for your environment.

**Upload fails:** Check board selection (Nano) and processor setting. If using a CH340 clone, install CH340 drivers and select "ATmega328P (Old Bootloader)."

---

## Contributing

This is an open hardware + firmware project. Contributions welcome in any area:

- **PCB design** — Converting the protoboard layout to a proper KiCad PCB design
- **ESP32 variant** — Adding WiFi data logging and a web dashboard
- **Additional sensors** — CO₂ (MH-Z19B), particulate matter (PMS5003), UV index
- **Enclosure designs** — 3D-printable cases, laser-cut panels
- **Data visualization** — Python scripts for plotting logged CSV data

---

## License

MIT License. Build it, modify it, sell it, teach with it.

---

Built with an Arduino Nano, four sensors, a soldering iron, and patience.
