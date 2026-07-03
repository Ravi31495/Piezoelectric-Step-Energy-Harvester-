# Changelog

All notable changes to the **Arduino Footstep Generator** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Planned
- Energy calculation (Power & Energy over time)
- Data logging (SD card / EEPROM)
- Wireless monitoring via Bluetooth or Wi-Fi
- Improved noise filtering for more accurate step detection

## [1.0.0] - 2026-07-03

### Added
- Initial working prototype: `FootstepGenerator.ino`
- Footstep detection via piezoelectric sensor on analog pin A0
- Step counting logic with LED indication per detected step
- Real-time generated-voltage calculation and display
- 16×2 I2C LCD integration for live step count and voltage readout
- Breadboard prototype tested on a 2×18650 Li-ion battery power source — see [`RESULTS.md`](RESULTS.md)
- Project documentation (`README.md`)

[Unreleased]: #
[1.0.0]: #
