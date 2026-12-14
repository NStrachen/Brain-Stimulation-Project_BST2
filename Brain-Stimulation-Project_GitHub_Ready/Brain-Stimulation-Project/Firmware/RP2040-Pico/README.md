# RP2040 Pico Firmware

This directory contains the Raspberry Pi Pico firmware for the four-channel temporal interference (TI) research prototype. Each daughter-card controller receives configuration information from the ESP32 motherboard and implements digital waveform generation for low-voltage laboratory evaluation.

## Directory Structure

| Folder | Description |
| --- | --- |
| `pico1` | Channel 1 firmware |
| `pico2` | Channel 2 firmware |
| `pico3` | Channel 3 firmware |
| `pico4` | Channel 4 firmware |

Each folder is intended to contain a separate channel-specific firmware project. The source reviewed for this documentation is the Channel 1 version; the other three channel configurations have not been independently verified.

## Firmware Architecture

The firmware uses the RP2040's two processor cores to separate communication and housekeeping from time-sensitive waveform processing.

- **Core 0:** Handles I2C communication, command state, amplitude-envelope updates, heartbeat monitoring, watchdog servicing, USB diagnostic logging and channel identification LED updates.
- **Core 1:** Handles direct digital synthesis (DDS), lookup-table processing and communication with the external AD5063 DAC during isolated low-voltage bench evaluation.

The DDS implementation uses a 32-bit phase accumulator and 4,096-entry waveform lookup tables. The reviewed source defines sine, square, and triangle waveform types. Their presence in the firmware does not establish validated analog waveform performance.

## Source Files

| File | Description |
| --- | --- |
| `main.c` | Main application, dual-core execution, diagnostics and fault handling |
| `config.h` | Board-specific configuration and nominal firmware parameters |
| `dds_math.h` | Fixed-point waveform and amplitude-envelope calculations |
| `dds_state.h` | Shared command state and fault definitions |
| `dds_tables.c` / `dds_tables.h` | Waveform lookup tables and waveform type definitions |
| `i2c_slave.c` / `i2c_slave.h` | I2C command reception and status reporting |
| `spi_dac.c` / `spi_dac.h` | External DAC communication driver |
| `CMakeLists.txt` | Pico SDK project and build configuration |
| `pico_sdk_import.cmake` | Pico SDK import script |

## Communication and Diagnostics

The ESP32 acts as the central controller, while the Pico firmware receives commands and reports requested settings and fault status over I2C. The onboard LED provides channel identification through a repeating blink pattern. It is not an indication that an analog output is active or safe.

The firmware includes heartbeat timeout handling, sample-timing fault detection, and an RP2040 watchdog. These are software diagnostic and shutdown mechanisms, not independently validated medical-device safety controls.

## Development Environment

The supplied CMake configuration targets the original Raspberry Pi Pico (RP2040), with Pico SDK 2.3.1 specified in the VS Code integration settings. The project uses C/C++, CMake, the Pico SDK, and an ARM embedded toolchain. USB standard I/O is enabled for diagnostic logging.
