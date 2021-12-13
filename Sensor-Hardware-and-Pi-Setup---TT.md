## Open Log Artemis (OLA) Setup
Before updating the OLA settings, make sure you have the latest OLA firmware using the Artemis Firmware Uploader available at this link https://learn.sparkfun.com/tutorials/openlog-artemis-hookup-guide/updating-firmware

* Use a terminal program like Putty to access the OLA setup menu (baud rate to connect initially: 115200)
* You will land on a main menu screen that looks like this. Type the number of the menu you want then hit enter to access different configuration menus

![MainMenu](https://user-images.githubusercontent.com/89156971/145881014-91dc98bc-6656-4345-a347-80543451495f.JPG)





## Bluetooth Setup - SparkFun Bluetooth Modem BlueSMiRF Silver
Note: BlueSMiRF BT module is a retired product. Future sensors will use a different bluetooth module.

* Set OLA-USB host connection baud rate to 57600
* Establish BT connection between BlueSMiRf board and Raspberry Pi
* Connect to BlueSMiRF board using minicom on the Raspbeery Pi ('mini' is set as the alias for minicom)
* Enter '$$$' to enter command mode of BlueSMiRF within 60 sec of boot up (although the timeout appears to be set to infinite for always allowing command mode by default)
* Local echo is off by default. Use ‘+’ in command mode to toggle on local echo
* Set BlueSMiRF baud rate to 57600 with ‘SU,57’ command 
* Set bluetooth module name to something: ‘SN,SunnyD_BT’
* Set up Deep Sleep mode on blue smiRF with ‘SW,8320’ command
* Type ‘---’ to exit command mode 



