<h1 align="center">FCM · LattePanda 2.0</h1>

<p align="center">
  <b>Altium Designer project of the FCM board: LattePanda module, STM32H7, isolated CAN, LoRa radio, 24 V supply</b>
</p>

<p align="center">
  <img alt="Altium Designer" src="https://img.shields.io/badge/Altium%20Designer-PCB-A5915F?logo=altiumdesigner&logoColor=white">
  <img alt="STM32H7" src="https://img.shields.io/badge/MCU-STM32H7-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="Supply" src="https://img.shields.io/badge/Supply-24%20V-E3B341">
  <img alt="Source" src="https://img.shields.io/badge/Source-Altium%20365-A5915F">
</p>

## Overview

The project `FCM_LattePanda_2.0` as downloaded from Altium 365 on 15 November 2026: hierarchical
schematics, the PCB layout, the libraries, the bill of materials, and the board variants.

## Schematic sheets

`Schema.SchDoc` is the top level of the project; it holds the sheet symbols of these sheets:

| Sheet | Content |
|---|---|
| `LattePandaModule.SchDoc` | LattePanda single-board computer module, USB-C |
| `STM32H7.SchDoc` | microcontroller STM32H723ZGT6 |
| `CAN_Transceiver.SchDoc` | CAN bus with the isolated transceiver ISOW1044 |
| `RadioModul.SchDoc` | SX1280 2.4 GHz LoRa radio |
| `USB_UART_Bridge.SchDoc` | USB-to-UART bridge FT232RNL, USB-C |
| `eFuse.SchDoc` | electronic fuse TPS26631 on the input |
| `24to12.SchDoc` | buck converter LMR33640, 24 V to 12 V |
| `24to55to3v3.SchDoc` | buck converters LMR33620, 24 V to 5 V and 3.3 V |

The `*.Harness` files hold the signal harnesses between the sheets. `TopSheet.SchDoc`,
`CM5_Ethernet*.SchDoc`, and `STM32H7wasted.SchDoc` are in the folder but not in the project.

## Repository layout

```
FCM/
├── FCM_LattePanda_2.0.PrjPcb           project (open this in Altium Designer)
├── FCM_LattePanda_2.0.PrjPcbVariants   board variants
├── Schema.SchDoc                       top-level schematic
├── *.SchDoc, *.Harness                 schematic sheets and harnesses
├── PCB1.PcbDoc                         PCB layout
├── FCM_LattePanda.BomDoc               bill of materials
├── FCM.SchLib, FCM.PcbLib              project libraries
├── PassiveComponents.PcbLib, Schlib1.SchLib, Schlib2.SchLib
├── ISOW1044/, ul_PTPS7A9601DSCR/       libraries of single parts
├── Communication_Board.cmp
└── CAMtastic1.Cam                      manufacturing data
```

## Getting started

```bash
git clone git@github.com:alexpopova366/FCM.git
```

Open `FCM_LattePanda_2.0.PrjPcb` in Altium Designer. The Altium files are binary: git stores their
versions but shows no diffs.

## Author

**Aleksandra Popova**
