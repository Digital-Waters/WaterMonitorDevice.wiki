# Turbidity Sensor Setup

This guide explains how to set up and use a turbidity sensor with a Raspberry Pi and ADS1115 ADC.

<img src="https://github.com/Digital-Waters/WaterMonitorDevice/blob/Wiki_Images/TurbiditySensor.jpg?raw=true" alt="Turbidity Sensor" width="400"/>

## Tools Needed
- Breadboard
- Jumper wires
- Wire cutters/strippers (optional)

## Parts Needed
- **Turbidity Sensor**
- **ADS1115 ADC** (Analog-to-Digital Converter)
- **Raspberry Pi Zero 2 W** (or any compatible Raspberry Pi model)

## Instructions

### 1. Prepare the Sensor
Connect the turbidity sensor to the ADS1115 ADC. The turbidity sensor works by measuring the cloudiness (turbidity) of the water.

Here’s how you connect everything:

- **Turbidity Sensor:**
   - **VCC (red wire):** Connect to the **5V** pin on the Raspberry Pi.
   - **GND (black wire):** Connect to a **Ground (GND)** pin on the Raspberry Pi.
   - **Analog Signal Output (yellow wire):** Connect to **A0 (P0)** on the ADS1115 ADC.

- **ADS1115 ADC:**
   - **VCC:** Connect to the **3.3V** pin on the Raspberry Pi.
   - **GND:** Connect to any **Ground (GND)** pin on the Raspberry Pi.
   - **SCL (Clock):** Connect to the **SCL** pin (GPIO3).
   - **SDA (Data):** Connect to the **SDA** pin (GPIO2).

### 2. Enable I2C Communication
Since the ADS1115 communicates over the I2C protocol, you need to enable I2C on the Raspberry Pi.

