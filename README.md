# ivation-ac

ESPHome firmware for the Ivation 8500 BTU portable air conditioner (model IVPAC8500W).

The stock TYWE1S (ESP8285) chip has been flashed with ESPHome, replacing the Tuya cloud firmware with local control and OTA updates.

## Hardware

- **Chip:** TYWE1S (ESP8285)
- **UART:** RX → GPIO13, TX → GPIO15, 9600 baud
- **Protocol:** Tuya MCU serial

## Features

- Climate control (cool, dry, fan only, off)
- Fan speed (low, medium, high)
- Current and target temperature
- Sleep mode
- Swing
- Timer (set hours, remaining minutes)
- Temperature unit toggle (°C / °F)
- OTA updates via ESPHome
- Home Assistant integration via native API

## Tuya Datapoints

| DP | Function |
|----|----------|
| 1 | Power (switch) |
| 2 | Target temperature |
| 3 | Current temperature |
| 4 | Mode (0=cool, 1=dry, 2=fan only) |
| 5 | Fan speed (0=low, 1=medium, 2=high) |
| 19 | Temperature unit (0=°C, 1=°F) |
| 101 | Sleep mode |
| 103 | Timer hours (0–24) |
| 104 | Swing |
| 105 | Timer remaining (minutes) |

## Setup

1. Copy `secrets.yaml.example` to `secrets.yaml` and fill in your values.
2. Flash via ESPHome: `esphome run ivation-ac.yaml`
3. Subsequent updates are OTA.

## Secrets

Required entries in `secrets.yaml`:

```yaml
wifi_ssid: "your-ssid"
wifi_password: "your-password"
encryption_key: "your-api-encryption-key"
fallback_password: "your-fallback-ap-password"
```
