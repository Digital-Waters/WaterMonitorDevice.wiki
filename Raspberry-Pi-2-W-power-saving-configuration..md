Many of these techniques are paraphrased from [Jean-Luc Afranc's](https://www.cnx-software.com/2021/12/09/raspberry-pi-zero-2-w-power-consumption/) writeup.

By disabling unused services and turning off unused features of the chip via the overlays, it seems possible to reduce the power consumption of the Rpi. Jean Luc's numbers suggest that he was able to get the unit down to an idle current of around 74mA. His best numbers had energy consumption of around 468 mWh but our use case is different and his setup was a little unclear to me. I've seen lower numbers quoted in other places, especially with the USB turned off. Wifi also seems to consume about 19mA. There are some notes as well that suggest powering the unit from 3.3V may also save power. 

## Adjust boot configuration

- Navigate to /boot/firmware

`cd /boot/firmware`

- Edit the config file with your choice of editors (you'll have to use sudo):

`sudo vi config.txt`

- Turn off audio:

`dtparam=audio=off`

- Turn off display autodetect:

`display_auto_detect=0`

- Turn off composite video
<pre>
# disable composite video output
enable_tvout=0
</pre>

- Turn off HDMI support by commenting out the `dtoverlay` line (this is necessary for disabling the real power hog later):
<pre>
# Enable DRM VC4 V3D driver
#dtoverlay=vc4-kms-v3d
max_framebuffers=2
</pre>

- Turn off boost mode:

`arm_boost=0`

- and reduce the CPU clock speed:

`arm_freq=600`

- Disable bluetooth

`dtoverlay=disable-bt`

- Turn off power LED 
<pre>
[all]
dtparam=act_led_trigger=default-off
</pre>

- Turn off the console UART:
<pre>
[all]
dtparam=act_led_trigger=default-off
enable_uart=0
</pre>

- Script-based LED turn off:

`echo none | sudo tee /sys/class/leds/ACT/trigger`


## Additional script based power savings (post-boot)
These can (should) be added as a systemd service. Details to follow.

### HDMI
Turn off the HDMI drivers. This depends on using the Bullseye release of the OS. It *will not work* with Bookworm. Note that you'll have to comment out the dtoverlay in the config.txt file as explained above in the HDMI section.
<pre>
> tvservice -o
</pre>


### USB power
Turn off USB port power for 10 seconds (note the register address may differ according to the board family)
<pre>
> echo 0 | sudo tee /sys/devices/platform/soc/3f980000.usb/buspower >/dev/null
sleep 10
> echo 1 | sudo tee /sys/devices/platform/soc/3f980000.usb/buspower >/dev/null
</pre>

### Wifi Radio
The Wifi radio seems to use about 10mA average for a decent Wifi signal. Probably more when the signal is weak (TBC).
Turn off the Wifi for 30 seconds, attempt to connect for 10 seconds, turn off again. Monitor for a disconnect and 
<pre>


</pre>

## TODO: Remove unused services

This one is a little weird. I got some power savings by removing alsa-utils, however, it removed a bunch of stuff we want like libcamera, raspi-config, and others. 




