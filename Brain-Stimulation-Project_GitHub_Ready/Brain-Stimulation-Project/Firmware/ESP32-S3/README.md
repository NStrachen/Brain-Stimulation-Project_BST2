# ESP32-S3 Firmware

This directory contains the motherboard controller firmware for the four-channel brain stimulation research prototype. The ESP32-S3 acts as a communication bridge between a Bluetooth Low Energy (BLE) client and the RP2040 daughter-card controllers. Waveform generation is handled by the RP2040 firmware, not the ESP32-S3.

## Directory Structure

| File | Description |
| `main/main.c` | Application initialization, BLE services, command processing, periodic status polling and heartbeat task. |
| `main/dds_bus.c` | I2C communication and channel status handling. |
| `main/dds_bus.h` | DDS interface declarations, waveform types and status structures. |
| `main/board_config.h` | Board configuration and communication settings. |
| `main/CMakeLists.txt` | ESP-IDF component registration and dependencies. |

## Firmware Architecture

The firmware uses ESP-IDF, FreeRTOS and the NimBLE Bluetooth stack. Incoming BLE messages are placed in a command queue and processed by a separate FreeRTOS task. The DDS bus module handles communication with the daughter cards, while BLE notifications and serial logs provide command responses and diagnostic information.

| Task | Responsibility |
| `command_task` | Processes queued BLE commands and periodically polls tracked channels. |
| `heartbeat_task` | Handles periodic communication keepalive messages for tracked active channels. |
| `host_task` | Runs the NimBLE host stack. |

## Communication and Diagnostics

- BLE advertising name: `BS2-CONFIG`.
- Four daughter-card controllers are represented by the DDS bus interface.
- Channel status includes requested frequency, requested amplitude, waveform selection, enable state and fault flags. These values are not measurements of delivered current.
- Periodic status polling and heartbeat transmission are implemented as separate responsibilities.
- Communication failures are reported through ESP-IDF logging.

## Development Environment

The source uses C and the ESP-IDF build system. The supplied component CMake file declares dependencies on Bluetooth (`bt`), nonvolatile storage (`nvs_flash`) and the I2C driver (`esp_driver_i2c`). A complete ESP-IDF project also requires the project-level build configuration and appropriate SDK settings, which are not included in the reviewed files.
