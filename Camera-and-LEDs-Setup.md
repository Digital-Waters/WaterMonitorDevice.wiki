# Overview
The camera is a core sensor and most of our monitoring device's size is dedicated towards getting good images underwater without external light interference.

This page assumes you already have your Raspberry Pi up and running. 

Read and follow the [official Arducam guide to setup the IMX462 camera](https://docs.arducam.com/Raspberry-Pi-Camera/Pivariety-Camera/Quick-Start-Guide/#software). Be sure to install the camera via ribbon as well as the camera libraries and system configuration changes.

Once the camera is installed and working, you will need to setup the two LEDs that provide all the lighting. 

## Tools Needed
* Electrical tape
* Wire cutters / wire stripper
* Scissors
* Optional painters masking tape

## Parts Needed
* Two [white LEDs with 0.25 watt resistors and diffused plastic](https://www.amazon.ca/dp/B07NPR573N?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1) (can be purchased separately)
* One Raspberry Pi camera + camera ribbon cable
* One diffusor material (regular paper)
* wires with female pin heads. 

![PXL_20240916_162455956](https://github.com/user-attachments/assets/cb2dbfe6-a601-41d2-a312-8e8a5d6ef24c)

## Instructions
1. Create the light diffusor by cutting the shape of your photo chamber entry out of a blank, white sheet of paper. 
2. Cut and strip casing of LED and female pin head wires to appropriate length from where your camera will be to where the Raspberry Pi is in your enclosure. 
![PXL_20240916_162759082](https://github.com/user-attachments/assets/6d7d0cfe-8a4a-42db-965a-90061b7cd54e)
![PXL_20240916_163027914](https://github.com/user-attachments/assets/675ede6d-b2a3-4364-a88c-1eaa87764cea)
3. Line up the two ground (black) LED wires opposite the black female pin head wire. Do the same for the three white wires
![PXL_20240916_163243348](https://github.com/user-attachments/assets/9213118a-8faf-4b39-98de-1e91da45cf4a)
4. With your fingers, twist the three wires together so that there is plenty of contact between all three wires.
![PXL_20240916_163514991](https://github.com/user-attachments/assets/be16ffbc-726d-4a89-889a-60b957de6772)
5. Cover the exposed wire up with electrical wire. 
![PXL_20240916_163755511 MP](https://github.com/user-attachments/assets/42aecc4b-3fb1-4a23-9af2-b8bce3de76b0)
6. Position the two LEDs on the underside of the diffuser. Space them so there is enough room for the camera to fit between the two LEDs. 
![PXL_20240916_163906908](https://github.com/user-attachments/assets/e131b310-70ad-47bc-a317-abe35ac6c877)
7. User painters tape (it forgives mistakes best) to secure the LEDs in place.
![PXL_20240916_163956328](https://github.com/user-attachments/assets/395ae2bd-3247-40d9-8220-ded7c7f81774)
8. Flip the diffuser over, place and secure the camera in between the two LEDs.
![PXL_20240916_164035491](https://github.com/user-attachments/assets/6b2ac566-f150-4308-a51d-7a0992c2bbb0)

You should now have a diffuser with wiring for the LEDs and camera hanging out. Connect them to your Raspberry Pi.

9. For the white LED wire, connect it to pin 17 on your Raspberry Pi's GPIO pins. Connect the black wire to one of your available ground pins on your GPIO pins.
10. Connect the camera ribbon wire to the camera ribbon wire receptacle on the Raspberry Pi.
11. Attach your diffuser / camera unit to your enclosure (painters tape is recommended). 
12. Attach the photo chamber so that the opening aligns with the diffuser.
13. Secure the photo chamber to your waterproof electronics enclosure.

# Software Setup
Before uploading the cam_code make sure the pi is tested for the camera module and working

### Requirements
1. Raspberry Pi Zero 2 W
2. Camera Module (e.g., Raspberry Pi Camera Module V2)
3. Camera Ribbon Cable
4. MicroSD Card (with Raspberry Pi OS installed)
5. Power Supply
6. Display and Keyboard/Mouse (or remote access setup)

### Step-by-Step Guide
[Follow the official Arducam guide](https://docs.arducam.com/Raspberry-Pi-Camera/Pivariety-Camera/Quick-Start-Guide/#software) to fully configure and test your camera intallation. 

### Troubleshooting
- Camera Not Detected: If the camera is not detected (`vcgencmd get_camera` returns `detected=0`), check the ribbon cable connection and ensure it is properly seated in the CSI port.
- No Image or Video Output: If no image or video is captured, ensure that the camera interface is enabled in the Raspberry Pi Configuration tool and that the camera module is properly connected.
- See [the official Arducam guide](https://docs.arducam.com/Raspberry-Pi-Camera/Pivariety-Camera/Quick-Start-Guide/#software) for more troubleshooting help.
