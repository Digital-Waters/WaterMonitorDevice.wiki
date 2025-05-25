# Introduction
This page summarizes the basic design and implementation of an analog probe interface through a Microchip MCP3204/08 Analog-to-Digital Converter (ADC) to a Raspberry Pi. 

# Basic Setup
The components used in this design comprise:
- An MCP3208 ADC converter ([Link](https://www.microchip.com/en-us/product/MCP3208))
- An OPA1278 Dual Op-Amp ([Link](https://www.ti.com/product/OPA1678))
- An INA333 Zero-Drift Monolithic Instrumentation Amplifier ([Link](https://www.ti.com/product/INA333))
- A REF3425 2.5V Low-drift voltage reference ([Link](https://www.ti.com/product/REF3425))
- A Raspberry Pi Zero/W ([Link](https://www.raspberrypi.com/products/raspberry-pi-zero/))
- Measurement Probe (pH or ORP glass bulb type) ([Link](https://atlas-scientific.com/probes/consumer-grade-ph-probe/). You can also use a 0-5V floating variable voltage supply here instead.
- Various SMD to DIP carrier boards + header pins if necessary 
- Breadboard + Jumper wires + 5-position Male-Female ribbon cable or M-F jumper wires
- 2-3 x 1uF/16V+ electrolytic or ceramic capacitors
- 1 x 10uF/16V+ electrolytic or ceramic capacitor
- 1-2 x 0.1uF/16V+ electrolytic or ceramic capacitors
- A 5V DC supply (while it is possible to run the circuit directly from the RPi's 5V header pin, this can put stress on the USB power supply used to power the Pi)

For breadboarding, carefully solder each SMD component to an appropriate DIP carrier board. Also solder in the header pins. In order to keep the pins straight, I like to place the headers into a breadboard and then place the carrier board on top before soldering in order to keep everything correctly spaced and square.

Because the sampling frequency of this circuit is essentially DC and to simplify the prototype, there is no anti-aliasing filter at the input to the ADC. For better noise performance and increased sampling  throughput, an appropriate passive or active RC filter should be placed directly before the ADC input pin. 

# Schematic / Circuit layout


