# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-22

### Changed (Breaking)
- **ESPHome 2026.3+ compatibility:** Removed runtime `Height Units` `select` entity and dynamic `set_unit_of_measurement()` / `get_unit_of_measurement()` calls (removed from ESPHome's C++ entity API in 2026.3.0).
- Replaced runtime unit switching with a compile-time `height_units` substitution (`"cm"` default, or `"in"`), automatically adjusting entity units, slider limits, initial values, and offset step sizes.
- Raised `esphome.min_version` to `"2025.8.0"` for substitution expression support.

### Fixed
- `Height Offset` now converts imperial (`in`) values to centimeters before storing in `installation_offset_cm`.
- Replaced `sprintf` with `snprintf` in UART debug hex formatting.

## [1.0.2] - 2024-11-09

### Changed
- Renamed entities for better alphabetical ordering in UI:
  - "Up/Down/Stop" → "Adjust Up/Adjust Down/Adjust Stop"
  - "Min Height" → "Height Min"
  - "Max Height" → "Height Max"
  - "Installation Offset" → "Height Offset"
- Removed non-functional debug level selector (logger level is now set in configuration)
- Removed Package Version entity (version info available via project metadata)

### Fixed
- Unit conversion now properly updates displayed values when switching between cm/in
- Simplified unit switching logic for better reliability

## [1.0.0] - 2024-11-09

### Added
- Initial release of Vevor TV Lift ESPHome integration
- Full lift control (Up, Down, Stop)
- 4 preset positions (recall and set memory)
- Real-time height monitoring with calibrated sensor
- Unit selection (centimeters/inches)
- Configurable height limits (min/max)
- Installation offset adjustment for precise height readings
- Debug level control (ERROR, WARN, INFO, DEBUG, VERBOSE)
- Home Assistant integration via ESPHome
- Web interface for local control
- Comprehensive documentation
- Example configuration for Upsy Desky hardware
- MIT license
- Communication protocol documentation

### Technical Details
- Baud rate: 9600
- GPIO mapping: TX=17, RX=16
- Height formula: `(raw_value / 44.38) + 0.8 + offset`
- Supports ESP32 with ESP-IDF framework

### Credits
- Inspired by Upsy Desky project by TJ Horner
- Protocol research from Vevor TV Lift Control by yepher
- Community testing and feedback

## [Unreleased]

### Planned Features
- Target height slider (move to specific height)
- Automatic safety stop at min/max limits
- Movement time tracking
- Position memory on power loss
- Multi-language support
- Advanced automation examples
