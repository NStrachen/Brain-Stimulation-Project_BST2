# LTspice Simulations

This directory contains circuit simulations developed to support the design and laboratory validation of the four-channel temporal interference (TI) brain stimulation prototype.

## Directory Structure

| Folder | Description |
|---|---|
| `15_to_3v3(ltspice)` | Buck converter simulation for low-voltage power regulation. |
| `Dac_to_Howland(ltspice)` | Simulation of the analog signal-conditioning and Howland current generation circuitry. |

## Simulation Objectives

The LTspice simulations were developed to evaluate the following design characteristics:

- Voltage regulation and power supply stability.
- DAC signal conditioning and filtering.
- Sallen-Key low-pass filter frequency response.
- Howland current pump output characteristics.
- Output current variation under different resistive loads.
- Voltage compliance and output clipping.
- Circuit transient response and stability.

## Running the Simulations

1. Download or clone this repository.
2. Open the desired `.asc` schematic file using LTspice.
3. Ensure that any required `.lib`, `.sub`, and `.asy` model files are available.
4. Run the corresponding transient or AC analysis.
5. Inspect the voltage and current waveforms using the waveform viewer.

## Simulation Limitations

Simulation results depend on component models, resistor tolerances, supply voltages, and load assumptions. Actual hardware performance may differ due to PCB parasitics, component variations, and other nonideal effects.

Simulation results should be compared against experimental measurements obtained using controlled laboratory test loads.
