## Materials Required
* USB-A to USB-C cable
* Micro HDMI to HDMI cable
* Keyboard and mouse (preferably wireless)
* Screen compatible with HDMI inputs

## Raspberry Pi Disk Image
An image file of our group's most recent Raspberry Pi custom operating system is available at XX.

By downloading and running the image file, you can bypass the setup for OS, Custom Software, and WiFi Connectivity. We recommend following the tutorial at the following link to burn the image with the OS and settings you will need to run your Raspberry Pi: https://www.tomshardware.com/how-to/back-up-raspberry-pi-as-disk-image 

* Download the most recent .img image file from GitHub.
* Plug microSD 64 GB card into your computer.
* Follow the instructions from Tom’s hardware (halfway down on the webpage) _Writing Your Raspberry Pi Disk Image to a Card_ to burn the custom OS image file to the SD card.
* After writing .img file to SD card, insert it into the PI. The metal should face the board, and the piece should click into place.
* Connect your monitor and keyboard using the Pi USB inputs. Connect the Pi to a monitor using the microHDMI port on the Pi.
* Find the very small black power button on the UPS next to the USB-C connection to battery, it should be just inside of the USB-C connection. Note this does not refer to the big black power button located on the fan. Hold for 3 seconds to turn on. You should see lights change and a desktop pop up on your monitor.

## Internet, VNC and Bluetooth Connections
After you write the image to the Raspberry Pi disk, you can set up the Bluetooth connection between the Raspberry Pi and the OLA datalogger/Bluetooth module. You can also set up a WiFi connect, then enable VNC services.
* Connect to an internet connection via the Pi WiFi settings.
* After an internet connection is established, the VNC viewer icon will pop up in the upper right corner of the screen. Select the sign-in option on the VNC landing page to add the Pi to your VNC network.
* Open the Bluetooth menu on the Pi and search for devices. If your OLA datalogger & Bluetooth module are powered on, configured, and nearby, you should find it in the device list.
* Right click the name of your OLA/Bluetooth module in the list and select _pair and trust_.
* Connect the Bluetooth module via the serial port /dev/rfcomm0. The connection is now saved such that the Pi will not forget it.

## Updates not Reflected in the Image
If updates are made to the Raspberry Pi OS and settings that are not reflected in the latest disk image, we will note them here.

## Netgear AirCard 797S Mobile Hotspot
If using the Netgear hotspot with you communications box, make sure the following three options are set as follows:
* Time to sleep mode if no WiFi client connects: _Never_. We do not want the hotspot powering off.
* WiFi signal range: _Extended_
* WiFi band setting: _2.4 GHz only_. This signal is better at passing through obstructions. You could consider trying the 5 GHz signal instead if the hotspot is directly next to the gateway, but do not use the dual bands (both 2.4 & 5 GHz) setting.



