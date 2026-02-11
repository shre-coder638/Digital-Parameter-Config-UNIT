# OLED I2C Demo — Arduino (CLion)

Project demo: initialize a 128x64 SSD1306 I2C OLED and print lines from `src/main.cpp`.

## Using CLion
- Open the project in `CLion` and use PlatformIO plugin (recommended) or an external `arduino-cli` toolchain.
- Build and upload via PlatformIO tasks or run `arduino-cli` from the terminal configured in CLion.

## Version of IDE
- Tested with `CLion 2025.3.2` on Windows.

## Code overview
- Main source: `src/main.cpp`
- Behavior summary:
  - Initializes `Serial` at 9600 baud.
  - Initializes the `Adafruit_SSD1306` SSD1306 OLED over I2C (`0x3C`).
  - Clears display, sets text size/color, prints three lines and calls `display.display()`.
  - `loop()` is empty (single draw during `setup()`).

## Libraries / Dependencies
- Arduino core for target board.
- Built-in: `Wire`.
- Adafruit:
  - `Adafruit GFX Library`
  - `Adafruit SSD1306`
  - `Adafruit BusIO` (dependency)
- Installable via PlatformIO library registry or `arduino-cli`:
  - Example: `arduino-cli lib install "Adafruit SSD1306" "Adafruit GFX Library" "Adafruit BusIO"`

## Components used with OLED
- `Arduino Uno R4` (or compatible board)
- SSD1306 128x64 I2C OLED module (default I2C address `0x3C`)
- USB cable, jumper wires, breadboard (optional)

Wiring (I2C):
- `SDA` → board SDA
- `SCL` → board SCL
- `VCC` → module VCC (check 3.3V/5V)
- `GND` → board GND

## Hardware & Software Requirements
- Hardware:
  - `Arduino` board (Uno R4 or compatible)
  - SSD1306 128x64 I2C OLED (0x3C)
  - USB cable, jumper wires
- Software:
  - `CLion 2025.3.2` on Windows
  - PlatformIO plugin for CLion (recommended) or `arduino-cli` + board core
  - Required libraries listed above
- Drivers: USB/serial driver for the board if required

## Author
- Project owner: `shre-coder638` (GitHub)
- Example greeting in code references `Shreyash`

## Quick setup checklist
1. Install `CLion 2025.3.2`.
2. Install PlatformIO plugin or `arduino-cli`.
3. Install board core for your Arduino.
4. Install Adafruit libraries.
5. Build and upload from CLion (PlatformIO) or using `arduino-cli`.