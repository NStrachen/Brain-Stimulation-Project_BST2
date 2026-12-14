# LTspice — Simulation Results

This directory contains screenshots of the LTspice transient simulations for the DAC-to-Howland signal chain and the 15 V-to-3.3 V buck regulator.

| Folder / file | Description |
| `DtoH(res)` | Output current and voltage for different resistive loads at 30 kHz. |
| `DtoH(freq)` | Output current, voltage, and filtered input for different frequencies at a fixed 5 kΩ load. |
| `regulator15To3.3V.png` | Buck regulator startup and load-transient response. |

## 1. Howland Current Pump — Resistance Sweep

### Current accuracy at 30 kHz

The LTspice transient simulation evaluates the output current for resistive test loads. The nominal target is **5 mA peak** (10 mA peak-to-peak).

Current shortfall (mA) = 5 mA − simulated current.

Percentage error = (current shortfall / 5 mA) × 100%.

| Load (kΩ) | Simulated peak current (mA) | Current shortfall (mA) | Error (%) | V(vload) (V) | Waveform |
| 1 | 4.9469 | 0.0531 | 1.06% | 5.046 | Approximately sinusoidal |
| 5.8 | 4.8046 | 0.1954 | 3.91% | 27.963 | Approximately sinusoidal |
| 6 | 4.7963 | 0.2037 | 4.07% | 28.874 | Approximately sinusoidal |
| 7 | 4.1763 | 0.8237 | 16.47% | 29.318 | Visible clipping |

### Observations

- The current shortfall increases from approximately 1.06% at 1 kΩ to 4.07% at 6 kΩ.
- At 7 kΩ, the waveform exhibits visible clipping and the current shortfall increases to 16.47%. This is consistent with limited voltage compliance.
- The filtered input waveform has a positive cursor reading of approximately 2.269 V and is centered near 1.25 V. It is not an additional load-current measurement.
- V(vload) is the simulated node voltage relative to ground and includes the voltage across the 20 Ω series measurement resistor.

## 2. Howland Current Pump — Frequency Sweep

### Current accuracy at a fixed 5 kΩ load

The frequency sweep evaluates the DAC-to-Howland signal chain at **1 kHz, 10 kHz, and 30 kHz**, with a fixed 5 kΩ resistive load and a nominal target of 5 mA peak.

| Parameter | Simulated result |
| Load resistance | 5 kΩ |
| Output current cursor reading | 4.9247 mA |
| Current shortfall | 0.0753 mA |
| Current error | 1.51% |
| V(vload) cursor reading | 24.730 V |
| Filtered input voltage cursor reading | 2.278 V |
| Filtered input midpoint | Approximately 1.25 V |

### Observations

- The current waveforms at all three frequencies remain approximately sinusoidal, with amplitudes close to the nominal 5 mA peak target and no obvious clipping in the displayed traces.
- The filtered input waveforms remain centered near 1.25 V, with similar amplitudes across the three tested frequencies.
- The reported 1.51% current error is calculated from the displayed current cursor reading. The screenshot does not explicitly identify the selected frequency, so this value is not assigned to all three frequencies or treated as a worst-case error.
- The voltage and current cursors are near their positive peaks but are at slightly different times. Separate peak measurements would be needed to quantify the current error at each frequency.

## 3. Buck Regulator — 15 V to 3.3 V

The LT8608 buck regulator simulation evaluates startup and output voltage regulation with a 15 V input and a pulsed load current between 50 mA and 200 mA.

Voltage error (%) = |simulated voltage − 3.3 V| / 3.3 V × 100%.

| Parameter | Value |
|---|---:|
| Input voltage | 15 V |
| Target output voltage | 3.3 V |
| Settled output voltage (cursor reading) | 3.3029 V |
| Settled voltage deviation | +2.87 mV |
| Settled voltage error | 0.087% |
| Peak output voltage | 3.37 V |
| Peak overshoot | 70 mV |
| Percentage overshoot (relative to 3.3 V) | 2.12% |

### Observations

- The output rises toward 3.3 V during startup, with a brief peak of approximately 3.37 V.
- The output reaches the vicinity of its nominal voltage within approximately 0.5 ms, with small transient deviations following load changes.
- The settled cursor reading at approximately 2.394 ms is 3.3029 V, close to the target voltage.
- The peak voltage is based on the reported 3.37 V value; the settled voltage is taken from the simulation screenshot.