# DS18B20 Temperature Sensor Setup and Initialization

This page provides instructions for setting up a DS18B20 temperature sensor on a Raspberry Pi Zero 2 W to capture temperature data in your water monitoring project.

## Tools Needed
- Wire cutters/strippers
- Electrical tape

## Parts Needed
- DS18B20 Waterproof Temperature Sensor
- Jumper wires (female-to-female preferred)
- Raspberry Pi Zero 2 W
![Temperature Sensor](https://raw.githubusercontent.com/Digital-Waters/WaterMonitorDevice/92203dc4d35e4055cf9c48d392b4888d33e8b47c/Temerature_sensor.jpg)

## Instructions

### 1. Prepare the Sensor
Connect the DS18B20 temperature sensor to your Raspberry Pi using the following connections:
- **VCC** (red wire) to **3.3V** on the Raspberry Pi.
- **GND** (black wire) to any **ground** pin.
- **Data** (yellow wire) to **GPIO4** (Pin 7).

### 2. Secure the Wiring
Cut and strip the casing of the sensor wires to the appropriate length. Twist the wires to ensure a secure connection with the GPIO pins. Use electrical tape or heat shrink tubing to cover any exposed wires.




