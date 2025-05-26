# Turbidity Sensor Setup and Usage with Raspberry Pi and ADS1115

<img src="https://github.com/Digital-Waters/WaterMonitorDevice/blob/Wiki_Images/turbiditysensor.jpg?raw=true" alt="Turbidity Sensor" width="400"/>

## Tools Needed
- ADS1115 ADC Module
- Jumper wires
- Breadboard (optional)
- Wire cutters/strippers (optional)

## Parts Needed
- Turbidity Sensor
- Raspberry Pi Zero 2 W
- ADS1115 Analog-to-Digital Converter (ADC)

## Instructions

### 1. Connect the Turbidity Sensor
Connect the turbidity sensor to the ADS1115 and the Raspberry Pi as follows:

- **Turbidity Sensor:**
   - **A (Analog Out)** to **A0 (Analog Input)** on the ADS1115.
   - **+ (VCC)** to **5V** on the Raspberry Pi.
   - **- (GND)** to any **Ground (GND)** pin on the Raspberry Pi.

- **ADS1115 to Raspberry Pi:**
   - **VCC** to **3.3V** on the Raspberry Pi.
   - **GND** to **GND** on the Raspberry Pi.
   - **SCL** to **GPIO 3 (SCL)** on the Raspberry Pi.
   - **SDA** to **GPIO 2 (SDA)** on the Raspberry Pi.

### 2. Install Required Libraries

To use the ADS1115 ADC with the turbidity sensor, you'll need to install the `adafruit_ads1x15` library. You can do this by running the following command:

```bash
pip3 install adafruit-circuitpython-ads1x15
