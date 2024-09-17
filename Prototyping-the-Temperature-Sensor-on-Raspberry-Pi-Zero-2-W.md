# Temperature Sensor Setup for Raspberry Pi Zero 2 W

This page provides instructions for setting up a DS18B20 temperature sensor on a Raspberry Pi Zero 2 W to capture temperature data in your water monitoring project.

## Tools Needed
- Wire cutters/strippers
- Electrical tape
- Soldering iron (optional)
- Heat shrink tubing (optional)

## Parts Needed
- DS18B20 Waterproof Temperature Sensor
- Jumper wires (female-to-female preferred)
- Raspberry Pi Zero 2 W

## Instructions

1. **Prepare the Sensor**  
   Connect the DS18B20 temperature sensor to your Raspberry Pi using the following connections:
   - **VCC** (red wire) to **3.3V** on the Raspberry Pi.
   - **GND** (black wire) to any **ground** pin.
   - **Data** (yellow wire) to **GPIO4** (Pin 7).

2. **Secure the Wiring**  
   Cut and strip the casing of the sensor wires to the appropriate length. Twist the wires to ensure a secure connection with the GPIO pins. Use electrical tape or heat shrink tubing to cover any exposed wires.

3. **Enable 1-Wire Interface**  
   Run the following commands to enable the 1-Wire interface on the Raspberry Pi:
   
   ```bash
   sudo raspi-config
