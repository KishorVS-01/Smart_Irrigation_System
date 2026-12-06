# 🌱 Smart Irrigation System

An IoT-based smart irrigation system built on the **ESP8266 (NodeMCU)** and the **Blynk** platform. It reads soil moisture, shows it on a 16x2 LCD, streams it to the Blynk app, and lets you switch a water pump on or off remotely from your phone.

## Features

- Real-time soil moisture monitoring (shown as a percentage)
- Live readings on a 16x2 I2C LCD
- Remote pump control (ON/OFF) from the Blynk mobile/web dashboard
- Pump status shown on the LCD
- Wi-Fi connectivity via ESP8266

## Hardware Required

| Component | Qty |
|-----------|-----|
| NodeMCU ESP8266 (or compatible) | 1 |
| Soil moisture sensor (analog) | 1 |
| 16x2 LCD with I2C backpack (PCF8574) | 1 |
| 5V relay module (active-LOW) | 1 |
| Water pump (mini submersible, 5V/12V) | 1 |
| External power supply for pump | 1 |
| Jumper wires, breadboard | – |

See [docs/wiring.md](docs/wiring.md) for the full pin connections.

## Pin Summary

| Function | Pin |
|----------|-----|
| Soil moisture sensor | `A0` |
| Relay / water pump | `D3` |
| LCD SDA / SCL | `D2` / `D1` |

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP8266 board package (add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` in *Preferences → Additional Boards Manager URLs*, then install **esp8266** from Boards Manager)
- Libraries (Library Manager):
  - **Blynk** (by Volodymyr Shymanskyy)
  - **LiquidCrystal I2C**

## Blynk Setup

1. Create a free account at [Blynk Cloud](https://blynk.cloud) and install the Blynk app.
2. Create a new **Template** and a **Device** from it.
3. Add these datastreams:

   | Virtual Pin | Name | Type | Range |
   |-------------|------|------|-------|
   | `V0` | Moisture | Integer | 0 – 100 |
   | `V1` | Pump | Integer | 0 – 1 |

4. Build the dashboard: a **Gauge/Label** on `V0` and a **Switch** on `V1`.
5. Note your **Template ID**, **Template Name**, and **Auth Token** from the device's *Device Info* tab.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Smart_Irrigation_System.git
   cd Smart_Irrigation_System
   ```
2. Create your secrets file:
   ```bash
   cp secrets.example.h secrets.h
   ```
3. Edit `secrets.h` with your Blynk credentials and Wi-Fi details:
   ```cpp
   #define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
   #define BLYNK_TEMPLATE_NAME "YOUR_TEMPLATE_NAME"
   #define BLYNK_AUTH_TOKEN    "YOUR_BLYNK_AUTH_TOKEN"
   #define WIFI_SSID           "YOUR_WIFI_NAME"
   #define WIFI_PASSWORD       "YOUR_WIFI_PASSWORD"
   ```
4. Open `Smart_Irrigation_System.ino` in the Arduino IDE.
5. Select **Tools → Board → NodeMCU 1.0 (ESP-12E Module)** and the correct COM port.
6. Upload, then open the Serial Monitor at **9600 baud** to check the connection.

> `secrets.h` is in `.gitignore`, so your credentials are never pushed to GitHub.

## How It Works

1. The sensor's analog value (0–1023) is mapped to 0–100 and inverted, so a higher number means wetter soil.
2. Every 100 ms the value is shown on the LCD and sent to Blynk on `V0`.
3. When the switch on `V1` is toggled in the app, the relay turns the pump ON or OFF.

## Calibration

Dry/wet readings vary between sensors. If the percentage looks off, adjust the mapping in `soilMoistureSensor()` using your sensor's raw dry and wet values with `map()`.

## Project Structure

```
Smart_Irrigation_System/
├── Smart_Irrigation_System.ino   # Main sketch
├── secrets.example.h             # Credentials template (copy to secrets.h)
├── docs/
│   └── wiring.md                 # Wiring guide
├── .gitignore
├── LICENSE
└── README.md
```

## Future Improvements

- Automatic watering based on a moisture threshold
- Scheduling and timers
- Soil moisture history graph and notifications
- Temperature/humidity sensor (DHT11/DHT22)

## License

This project is licensed under the [MIT License](LICENSE).
