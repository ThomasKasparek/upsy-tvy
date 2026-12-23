# Upsy-Tvy: Vevor TV Lift ESPHome Integration

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![ESPHome](https://img.shields.io/badge/ESPHome-2026.x-blue.svg)](https://esphome.io/)

ESPHome package for controlling Vevor TV lifts using an ESP32 with Home Assistant integration. Provides full control of lift movement, presets, height monitoring, and configuration via a clean Home Assistant interface.

## Features

✅ **Full Lift Control**
- Up, Down, Stop commands
- 4 preset positions (recall and set)
- Real-time height monitoring

✅ **Smart Configuration**
- Compile-time unit selection (`cm` or `in` via `height_units` substitution)
- Min/Max height limits
- Installation offset adjustment

✅ **Home Assistant Ready**
- Native ESPHome integration
- Voice control support
- Automation friendly
- Web interface included

## Hardware

### Recommended Hardware

**[Upsy Desky](https://upsy-desky.tjhorner.dev/)** - ESP32-based controller with RJ45 connectors
- Designed for standing desk control, works perfectly with Vevor lifts
- Direct RJ45 connection to Vevor control cable
- Open-source hardware design
- Pre-configured GPIO mapping

### Compatible Hardware

Any ESP32 board with UART pins can be used:
- Generic ESP32 DevKit
- ESP32-WROOM-32
- Custom ESP32 designs

### GPIO Requirements

| Function | GPIO Pin | Description |
|----------|----------|-------------|
| TX (Command) | 17 | Send commands to lift |
| RX (Height) | 16 | Receive height data from lift |
| Status LED | 23 | Optional status indicator |

## Wiring

### Vevor Keypad Connector (RJ45)

| RJ45 Pin | Wire Color | Function | ESP32 GPIO |
|----------|------------|----------|------------|
| 1 | Red | RxD_3 (Alt) | 18 (not used) |
| 2 | Yellow | TxD | 16 (RX) |
| 3 | White | Ground | GND |
| 4 | Green | RxD | 17 (TX) |
| 5 | Black | 5V | 5V |
| 6 | - | Unused | 19 |
| 7 | - | Unused | 21 |
| 8 | Brown | TxD_3 (Alt) | 22 (not used) |

**Note:** With the Upsy Desky, simply connect the Vevor keypad cable to the RJ45 jack - no wiring required!

## Installation

### Method 1: ESPHome Package (Recommended)

1. **Create your device configuration** (e.g., `upsy-tvy.yaml`):

```yaml
substitutions:
  device_name: upsy-tvy
  friendly_name: TV Lift
  height_units: "cm"  # "cm" or "in"
  tx_pin: "17"
  rx_pin: "16"
  status_led_pin: "23"

esphome:
  name: ${device_name}
  friendly_name: ${friendly_name}
  name_add_mac_suffix: true

# Import the Vevor TV Lift package
packages:
  vevor_tv_lift:
    url: https://github.com/ThomasKasparek/upsy-tvy
    ref: main
    files: [vevor-tv-lift.yaml]
    refresh: 1d

esp32:
  board: esp32dev
  framework:
    type: esp-idf

logger:
  level: INFO
  baud_rate: 0

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
```

2. **Add secrets** to `secrets.yaml`:

```yaml
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"
api_encryption_key: "your-api-key-here"
```

3. **Compile and upload**:

```bash
esphome run upsy-tvy.yaml
```

### Method 2: Standalone Configuration

See [`example.yaml`](example.yaml) for a complete standalone configuration.

## Configuration

### Substitutions

| Variable | Required | Default | Description | Example |
|----------|----------|---------|-------------|---------|
| `device_name` | Yes | — | Unique device name | `upsy-tvy` |
| `friendly_name` | Yes | — | Display name | `TV Lift` |
| `tx_pin` | Yes | — | GPIO for commands | `"17"` |
| `rx_pin` | Yes | — | GPIO for height data | `"16"` |
| `status_led_pin` | Yes | — | GPIO for status LED | `"23"` |
| `height_units` | No | `"cm"` | Display units (`"cm"` or `"in"`). Set at compile time for ESPHome 2026.3+ compatibility. | `"in"` |

### Optional Settings (via Home Assistant)

| Setting | Description | Range (`cm` / `in`) |
|---------|-------------|---------------------|
| Height Min | Minimum safe height | `40–130 cm` / `16–51 in` |
| Height Max | Maximum safe height | `40–130 cm` / `16–51 in` |
| Height Offset | Adjust for TV position | `-50 to +50 cm` / `-20 to +20 in` |

## Usage

### Home Assistant Entities

After installation, the following entities will appear in Home Assistant:

**Buttons:**
- `Adjust Up` - Move lift up
- `Adjust Down` - Move lift down
- `Adjust Stop` - Stop movement
- `Preset 1-4` - Recall saved positions
- `Set Preset 1-4` - Save current position

**Sensors:**
- `Height` - Current height (cm or in)

**Configuration:**
- `Height Min` - Set minimum height
- `Height Max` - Set maximum height
- `Height Offset` - Adjust height reading

### Example Automations

**Voice Control:**
```yaml
automation:
  - alias: "Raise TV for movie night"
    trigger:
      platform: event
      event_type: alexa_actionable_notification
      event_data:
        event_id: raise_tv
    action:
      - service: button.press
        target:
          entity_id: button.tv_lift_preset_2
```

**Time-based:**
```yaml
automation:
  - alias: "Lower TV at bedtime"
    trigger:
      platform: time
      at: "22:00:00"
    action:
      - service: button.press
        target:
          entity_id: button.tv_lift_preset_1
```

**Height-based safety:**
```yaml
automation:
  - alias: "Auto-stop at max height"
    trigger:
      platform: numeric_state
      entity_id: sensor.tv_lift_height
      above: 120
    action:
      - service: button.press
        target:
          entity_id: button.tv_lift_stop
```

## Communication Protocol

### Command Format

All commands are 5 bytes: `55 AA [CMD] [CMD] [CMD]`

| Command | Hex Code | Function |
|---------|----------|----------|
| UP | `55 AA E1 E1 E1` | Move lift up |
| DOWN | `55 AA E2 E2 E2` | Move lift down |
| STOP | `55 AA E3 E3 E3` | Stop movement |
| PRESET 1-4 | `55 AA D1/D2/D3/D7 ...` | Go to preset |
| SET MEMORY 1-4 | `55 AA C1/C2/C3/C4 ...` | Save preset |
| WAKE DISPLAY | `55 AA F0 F0 F0` | Wake keypad |

### Height Data Format

Height packets are 6 bytes: `55 AA [A5/A6] [LOW] [HIGH] [CHKSUM]`

- Byte 2: `A5` = moving up, `A6` = moving down
- Bytes 3-4: 16-bit little-endian raw height value
- Formula: `height_cm = (raw_value / 44.38) + 0.8 + offset`

## Calibration

The height sensor is pre-calibrated for most Vevor lifts. If readings are inaccurate:

1. **Test current readings:**
   - Move lift to a known position
   - Compare sensor reading to a physical measurement
   - Note the difference

2. **Adjust installation offset:**
   - Go to `Installation Offset` setting in Home Assistant
   - Add or subtract the difference
   - Example: Sensor shows 100cm, actual is 105cm → offset = +5.0

3. **Advanced calibration** (if needed):
   - Collect 3-5 data points (raw values vs actual heights)
   - Adjust the formula in `vevor-tv-lift.yaml` line 94
   - Default: `(raw_height / 44.38) + 0.8`

## Troubleshooting

### No Commands Working

**Problem:** Buttons don't control the lift  
**Solution:**
- Verify GPIO 17 is connected to Vevor pin 4 (green wire)
- Check RJ45 cable connection
- Set Debug Level to DEBUG and check logs

### No Height Data

**Problem:** Height sensor shows unknown  
**Solution:**
- Verify GPIO 16 is connected to Vevor pin 2 (yellow wire)
- Move the lift to generate data
- Check logs for "Height data: 55 AA..."

### Physical Keypad Not Working

**Limitation:** ESP32 TX and keypad both use GPIO 17  
**Explanation:**
- Only one device can control the TX line at a time
- Choose ESP32 control OR physical keypad, not both
- Keypad display will still show height
- For keypad control, remove the RJ45 cable and connect keypad directly

### Height Readings Incorrect

**Problem:** Sensor shows wrong height  
**Solution:**
- Use Installation Offset to adjust
- See Calibration section above

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Credits

- **Inspired by:** [Upsy Desky](https://upsy-desky.tjhorner.dev/) by TJ Horner
- **Hardware:** Upsy Desky ESP32 board (open-source hardware)
- **Protocol research:** [Vevor TV Lift Control](https://github.com/yepher/vevor_tv_lift_control) by yepher
- **Community contributions:** Thank you to everyone who helped test and refine this integration!

## License

MIT License - see [LICENSE](LICENSE) file for details

## Support

- **Issues:** [GitHub Issues](https://github.com/ThomasKasparek/upsy-tvy/issues)
- **Discussions:** [GitHub Discussions](https://github.com/ThomasKasparek/upsy-tvy/discussions)
- **ESPHome:** [ESPHome Documentation](https://esphome.io/)
- **Home Assistant:** [Home Assistant Community](https://community.home-assistant.io/)

## Disclaimer

This software is provided as-is. Use at your own risk. Always ensure proper safety measures when controlling motorized equipment. Test thoroughly before regular use.

---

**Enjoy your automated TV lift! 🎉**
