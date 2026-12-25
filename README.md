<p align="center">
  <img src="docs/images/studio-jan-logo.png" alt="Studio Jan logo" width="360">
</p>

<h1 align="center">STUDIO JAN Multi Effect Guitar Pedal</h1>

A multi-effects guitar pedal you control with your foot's *movement* rather than a rocker treadle. A battery-powered gesture controller sits inside a foot pedal on a ball joint (no cables), and streams motion over Bluetooth Low Energy to an effects unit built around a Daisy Seed.
Designed for the amazing guitarist Jan Satorras from Barcelona, Spain.

> **Status: Work in progress.** Hardware revision 1.0 PCBs have been designed and manufactured (JLCPCB). **No firmware has been written yet.** This repo currently holds the hardware design files and the project plan.

| Effects unit PCB | Gesture controller PCB |
|:---:|:---:|
| ![Effects unit PCB render](docs/images/effects-unit-pcb.png) | ![Gesture controller PCB render](docs/images/gesture-controller-pcb.png) |

## The idea: a stage with three players

The work is split by job, like a band on stage:

| Role | Hardware | Job |
|---|---|---|
| 🎤 **The singer** | Raspberry Pi Pico 2 W + M5Stack 6-axis IMU (gesture controller) | Reads foot motion and sends it over BLE |
| 🎸 **The band** | Daisy Seed 3 (effects unit) | Real-time audio DSP: runs the effects |
| 🎛️ **The stage manager** | Raspberry Pi Pico 2 W (effects unit) | Receives BLE, drives the touch display, handles MIDI, tells the band what to do |

```
 ┌───────────────────────┐   BLE    ┌─────────────────────────── Effects unit ──────────────────────────┐
 │  Gesture controller   │ ───────► │  Pico 2 W  ──I2C──►  Daisy Seed 3  ◄── Guitar in                  │
 │  Pico 2 W + 6-axis IMU│          │  (stage      │        (DSP)         ──► Audio out                 │
 │  LiPo powered, in a   │          │   manager)   ├─ 3.5" capacitive touch LCD                          │
 │  ball-jointed pedal   │          │              └─ MIDI in / MIDI out (opto-isolated)                 │
 └───────────────────────┘          └────────────────────────────────────────────────────────────────────┘
```

## Hardware

### Gesture controller (transmitter)
- Raspberry Pi Pico 2 W, plugged into 2.54 mm headers
- M5Stack 6-axis IMU on the 4-pin PH connector (I²C0, 5 V)
- Single-cell LiPo with on-board charging (TP4056, charge/standby LEDs) and a 5 V boost (MT3608B) feeding the Pico's VSYS
- Power switch, reset button, UART header (TX/RX) for debugging
- Spare GPIO broken out on headers

### Effects unit (receiver)
- Raspberry Pi Pico 2 W and Daisy Seed 3 on socketed headers
- 9 V DC input (barrel jack or screw terminal) with reverse-polarity protection, fuse, and a 5.1 V buck regulator (MT2492); separate filtered feeds for the Pico and the Daisy
- Audio input stage (TL072, gain ×10) and output stage (OPA1652 buffer, 20 kHz Butterworth low-pass, volume pot), with ESD/TVS protection
- 3PDT footswitch wiring for true bypass plus an "effect on" LED
- MIDI in (6N137 opto-isolator) and MIDI out (isolated 5 V via B0505S DC-DC)
- Header for a 3.5" capacitive touch IPS LCD
- Prototyping areas and many test points, for a multiplexer or anything else that turns out to be needed

### Design files

| | Schematic | Gerbers | BOM | Pick & place |
|---|---|---|---|---|
| Effects unit | [PDF](hardware/receiver/Schematic_Gesture-Control-Pedal-Effect-Receiver-v1_2026-11-07.pdf) | [zip](hardware/receiver/Gerber_Gesture-Control-Pedal-Effect-Receiver-PCB_Gesture-Control-Pedal-Effect-Recei_2026-11-07.zip) | [csv](hardware/receiver/BOM_Gesture-Control-Pedal-Effect-Receiver-v1_2026-11-07.csv) | [csv](hardware/receiver/PickAndPlace_PCB_Gesture-Control-Pedal-Effect-Receiver-v1_2026-11-07.csv) |
| Gesture controller | [PDF](hardware/transmitter/Schematic_Gesture-Control-Pedal-Effect-Transmitter-v1_2026-11-07.pdf) | [zip](hardware/transmitter/Gerber_Gesture-Control-Pedal-Effect-Transmitter-v1_2026-09-24.zip) | [csv](hardware/transmitter/BOM_Gesture-Control-Pedal-Effect-Transmitter-v1_2026-09-24.csv) | [csv](hardware/transmitter/PickAndPlace_Gesture-Control-Pedal-Effect-Transmitter-v1_2026-09-24.csv) |

The gesture controller also has `-SMD` BOM and pick-and-place variants for SMD-only assembly. Schematics were drawn in EasyEDA.

## Pedal case

![The Studio Jan pedal case](enclosure/images/01-overview.png)

A 3D-printed case with the electronics on the left and the foot pedal on the right, on a metal ball joint. The gesture controller, motion sensor and battery are inside the foot pedal. It is designed around the rev 1.0 boards and **has not been printed or tested yet**.

- [Case README](enclosure/README.md): every part, why it is made that way, printing, wiring and assembly.
- [Interactive floorplan](enclosure/floorplan.html): download it, open it in a browser and click any part.
- [Build files](enclosure/build-files/): STL and 3MF print files, a STEP file, the parts list and the template for the rubber sole.

## Roadmap

- [x] Concept and role split
- [x] Schematics and PCB layout (rev 1.0)
- [x] PCBs manufactured
- [ ] Assemble and bring up both boards (power rails first)
- [ ] Gesture controller firmware: read IMU, BLE peripheral
- [ ] Effects unit firmware, stage manager: BLE central, display UI, MIDI
- [ ] Effects unit firmware, band: Daisy Seed audio path and first effects
- [ ] Pico ↔ Daisy link
- [ ] Gesture → effect-parameter mapping and calibration
- [ ] Pedal enclosure and ball-joint mount
  - [x] Case and ball-joint mount designed ([enclosure](enclosure/README.md))
  - [ ] Case printed and tested

## Repository layout

```
docs/images/   Board renders
hardware/
  receiver/    Effects unit: schematic, Gerbers, BOM, pick & place
  transmitter/ Gesture controller: schematic, Gerbers, BOM, pick & place
enclosure/     Pedal case: README, interactive floorplan, pictures
  build-files/ Print files, CAD file, BOM, rubber sole template
firmware/      (not started)
```

## Known notes on rev 1.0

- The effects unit has several "inject" points and optional parts (e.g. the optional input coupling section, marked *NOT ASSEMBLED* on the schematic) for experimenting with the audio path.
- The MIDI-out pull-up (R15) can be lowered if the line is too weak, as noted on the schematic.

## License

[MIT](LICENSE) © 2026 [MindFarter](https://github.com/MindFarter)
