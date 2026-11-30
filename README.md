# CubeSat-Style Telemetry and Fault Management

An ESP32-based telemetry and fault-management firmware project.
The ESP32 reads sensors, sends framed telemetry packets with CRC-16,
detects faults, changes operating modes, and communicates with a
Python ground station.

## Status

Week 1: ESP32 bring-up — in progress

## Planned features

- ESP32 sensor reading
- CRC-16 protected telemetry packets
- `BOOT`, `NOMINAL`, `DEGRADED`, and `SAFE` operating modes
- Fault flags and recovery behavior
- Hardware watchdog
- Python ground station with CSV logging
- Fault-injection tests

## Repository structure

- `firmware/` — ESP32 Arduino sketches and flight-style firmware
- `ground_station/` — Python serial receiver, parser, and CSV logger
- `docs/` — Packet format, mode state machine, and test notes
- `tests/` — Fault-injection and verification scripts/logs

## Current milestone (Week 1)

- [ ] ESP32 toolchain working
- [ ] Onboard LED blinking
- [ ] Serial output verified

## How to run

1. Open `firmware/blink_serial/blink_serial.ino` in Arduino IDE.
2. Select your ESP32 board (e.g., `ESP32 Dev Module`) and serial port.
3. Upload the sketch.
4. Open Serial Monitor at `115200` baud.

## Safety

Use USB power for development.
Do not use 18650 lithium-ion cells without proper protection.
