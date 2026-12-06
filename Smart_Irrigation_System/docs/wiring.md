# Wiring Guide

| Component              | Pin on component | Connects to (NodeMCU ESP8266) |
|------------------------|------------------|-------------------------------|
| Soil moisture sensor   | VCC              | 3V3                           |
|                        | GND              | GND                           |
|                        | AO (analog out)  | A0                            |
| 16x2 I2C LCD           | VCC              | VIN (5V)                      |
|                        | GND              | GND                           |
|                        | SDA              | D2 (GPIO4)                    |
|                        | SCL              | D1 (GPIO5)                    |
| Relay module           | VCC              | VIN (5V)                      |
|                        | GND              | GND                           |
|                        | IN               | D3 (GPIO0)                    |
| Water pump             | +                | Relay COM / NO (with external supply) |

## Notes
- The relay is **active-LOW**: the pin is driven `LOW` to turn the pump ON.
- Power the pump from a separate supply through the relay; do not power it from the NodeMCU.
- D3 (GPIO0) is a boot-mode pin on the ESP8266. If the board fails to boot, disconnect the relay input while uploading/resetting.
- Default LCD I2C address is `0x27`. If the screen stays blank, try `0x3F`, or run an I2C scanner.
