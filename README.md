# 5 V Regulated DC Power Supply (PCB Design in KiCad)

A through-hole PCB that converts a low-voltage AC input into a steady **5 V DC** output, using a bridge rectifier, filter capacitors and an LM7805 voltage regulator. An LED shows when the output is on.

![Bottom copper layout, viewed from the copper side](images/bottom_copper.png)

## Overview

Most electronic circuits (sensors, microcontrollers, logic ICs) need a stable DC voltage, but a transformer gives AC. This board does the conversion. I designed the PCB layout in KiCad and generated the Gerber files for manufacturing.

## Features

- Fixed 5 V DC output (LM7805)
- Full-wave bridge rectifier built from four 1N4007 diodes
- Power indicator LED
- Through-hole parts, easy to solder by hand
- Wide 1.27 mm tracks, all routed on the bottom layer
- Component labels and polarity marks on the copper side

## How It Works

```
AC input (J1) → Bridge rectifier → Filter (C1) → LM7805 → C2 → 5 V output (J2)
                  D1 to D4                                  └→ R1 + LED (D5)
```

1. **Input (J1):** low-voltage AC comes in, for example from a step-down transformer.
2. **Rectification (D1–D4):** the bridge flips the negative half of the AC wave, giving pulsating DC.
3. **Filtering (C1, 2200 µF):** stores charge and smooths the pulses.
4. **Regulation (U1, LM7805):** holds the output at 5 V even when the input or load changes.
5. **Output capacitor (C2, 10 µF):** reduces noise and helps with sudden load changes.
6. **Indicator (R1 + D5):** the LED lights up when 5 V is present. R1 limits its current.

## Components

| Ref | Part | Value | Qty |
|---|---|---|---|
| D1–D4 | Rectifier diode | 1N4007 | 4 |
| C1 | Electrolytic capacitor | 2200 µF (25 V or higher recommended) | 1 |
| C2 | Electrolytic capacitor | 10 µF (16 V or higher recommended) | 1 |
| U1 | Voltage regulator, TO-220 | LM7805 | 1 |
| R1 | Resistor | 330 Ω | 1 |
| D5 | LED, 5 mm | Any colour | 1 |
| J1, J2 | Pin header, 1×2, 2.54 mm | Input and output | 2 |

## Connections

| Connector | Pin 1 | Pin 2 |
|---|---|---|
| J1 (input) | AC | AC (either way round) |
| J2 (output) | +5 V | GND |

**Recommended input:** 9 V to 12 V AC.

## PCB Specifications

| Item | Detail |
|---|---|
| Board size | About 77 × 50.5 mm |
| Layers | 2-layer file, tracks on the bottom only |
| Thickness | 1.6 mm, FR4 |
| Track width | 1.27 mm |
| Mounting | Through-hole |
| Tool | KiCad 10.0.1 |

## Repository Contents

```
├── README.md
├── images/
│   └── bottom_copper.png
├── gerber of power supply circuit/   # Manufacturing files
├── kicadpractice-1.kicad_pcb         # PCB layout
└── kicadpractice-1.kicad_pro         # KiCad project
```

## Getting Started

1. Clone or download this repository.
2. Open `kicadpractice-1.kicad_pro` in KiCad 10 or later.
3. Solder low parts first (resistor, diodes), then headers, LED, capacitors and regulator.
4. Check the polarity of the diodes, electrolytic capacitors and LED.
5. Apply AC to J1 and confirm about 5 V at J2 with a multimeter before connecting a load.

## Safety

- **Never connect mains (230 V) directly to J1.** Use a properly insulated step-down transformer or adapter.
- The LM7805 gets hot at higher loads. Add a heatsink if drawing more than a few hundred milliamps.

## Future Improvements

- Small ceramic capacitors (0.33 µF input, 0.1 µF output) close to the regulator
- Fuse and power switch on the input
- Screw terminals instead of pin headers
- Mounting holes and a ground copper pour

## What I Learned

- Creating a PCB layout in KiCad
- Choosing footprints for real components
- Routing a single-sided board with wide power tracks
- Generating Gerber files for fabrication

## Author

**Dharshini**
