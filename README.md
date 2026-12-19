# Sixth Sense — 24 GHz mmWave Rear-Collision Warning System for Cyclists

![ESP32](https://img.shields.io/badge/MCU-ESP32--WROOM--32E-red)
![Radar](https://img.shields.io/badge/Sensor-HLK--LD2451%2024GHz%20FMCW-blue)
![PCB](https://img.shields.io/badge/PCB-Altium%20Designer%20(2--Layer)-green)
![CAD](https://img.shields.io/badge/CAD-SolidWorks%20%7C%20PETG-orange)
![Module](https://img.shields.io/badge/UoM%20ENTC-EN1190-lightgrey)

**Sixth Sense** is a standalone, tactile-first bicycle Advanced Driver Assistance System (ADAS) developed for **EN1190: Engineering Design Project** at the Department of Electronic & Telecommunication Engineering, University of Moratuwa.

The system uses a rear-mounted 24 GHz FMCW millimeter-wave radar to track overtaking vehicles in real time and routes directional warnings to handlebar-mounted Eccentric Rotating Mass (ERM) haptic actuators and indicator LEDs—eliminating the need for visual displays or acoustic alarms.

<p align="center">
  <img width="1536" height="1024" alt="Github_Cover" src="https://github.com/user-attachments/assets/bde24231-53fd-4e80-b457-1d2c3f503a56" />
</p>

**Project Media & Documentation:**
[Field Demonstration Video](https://drive.google.com/file/d/1ffC6w6P3MY6zFnOaW4FhN-ex5IwfBISE/view?usp=drive_link) |
[PCB Functionality Testing](https://drive.google.com/drive/folders/12CS2pHYX-PVSih4xlRxphCRVApFPQM8z?usp=sharing) |
[Final Technical Report](docs/Sixth_Sense_Final_Report.pdf) |
[Final Presentation](docs/Sixth_Sense_Final_Presentation.pdf) |
[Project Pitch](docs/Sixth_Sense_Project_Pitch.pdf)

---

## System Specifications

| Parameter | Specification |
|---|---|
| **Radar Sensor** | Hi-Link HLK-LD2451 (24.00–24.25 GHz ISM FMCW, up to 10 simultaneous targets) |
| **Detection Envelope** | 0–35 m linear rear corridor, ±40° horizontal FOV |
| **Microcontroller** | ESP32-WROOM-32E (Dual-core 240 MHz Xtensa LX6, Wi-Fi/BLE disabled) |
| **Telemetry Interface** | 115200 baud UART (native 3.3 V CMOS logic) |
| **Power Supply** | Removable 2S 18650 Li-Ion pack (7.4 V nominal / 8.4 V peak, 3200 mAh) |
| **Power Regulation** | XL4015 5 V switching buck (~85% efficiency) → TLV1117-33 3.3 V LDO |
| **Estimated Runtime** | ~19.2 hours continuous (2880 mAh usable above 6.2 V cutoff @ 150 mA design draw) |
| **Actuators** | 2× RK-370 ERM DC motors (1 kHz hardware `ledc` PWM) + parallel 5 mm red LEDs |
| **Enclosure Material** | 3D-printed PETG (~80 °C glass transition temperature for outdoor thermal stability) |
| **Total System Mass** | ~385 g (Central Unit: 240 g, Rear Sensor: 65 g, Haptic Units + Harness: 80 g) |

---

## Architecture Overview

To isolate 24 GHz RF sensing from inductive motor switching noise and balance frame weight, the hardware is partitioned into three wired subsystems connected via polarized 2.00 mm JST harnesses:

```text
+--------------------------+   115200 baud UART   +-----------------------------------+
|    Rear Sensor Block     | -------------------> |       Central Control Unit        |
|  HLK-LD2451 24 GHz FMCW  |                      |  ESP32-WROOM-32E (Custom 2L PCB)  |
|   Saddle-rail mounted    | <----- 5.0 V ------- |  2S 18650 -> XL4015 -> TLV1117-33 |
+--------------------------+                      +-----------------+-----------------+
                                                                    |
                                                 1 kHz Hardware PWM (AO3400A MOSFETs)
                                                        +-----------+-----------+
                                                        v                       v
                                            +-----------------------+ +-----------------------+
                                            |   Left Haptic Unit    | |   Right Haptic Unit   |
                                            |  RK-370 ERM + LED     | |  RK-370 ERM + LED     |
                                            |   (Angle > +7 deg)    | |   (Angle < -7 deg)    |
                                            +-----------------------+ +-----------------------+
                                            (Both units fire for direct rear within [-7, +7] deg)
```

| Rear Sensor Block | Central Control Unit | Handlebar Haptic Units |
| :---: | :---: | :---: |
| <img src="media/rear_sensor.jpg" width="260" alt="Rear Sensor Block"> | <img src="media/central_unit.jpg" width="260" alt="Central Control Unit"> | <img src="media/haptic_units.png" width="260" alt="Handlebar Haptic Units"> |
| 90 × 56 × 23 mm, tilt-adjustable saddle-rail mount | 190 × 87 × 37.5 mm, top-tube mounted PCB + battery hub | Clamped beside brake levers for palm tactile + peripheral visual alert |

---

## Hardware & PCB Design

The control board was designed in **Altium Designer** as a 2-layer PCB (schematic, layout, BOM, and Gerber X2 fabrication outputs are located in `hardware/`).

* **Cascaded Power Delivery:** Stepping 8.4 V directly to 5.0 V linearly at 300 mA RF burst loads dissipates ~1.02 W as heat inside a sealed enclosure. An external XL4015 buck converter steps 8.4 V down to 5.0 V for the radar at ~85% efficiency, followed by an onboard TLV1117-33 LDO to deliver a low-ripple 3.3 V rail to the ESP32 and its ADC.
* **Low-Side Motor Switching:** Dual AO3400A N-channel MOSFETs ($V_{gs(th)} \approx 1.4\text{ V}$, 5 A continuous rating) saturate cleanly from 3.3 V GPIO pins (`IO26`, `IO27`) to drive the 300 mA RK-370 motors.
* **Circuit Protection:** SS34 Schottky flyback diodes clamp inductive back-EMF across both motor channels, ESD5Z3.3T1G TVS diodes guard user-facing UART/button lines, and an RGEF500 resettable PPTC fuse protects the main 8.4 V screw-terminal input.
* **Battery Telemetry:** A 20 kΩ / 10 kΩ voltage divider scales the 2S pack ($V_{adc} = V_{bat}/3$, max 2.8 V at 8.4 V) into `IO34`, triggering a low-battery warning blink below 6.2 V.

### Schematic & Layout

<p align="center">
  <img src="media/pcb/pcb_schematic.png" width="90%" alt="Sixth Sense Main Schematic">
</p>

| PCB 3D View | Top Copper Layer | Bottom Copper Layer |
| :---: | :---: | :---: |
| <img src="media/pcb/pcb_3d_top_view.png" width="270" alt="PCB 3D Top View"> | <img src="media/pcb/pcb_top_layer.png" width="270" alt="PCB Top Layer"> | <img src="media/pcb/pcb_bottom_layer.png" width="270" alt="PCB Bottom Layer"> |

---

## Firmware & Threat Evaluation

Implemented in C++ (`firmware/sixth_sense/sixth_sense.ino`) on Core 1 with Wi-Fi and Bluetooth radios disabled:

* **Non-Blocking UART State Machine:** Parses 115200 baud multi-target frames byte-by-byte (`SYNC_HEADER` → `READ_LENGTH` → `READ_PAYLOAD` → `SYNC_FOOTER`) with zero `delay()` blocking, supervised by a 5-second hardware watchdog (`esp_task_wdt`).
* **Stale-Buffer Purge Tripwire:** If the UART FIFO exceeds 512 bytes under heavy traffic, the buffer is immediately flushed and resynchronized to the newest frame header.
* **Spatial & Velocity Classification:**

| Condition | Classification | Haptic Output |
|---|---|---|
| Closing speed `< 5 km/h` | Ignored (road clutter / bumps) | Off |
| Closing speed `5–9 km/h` | Level 1 — Slow Threat | 20% PWM (250 ms pulse) |
| Closing speed `≥ 10 km/h` | Level 2 — Fast Threat | 40% PWM (250 ms pulse) |
| Approach angle `> +7°` / `< -7°` / `[-7°, +7°]` | Left / Right / Center | Left / Right / Both units |

* **Confidence Filter:** Independent per-zone hit counters require 2 consecutive valid frames (`REQUIRED_HITS = 2`) before firing and decrement by 1 (rather than resetting to zero) on single-frame RF dropouts.

### Key Engineering Pivots from Field Testing

1. **Abandoning Time-to-Collision (TTC) for Absolute Velocity:** Initial road tests showed curved plastic motorcycle fairings exhibit a low 24 GHz Radar Cross Section (RCS), delaying lock-on until close range. Waiting to compute $TTC = d/v$ caused late alerts. Switching to immediate closing-velocity evaluation maximized rider reaction time regardless of detection range.
2. **Replacing Continuous Vibration with Edge-Triggered Pulses:** Continuous actuation during slow urban trailing caused tactile numbness and alarm fatigue. Firmware was redesigned to fire a 250 ms edge-triggered pulse on threat entry or speed escalation, followed by a 1-second periodic reminder pulse while a vehicle remains trailing.

---

## Mechanical Design & Final Prototype

All enclosures and mounting brackets were modeled in **SolidWorks** (`mechanical/solidworks/`) and 3D-printed in PETG with M3 heat-set inserts and stainless-steel fasteners.

| Exploded Assembly | Engineering Drawings |
| :---: | :---: |
| <img src="media/exploded.png" width="420" alt="Exploded CAD Assembly"> | <img src="media/drawings.png" width="420" alt="SolidWorks Engineering Drawings"> |

<p align="center">
  <img src="media/final_prototype.png" width="85%" alt="Sixth Sense Final Prototype Mounted on Bicycle">
</p>

---

## Repository Structure

```text
Sixth_Sense/
├── docs/                           # Final report, presentation deck, project pitch
├── firmware/
│   └── sixth_sense/                # ESP32 Arduino C++ firmware (sixth_sense.ino)
├── hardware/
│   ├── altium/                     # Altium project, schematic (.SchDoc), PCB (.PcbDoc)
│   └── fabrication/
│       ├── bom/                    # Final PCB Bill of Materials (CSV)
│       └── gerbers/                # Gerber X2 fabrication & drill files
├── mechanical/
│   └── solidworks/                 # SolidWorks assemblies, parts, drawings, STEP models
├── media/                          # Prototype photos, CAD renders, and PCB views
│   └── pcb/
├── simulation/
│   └── ltspice/                    # LTspice circuit simulation schematic (.asc)
├── .gitignore
└── README.md
```

---

## Future Improvements (v2 Roadmap)

* **Integrated 2S USB-C BMS:** Replace the removable 18650 sled with onboard 2S charge/protection circuitry and a sealed USB-C port.
* **BLE Radar Profile:** Enable Bluetooth Low Energy on Core 0 to broadcast standard cycling radar telemetry to existing head units alongside haptic alerts.
* **Full SMD Consolidation:** Integrate the buck regulator IC and USB-to-UART bridge directly onto the main PCB to shrink the central enclosure footprint.

---

## Team — Group Sixth Sense

| Member | Index | Contributions |
|---|---|---|
| **H.R.A.I. Jayasinghe** *(Team Lead)* | 240275K | System Architecture, Schematic & PCB Design, Component Selection, Soldering, Testing & Debugging, Documentation |
| **T.U. Dambarage** | 240082P | Schematic Design, Rear & Central Enclosures, Algorithm Optimization, Firmware, Testing & Debugging, Documentation |
| **S.N. Jayasooriya** | 240284L | Schematic & PCB Design, Sensor & Hardware Debugging, Firmware, Testing & Debugging, Documentation |
| **A.Y.D. Perera** | 240495J | Schematic Design, Haptic & Central Enclosures, Component Procurement, Soldering, Testing & Debugging, Documentation |

<p align="center">
  <img src="media/team_sixth_sense.png" width="380" alt="Team Sixth Sense">
  <br>
  <sub>Left to right: A.Y.D. Perera, H.R.A.I. Jayasinghe, T.U. Dambarage, S.N. Jayasooriya</sub>
</p>