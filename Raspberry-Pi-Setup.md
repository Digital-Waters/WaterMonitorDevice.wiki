Start here if you got a brand new Raspberry Pi Zero 2 W (RPi for short, our officially supported board). Or if you'd like to fully reset your board to our official configuration, this page has all you need to know. 

### Tools Needed
* [Raspberry Pi OS Imager](https://www.raspberrypi.com/software/) (software)
* Micro SD card reader. To copy your RPi OS to.
* An SSH client (e.g. [Putty](https://putty.org) for Windows)

### Parts Needed
* Raspberry Pi Zero 2 W
* Micro SD card. At least 64gb total capacity.
* Wifi 

### Instructions
1. Download the [official Raspberry Pi OS Imager software](https://www.raspberrypi.com/software/) if you don't already have it.
2. Select the latest stable / legacy OS (Bullseye), your target device (RPi Zero 2 W), and your SD card (in your SD card reader, connected to your computer).
![rpi os imager1](https://github.com/user-attachments/assets/e5d356fa-099c-45b2-867a-28aa94d3ca32)
3. Apply OS customization settings so that your device will automatically connect to your wifi and be immediately accessible to you via SSH once.
![rpi os imager2](https://github.com/user-attachments/assets/5d3b1bc3-7285-4179-8dee-d2549203db9d)
![rpi os imager3](https://github.com/user-attachments/assets/f0a195ed-88ee-4f5e-ae9b-1104ad9326a9)
4. Create the OS image on the SD card.
5. Insert newly formatted SD card in target Raspberry Pi device, boot up device.
6. You need to find the IP address of the new RPi device on your wifi network. To do this from Windows, run Powershell, and from the commandline, run ping <your hostname from step 3>. E.g.: `ping raspberrypi`
7. The ping should return the IP address of the RPi, use that IP address in your SSH client.
![powershell ping](https://github.com/user-attachments/assets/d167f4e7-06cf-457f-9200-55985fb840bd)
8. Once booted, connect via SSH using the RPi IP from the above ping, and the username and password you set in step 3.
![putty](https://github.com/user-attachments/assets/ef4fe3c8-7dd0-450c-aebb-5da24e0a6cbb)
9. Ensure system is fully updated before we put our Digital Waters software on it.
Once logged into your RPi via SSH, from the command line interface (CLI), run:
`sudo apt-get update`
To download the latest libraries. Then:
`sudo apt-get upgrade`
To upgraded the local libraries.
10. Confirm your OS version. From the CLI, type 
`cat /etc/os-release`
Ensure you have version 11 (bullseye)

That's it! You have a fully updated and stable Raspberry Pi that is ready to be setup with Digital Waters monitoring hardware and software. 

# Running Our Software

To run our software without errors, you'll need to install some libraries. run the following commands:
* Follow the Bullseye instructions to [setup the IMX462 camera](https://docs.arducam.com/Raspberry-Pi-Camera/Pivariety-Camera/Quick-Start-Guide/#software). Be sure to install the camera via ribbon as well as the camera libraries and system configuration changes.
* <instructions for IMX 219 here>
* `pip install pynmea2`
* `pip install pytz`
* `pip install requests-toolbelt`
* create a folder in your home directory, copy our source files into it. E.g.: `/home/username/dw/`
* Run our monitoring software from the CLI with `python /home/username/dw/mainloop.py`
