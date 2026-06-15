# Skill: obd2_rpi

OBD2 reader for Raspberry Pi with SSD1306 OLED display (SPI).

See `skills/obd2_rpi.md` for the full skill reference.

## Quick Reference

```bash
# Build
cmake -S . -B build && make -C build -j$(nproc)

# Run
./bin/obd2_rpi 00:1D:A5:07:23:6E /dev/spidev0.0 25 17

# Install deps
sudo apt install -y build-essential cmake libbluetooth-dev libgpiod-dev bluez
```

## Architecture

3 threads: main (keyboard+log), OBD poll (800ms), display refresh (400ms).
7 OLED pages: MAIN, ENGINE, FUEL, O2, GM, DTC, DEBUG.

## Key Patterns

- VehicleData struct protected by mutex for thread-safe sharing
- PIDRegistry centralizes all OBD2 PID definitions
- OBD2Config loads from file or CLI args
- SSD1306 SPI via libgpiod (DC=GPIO25, RES=GPIO17)

## Adding a PID

1. Add method to `ELM327` in `elm327.hpp`/`elm327.cpp`
2. Register in `PIDRegistry::loadStandard()` in `pid.cpp`
3. Add field to `VehicleData` in `obd2_rpi/types.hpp`
4. Read in `obdPollThread()` in `main.cpp`
5. Render in `oled_display.cpp` page function
