# ValveHeater

**Modular frost protection heating system for valves and pipes on boats**

> *"Wrapping cable heaters is a thing of the past. Today: click, velcro, frost-free."*

Hinged heating rings with velcro fastening, centrally controlled by an ESP32 controller with BoatOS integration. Install once, done. No annual dismantling and reassembly.

Part of the **[Logbook Without Posing](https://www.amazon.com/s?k=logbook+without+posing)** series – Volume 6.

---

## 📚 Support the project

This project is 100% open source and free. The complete story – every idea, mistake, detour and solution – is documented in the book series **"Logbook Without Posing"**.

If you find this project useful and want to support it: buying the books is the best way.

> *"You find this useful? Buy the book series. Then we're even."* 😄

**[👉 Logbook Without Posing on Amazon](https://www.amazon.com/s?k=logbook+without+posing)**

Already published:
- Volume 1: The Engine Runs
- Volume 2: Power Is Never Simple
- Volume 3: Sensors & Monitoring
- Volume 4: BoatOS – The Foundation
- Volume 5: BoatOS – The System
- Volume 6: The Valve Heater ← this project

All volumes available in German and English.

---

## The Problem

Classic cable heaters for valves and pipes:
- Dismantle and reinstall every year
- Wrapping cables in freezing temperatures with numb fingers
- Cable chaos in the engine room
- No monitoring, no alarm, no remote control
- Never the right length, never the right shape

## The Solution

Modular heating rings:
- Hinged (clamshell design) – click, velcro, done
- Heating foil 12V / 14W – even heat distribution
- Thermally conductive silicone pads – fits various diameters
- ESP32 controller – automatic control, MQTT, BoatOS integration
- Install once – stays permanently

---

## Hardware

### Heating Rings

| Parameter | Value |
|-----------|-------|
| Voltage | 12V DC |
| Power | 14W per ring |
| Sizes | DN15, DN20 (more to follow) |
| Material | ASA (PETG as alternative) |
| Fastening | Velcro |
| Adaptation | Thermally conductive silicone pads |

### Controller

| Component | Description |
|-----------|-------------|
| ESP32 DevKit | Microcontroller, WiFi, MQTT |
| 4-channel relay module | Switches up to 4 rings |
| DS18B20 | Temperature sensor (OneWire) |
| DC-DC 12V→5V | Power supply for ESP32 |
| Terminal block | Ring connections |

---

## Features

- **Automatic control** – rings switch at configurable outside temperature
- **MQTT** – all data into the onboard network
- **BoatOS integration** – dashboard, monitoring, alarms
- **Remote control** – from your phone, even from home
- **Temperature logging** – BoatOS records the history
- **WiFiManager** – easy WiFi configuration on first start
- **JSON configuration** – no firmware changes needed

---

## Cost

| Component | Price |
|-----------|-------|
| Heating foils (4x) | ~€15 |
| Silicone pads | ~€5 |
| ESP32 + relay | ~€10 |
| DS18B20 sensor | ~€3 |
| Terminal block, cables, connectors | ~€10 |
| ASA filament (~200g) | ~€8 |
| **Total** | **~€50** |

Comparable commercial solution with monitoring and remote control: barely exists, would cost many times more.

---

## Installation

### Heating Rings

1. Open the ring
2. Place around the valve or pipe
3. Close velcro
4. Run cable to controller terminal block

Time per ring: under one minute.

### Controller

1. Mount in accessible location in engine room
2. Connect 12V supply from distribution panel (fuse with 10A)
3. Connect ring cables to terminal block
4. Place DS18B20 sensor
5. Power on → WiFiManager AP opens
6. Connect with phone, configure WiFi + MQTT
7. Done

### BoatOS Integration

BoatOS automatically detects the MQTT topics. Create a dashboard widget, done.

---

## MQTT Topics

```
boat/heating/temperature/outside  → current outside temperature
boat/heating/status/ring1         → 0/1 (off/on)
boat/heating/status/ring2         → 0/1
boat/heating/status/ring3         → 0/1
boat/heating/status/ring4         → 0/1
boat/heating/mode                 → auto/manual/off

boat/heating/cmd/threshold        → set threshold
boat/heating/cmd/ring1            → on/off/auto
boat/heating/cmd/mode             → auto/manual/off
```

---

## Directory Structure

```
ValveHeater/
├── README.md
├── README_DE.md
├── hardware/
│   ├── stl/
│   │   ├── ring-dn15-left.stl
│   │   ├── ring-dn15-right.stl
│   │   ├── ring-dn20-left.stl
│   │   ├── ring-dn20-right.stl
│   │   ├── controller-housing.stl
│   │   └── controller-lid.stl
│   ├── schematic/
│   │   └── controller-schematic.pdf
│   └── bom.md
├── firmware/
│   └── valveheater-controller/
│       ├── valveheater-controller.ino
│       └── config.json.example
└── docs/
    ├── installation.md
    ├── configuration.md
    └── troubleshooting.md
```

---

## 3D Printing Notes

**Recommended material:** ASA (heat resistant up to ~95°C, UV resistant)

**Alternative:** PETG (easier to print, sufficient for normal operation)

**Do not use:** PLA (softens at ~60°C – too close to operating temperature)

Print parameters and layer orientation in `hardware/stl/README.md`.

---

## Compatibility

- Works standalone without BoatOS
- With BoatOS: full dashboard integration
- Any boat with 12V onboard power

---

## License

**MIT License** – free to use, modify, distribute, including commercially.

---

## Part of the Series

**Logbook Without Posing** – Volume 6: The Valve Heater

> *"Made by hand means knowing what's inside and keeping it affordable."*

📖 [Book series on Amazon](https://www.amazon.com/s?k=logbook+without+posing) · 🔧 [BoatOS](https://github.com/bigbrainlabs/BoatOS) · ⚡ [BoatOpenIO](https://github.com/bigbrainlabs/BoatOpenIO)
