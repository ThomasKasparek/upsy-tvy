# Quick Start Guide

Get your Vevor TV Lift working with Home Assistant in 15 minutes!

## What You Need

- ✅ Vevor TV Lift with keypad
- ✅ [Upsy Desky](https://upsy-desky.tjhorner.dev/) board (or ESP32)
- ✅ RJ45 cable (comes with Vevor)
- ✅ Home Assistant with ESPHome add-on
- ✅ WiFi network

## Step 1: Hardware Setup (2 minutes)

### Using Upsy Desky (Recommended)
1. Unplug Vevor keypad from lift
2. Plug keypad cable into Upsy Desky RJ45 jack
3. Power the Upsy Desky via USB

### Using Generic ESP32
See wiring table in [README.md](README.md#wiring)

## Step 2: Create Configuration (3 minutes)

1. **In Home Assistant, go to:** Settings → Add-ons → ESPHome → Open Web UI

2. **Click:** `+ NEW DEVICE` → `CONTINUE`

3. **Name it:** `upsy-tvy` → `NEXT`

4. **Select:** `ESP32` → `SKIP`

5. **Click:** `EDIT` on your new device

6. **Replace contents with:**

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
  ap:
    ssid: "TV Lift Fallback"
    password: "vevor12345678"

captive_portal:

api:

ota:
  - platform: esphome

web_server:
  port: 80

button:
  - platform: restart
    name: "Restart"
```

7. **Click:** `SAVE`

## Step 3: Add WiFi Credentials (1 minute)

1. **Click:** `SECRETS` (top right)
2. **Add:**
```yaml
wifi_ssid: "YourWiFiName"
wifi_password: "YourWiFiPassword"
```
3. **Click:** `SAVE`

## Step 4: Install to Device (5 minutes)

1. **Click:** `INSTALL` on your device
2. **Choose:** `Plug into this computer`
3. **Connect** ESP32 via USB
4. **Select** the USB port
5. **Wait** for installation (3-5 minutes)

## Step 5: Test It! (2 minutes)

1. **In Home Assistant:**
   - Go to Settings → Devices & Services
   - Find "TV Lift" device
   - Click on it

2. **Try the buttons:**
   - Press `Adjust Up` - lift should move up
   - Press `Adjust Stop` - lift should stop
   - Press `Adjust Down` - lift should move down

3. **Check height sensor:**
   - Move the lift
   - Watch "Height" update in real-time

## Step 6: Set Presets (2 minutes)

1. **Move lift to desired position 1**
2. **Press:** `Set Preset 1`
3. **Move to position 2**
4. **Press:** `Set Preset 2`
5. **Repeat for positions 3 and 4**

Now try `Preset 1` button - lift goes to position 1! 🎉

## Next Steps

### Add Voice Control

**Alexa:**
```yaml
# In Home Assistant configuration.yaml
alexa:
  smart_home:
```

Then say: *"Alexa, turn on TV Lift Up"*

**Google Home:**
```yaml
# In Home Assistant configuration.yaml
google_assistant:
```

Then say: *"Hey Google, activate TV Lift Preset 1"*

### Create Automations

**Example: Raise TV at 7 PM**
```yaml
automation:
  - alias: "Movie time"
    trigger:
      platform: time
      at: "19:00:00"
    action:
      service: button.press
      target:
        entity_id: button.tv_lift_preset_2
```

### Adjust Height Reading

If sensor doesn't match actual height:

1. Go to device in Home Assistant
2. Find `Height Offset`
3. Add or subtract difference
4. Example: Sensor = 95cm, Actual = 100cm → Set offset to +5

## Troubleshooting

### "Can't connect to device"
- Check WiFi credentials in secrets
- Check ESP32 is powered on
- Try the fallback AP: "TV Lift Fallback" / "vevor12345678"

### "Buttons don't move lift"
- Check RJ45 cable connection
- Verify GPIO pins in config (17 and 16 for Upsy Desky)
- Check logs for debug information

### "No height reading"
- Move the lift to generate data
- Check logs for "Height data: 55 AA..."
- Verify RX pin (GPIO 16)

### Need More Help?

- 📖 [Full documentation](README.md)
- 🐛 [Report issues](https://github.com/ThomasKasparek/upsy-tvy/issues)
- 💬 [Ask questions](https://github.com/ThomasKasparek/upsy-tvy/discussions)

## Success! 🎉

Your TV lift is now smart! You can:
- Control from anywhere via Home Assistant app
- Set schedules and automations
- Use voice commands
- Monitor height in real-time

Enjoy your automated TV lift!
