# Conducting the Experiment
* Connect to OLA with USB-C and Terminal
    * Make sure jumper is installed (not connected to battery pack)
    * Follow instructions for Sensor Setup Wiki including:
        * Update firmware
        * Menu 1 Number 3: configure the pressure sensor to log at 1 Hz (Everything else can be setup after calibration)
        * Update baud rate to 9600
            * Close and re-establish connection to terminal
* Connect sensor to the QWICC board while connected to computer
    * Manually Boot the OLA (button on the board)
    * Reestablish connection to terminal
    * Configure OLA setting to get data from sensor using Menu 6.1
* Disconnect from the computer and now install battery source

When powering the OLA off of batteries, **MAKE SURE THE BATTERIES ARE INSTALLED IN THE PROPER DIRECTION.** Pull off the jumper if it is on there. The picture below show the proper battery orientation. When installing batteries in the pressure logger be sure that the **positive end of the battery pack lines up with the red wire that goes to voltage input on the boards**. Installing the battery pack backwards fries the OLA board such that we are left with a dead pressure logger.

<img width="468" alt="image" src="https://user-images.githubusercontent.com/69706727/162588736-0e027d54-cc54-4548-bf65-91e10b182150.png">

* Power the configured OLA off batteries, following the instructions above. If it works. Power off OLA, disconnect QWICC connection to thread sensor wiring through PVC pipe
* Cut PVC pipe to expected storm drain depth. Make sure the PVC pipe is watertight, threaded, and non-threaded parts of the PVC are sealed with PVC cement otherwise water will leak into the casing 
* Mark depth measurement locations on PVC:
    * Decide on max calibration depth (e.g., < 80cm) and use sharpie to mark it on the ½ PVC pipe only AFTER it has been glued otherwise measurements will be off
    * With a sharpie, mark 10 cm (or 20 cm) increments from the bottom of the ½ pipe up to the max calibration depth 
* Connect sensor back to OLA board and power on before experiment
* Have a separate barrel/tube/flume that is filled with room temperature water at a depth greater than or equal to the max calibration depth
* Fill a bucket/sink with ice water and place the sensor into ice water to cool for a minimum of 5 minutes so the temperature stabilizes
* Quickly transfer the sensor to the room temperature water and hold it steady at the maximum calibration depth for 4-5 minutes
* Incrementally reduce the water depth at which the pressure sensor is logging data (based on the increments marked on the pipe) and hold at each depth for 1 minute
* If you are not immediately analyzing the data, make a note of the following which will be needed as input into the calibration spreadsheet:
    * Go online and get the **atmospheric pressure** in the area you are completing calibration if a gauge is not in the room (mbar)
    * Record the **max calibration depth** (cm)

# Analyzing the Data
1. Create new folder for sensor
* Make a copy of the calibration spreadsheet and put it in this folder.
* Download and save raw data output from logger 
* Update master logger spreadsheet
2. Import logger data into the “Raw Data” tab of the calibration spreadsheet. There should be 10 columns:
* rtcDate – date measurement was taken if properly setup (MM/DD/YY)
* rtcTime – time measurement was taken (HH:MM:SS)
* VIN - volts
* aX, aY, aZ
* imu_degC – OLA temperature
* mbar – pressure 
* degC – temperature in degree Celsius
* depth_m – depth of measurement in meters
* alt_m
* count – observation number