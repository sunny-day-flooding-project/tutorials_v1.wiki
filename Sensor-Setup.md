## Materials Required
* USB-A to USB-C cable
* Sparkfun OpenLog Artemis (OLA) datalogger
* Bluetooth module
* Jumper shunt

## Powering and Connecting to the OLA
Since the MEAS jumper on the OLA was cut during sensor construction, we will need to use a jumper shunt to re-establish the MEAS connection when powering the OLA from a computer during setup. Configure the OLA as shown in the image below with the jumper on the two MEAS prongs and with NO BATTERIES installed. Then connect your computer to the OLA using the USB-A to USB-C cable.

![markup_Inked20220328_101829_LI](https://user-images.githubusercontent.com/89156971/160420837-d20336b3-e5c4-4950-b80f-b721f3ebafe1.jpg)

## Open Log Artemis (OLA) Setup
The OLA is an Sparkfun open-source data logger that is can interface with our Bar02 pressure transducer. Before updating the OLA settings, make sure you have the latest OLA firmware using the Artemis Firmware Uploader available at this link. https://learn.sparkfun.com/tutorials/openlog-artemis-hookup-guide/updating-firmware. As of 3/28/22 we update the firmware using a costume file created by Ryan so use this instead.

Use a terminal program like Putty or SecureCRT (available at UNC) to connect to the OLA with a USB-C cable. The connection should be serial with a baud rate of 115200 (for now). If it works, it should start printing information to the terminal window. To get to the OLA setup menu press any key. 

![Picture1](https://user-images.githubusercontent.com/40368514/160422894-b07d9a44-6e73-4871-9a9a-e51cdf643948.png)
![Picture2](https://user-images.githubusercontent.com/40368514/160422913-ce1c0d5c-cddb-40e3-98e4-43c33cd54bf9.png)

### Main Menu
You will land on a main menu screen that looks like this. Type the number of the menu you want then hit enter to access different configuration menus.

![MainMenu](https://user-images.githubusercontent.com/89156971/145881014-91dc98bc-6656-4345-a347-80543451495f.JPG)

### Menu 1: Configure Terminal Output
Our group uses the following settings for OLAs deployed in the field. Below are notes on some settings that you might consider changing.
* _3) Set Terminal Baud Rate:_ 9600
* _5) Set Log Rate in seconds between readings:_ We log data every 6 minutes in the field.
* _15) Use Pin 11 to control fast/slow logging:_ If you use a float switch or something similar to increase logging frequency when the water level passes a certain threshold, set this option to Yes. Chose No for a consistent logging frequency.
* _10) Open new log files after:_ Change this so it controls how frequently data is saved to and output file (.txt)
* _18) Slow logging interval (seconds):_ If you are changing logging frequencies as described in 15, this setting controls that slow logging interval.
* _21) Minimum awake time between sleeps:_ 15000 ms. The total of 15 seconds allows 5 extra seconds compared to setting 6.2.3 after the sample to both transmit the data via BLE and give an opportunity to interrupt the OLA before it goes back to sleep.

<img width="585" alt="Capture1" src="https://user-images.githubusercontent.com/89156971/154976654-376afae5-df2a-43e2-843e-7527277e715d.PNG">

### Menu 2: Configure Time Stamp
Our group uses the following settings for OLAs deployed in the field. Below are notes on some settings that you might consider changing.
* _6) Manually set RTC time:_ This setting should be updated and double-checked before every deployment. Our group logs time/date in EST year-round.
* _9) Local offset from UTC:_ EST time is five hours behind UTC time, but your offset will vary depending on the time zone you work in.

![Screen2](https://user-images.githubusercontent.com/89156971/146029991-bb580589-d3a6-4cc5-a4e5-33a9436630f6.png)

### Menu 3: Configure IMU
The OLA data logger is compatible with many non-pressure sensors. We disable the functionalities that do not pertain to our data.

![Screen3](https://user-images.githubusercontent.com/89156971/146031294-311bb24f-018d-4dc3-b36a-d1796619dbf8.png)

### Menu 4: Configure Digital Logging
This menu is left at its default settings.

![Screen4](https://user-images.githubusercontent.com/89156971/146032222-aca1992e-74f8-45f2-92e0-7046923ea72b.png)

### Menu 5: Configure Analog Logging
Analog logging set to track battery voltage (up to a maximum of 6V).

![Screen5](https://user-images.githubusercontent.com/89156971/146032328-040745db-3854-4dab-a02c-25b806132ef3.png)

### Menu 6: Configure Attached Devices
### Menu 6.1: Configure MS5837 Pressure Sensor
We only care about raw pressure and temperature data from the sensor, so options 4-7 related to pressure to depth conversions are not needed.
![Screen6 1](https://user-images.githubusercontent.com/89156971/146033596-3c0bc4b0-c638-4a0e-977d-3f044f0ebc53.png)

### Menu 6.2: Configure QWIIC Bus
* _3) Minimum awake time between sleeps:_ 10000 ms. OLA wakes up the BLE module, the 10s allows time for a connection to be made and the software on the gateway to recognize that the connection is there.

<img width="329" alt="Capture6 2" src="https://user-images.githubusercontent.com/89156971/154556387-c848531e-a800-445e-8cb0-771f386603fe.PNG">

### Menu 7: Configure Power Options
* _1) Turn off QWIIC bus power:_ Yes
* _3) Power LED during sleep:_ Disabled
* _4) Low battery voltage detection:_ Enabled
* _5) Low Battery Threshold (V):_ 3.2 V

<img width="345" alt="Capture7" src="https://user-images.githubusercontent.com/89156971/154557857-5ed681f8-b7c9-49f6-b12d-2dcd27a59fb4.PNG">

## Bluetooth Setup - Adafruit Bluefruit LE UART Friend
Before connecting to the BLE board to the gateway, confirm that the firmware on the board is up to date.
* Install Bluefruit Connect app on your mobile device.
* Connect your mobile device to the BLE board and check for firmware updates.
* If firmware updates for the board are available, accept them.



