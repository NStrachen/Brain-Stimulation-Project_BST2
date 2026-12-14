# KiCad PCB Design

This directory contains the KiCad schematics and PCB layouts developed for the portable four-channel temporal interference (TI) brain stimulation prototype.

## Directory Structure

| Folder / File | Description |
|---|---|
| `motherboard(updated)` | Central control board containing the ESP32, communication interfaces, voltage regulation, and DAC circuitry. |
| `DaughterCards(updated)` | Individual channel boards containing signal conditioning, voltage references, power conversion, and current generation circuitry. |
| `Howland(updated)` | Standalone Howland current pump design used for development and validation. |
| `BoostStage_BrainStim.zip` | Power conversion circuit developed to supply the required high-voltage rails. |

## Design Specifications

- Four independently controlled stimulation channels.
- Frequency range: 500 Hz–30 kHz.
- Target output current: up to 5 mA per channel, subject to load impedance and voltage compliance.
- ±32 V supply rails for the Howland current pumps.
- Second-order Sallen-Key low-pass filter for signal conditioning.
- Buffered 1.25 V reference for bidirectional current generation.
- ESP32 and RP2040-based control architecture.

## Opening the Files

1. Download or clone this repository.
2. Open the corresponding `.kicad_pro` file in KiCad.
3. Open the schematic (`.kicad_sch`) or PCB layout (`.kicad_pcb`).
4. Ensure that all required symbol and footprint libraries are available.

## Important Notes

The hardware is an engineering research prototype intended for controlled laboratory testing. It has not been certified for clinical or human use. Verify component placement, power connections, isolation, and electrical characteristics before operation.
