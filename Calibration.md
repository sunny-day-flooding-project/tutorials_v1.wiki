**This wiki outlines how to calibrate the Sunny Day Flooding Sensor. Read the entire document before completing.**
# Hardware Setup
## Battery Pack and Power
When powering the OLA off of batteries, **MAKE SURE THE BATTERIES ARE INSTALLED IN THE PROPER DIRECTION.** The picture below show the proper battery orientation. When installing batteries in the pressure logger be sure that the **positive end of the battery pack lines up with the red wire that goes to voltage input on the boards**. Installing the battery pack backwards fries the OLA board such that we are left with a dead pressure logger.

<img width="468" alt="image" src="https://user-images.githubusercontent.com/69706727/162588736-0e027d54-cc54-4548-bf65-91e10b182150.png">

* Power the configured OLA off of the battery pack. To see if it works, press the power button on the OLA. 
* Anytime you need to disconnect any of the wires between the OLA, QWICC board, BLE, or pressure sensor -- make sure to power everything off and remove the battery pack connection. 

## Configure the OLA
* Disconnect OLA from battery pack if it is connected. Install the jumper on the header of the OLA board so that you can power up the OLA from your computer. Do not connect your computer to the OLA while it is also connected to the battery pack. 
* First connect to the OLA with a USB-C cable and access the menu using a terminal (e.g., SecureCRT or similar)
* Follow ALL instructions for Sensor Setup Wiki! The only setting that will be different for calibration is the logging interval. To change this, go to menu 1 then sub menu number 3 to configure the pressure sensor to log at 1 Hz. You want to make sure the OLA is recording the correct variables (listed below in the Analyzing Data section) so that the data can be easily imported into the template calibration spreadsheet.
* The OLA should be connected to the QWICC board. If not, connect it. 
* Connect the pressure transducer to the other end of the QWICC board while the OLA is still connected to the computer
    * Manually boot the OLA (press button on the board)
    * Reestablish connection to terminal on your computer
    * Configure OLA settings to get data from sensor using Menu 6.1
* Disconnect from the computer, remove jumper, attach to battery pack. REREAD SECTION ABOVE TO AVOID FRYING THE OLA!

## PVC Piping
* If the pressure transducer isn't already installed in a 1/2 pipe, disconnect it from the QWICC board and thread pressure transducer wiring through PVC pipe
* Cut PVC pipe to expected storm drain depth (longest depth is probably 80 cm). Make sure the PVC pipe is watertight, threaded, and non-threaded parts of the PVC are sealed with PVC cement otherwise water will leak into the casing 
* Mark depth measurement locations on PVC for calibration:
    * Decide on max calibration depth, this will depend on the depth of the tub/sink/bucket you are using.
    * Measure incremental distance from the bottom of the pressure transducer up the 1/2 PVC pipe (usually 10cm increments) AFTER it has been glued otherwise measurements will be off

# Experiment Setup
* Have a separate barrel/tube/flume that is filled with room temperature water at a depth greater than or equal to the max calibration depth
* Have a separate bucket of ice cold water

# Conducting the Calibration
* Connect the pressure transducer back to the QWICC board if it isn't already. Boot up the OLA by pressing the power button.
* Hold the pressure transducer in the ice water for a minimum of 5 minutes so the temperature stabilizes. DO NOT set it on the bottom of the bucket as this will impact the pressure transducer readings.
* Transfer the pressure transducer to the room temperature water and hold it steady at the maximum calibration depth for 4-5 minutes
* Next, incrementally reduce the water depth based on the marking predetermined on the PVC pipe. Hold at each depth for 1 minute.
* If you are not immediately analyzing the data, write down the following which will be needed as input into the calibration spreadsheet:
    * Go online and get the **atmospheric pressure** in the area you are completing calibration if a gauge is not in the room (mbar)
    * Record the **max calibration depth** (cm)

# Analyzing the Data
*  After conducting the calibration experiment, disconnect the OLA from the battery pack.
*  Remove the micro SD card on the back side of the OLA board. Using a microSD to SD card converter to plug the microSD into your computer. 
*  Locate the files on the microSD card. They should include:
   * dataLog0000.txt files
   * serialLog0000.txt files
   * OLA_settings.txt and OLA_deviceSettings.txt files (e.g., the ones you input from the terminal when configuring the OLA). Do not delete these. You can save a copy of them in the calibration folder if you would like a record of the settings used during calibration.
* Look through the dataLog txt files on the microSD card to select the one that has all of the calibration data. Every time the OLA is rebooted, it creates a new dataLog file so depending on how many times you did this you will have lots of files. It is likely that one of the last dataLog files is the one you are looking for.
* Create a new folder for the calibration data for this pressure transducer
   * Copy over the template calibration spreadsheet
   * Copy the dataLog file from the microSD Card here

## dataLog file from the OLA
If you configured the OLA correctly, the variables that should be reported in this log file should include:
* rtcDate – date measurement was taken if properly setup (MM/DD/YY)
* rtcTime – time measurement was taken (HH:MM:SS)
* VIN - volts
* aX, aY, aZ
* imu_degC – temperature of the OLA
* mbar – measured pressure 
* degC – measured temperature in degree Celsius
* count – observation number

![Screen Shot 2022-04-12 at 10 00 35 AM](https://user-images.githubusercontent.com/40368514/162979726-1d69c7bd-4913-481b-b213-8f421fbe210e.png)

If the data you collected does not match this, it is probably fine as long as the pressure and temperature readings make sense. You do not need to redo the calibration experiment, but you might have to work more to make sure the correct data is being selected in the template calibration spreadsheet which is expecting the inputs in the order of those shown above. 

## Calibration Spreadsheet
There are 3 sheets: (1) Raw Data (2) TempCorrection and (3) Plots.
## Raw Data
Import the data from the dataLog.txt file pulled from the OLA microSD card into this sheet.

![Screen Shot 2022-04-12 at 10 07 26 AM](https://user-images.githubusercontent.com/40368514/162980980-f7c25116-c181-4a48-8dc5-ac820536b0c2.png)

## TempCorrection
1. Input date, team member initials, pressure transducer ID, calibration indoor/outdoor
2. Input atmospheric pressure and calibration depth. The spreadsheet will calculate:

   _**Water Pressure (mbar) at Max Calibration Depth** = Calibration Depth (cm) * 0.981 mbar/cm_

   _**Total Pressure (mbar) at Max Calibration Depth** = Water Pressure (mbar) at Max Calibration Depth + Atmospheric Pressure (mbar)_

3. Re-select/drag/link or copy the (1) raw pressure and (2) raw temperature data from the 'Raw Data sheet' into the BLUE columns on the right. Likely issues: the data counts are different (longer/shorter) than the template, the columns of the raw data don't match what is currently linked. Doing this should regenerate the data shown on the plots.

![Screen Shot 2022-04-12 at 11 18 54 AM](https://user-images.githubusercontent.com/40368514/162996441-d578aa64-5ccf-43e8-b4ee-7df719ee7b75.png)![Screen Shot 2022-04-12 at 11 24 04 AM](https://user-images.githubusercontent.com/40368514/162997366-85be5865-13a2-4647-8aae-319c3c7abdf1.png)


4. Look at the Raw Pressure Readings (mbar) plot and Raw Temperature Readings (deg C) plot to select the data from the first 5 minute measurement at the calibration depth in the room temperature water. This is the data that was recorded when the pressure transducer was warming from being in the ice water. This is the data we want to get a linear regression for. You can record the row start/end of the selected data so you don't forget. Examples of how to get that info from the plot shown below.

![Screen Shot 2022-04-12 at 10 39 26 AM](https://user-images.githubusercontent.com/40368514/162997215-daaeacf4-06b4-4558-a4f8-20626cbd7d1b.png)![Screen Shot 2022-04-12 at 10 39 52 AM](https://user-images.githubusercontent.com/40368514/162997230-8febeb6f-99d9-4aa2-a05f-15f2afd3aed4.png)

5. Adjust the x and y axis of the Pressure Transducer Temperature Correction plot so that is reading in the rows of data determined in the step before (e.g., 241 to 409). If the R2 is < 0.90, consider re-running the experiment to get a better fit.

![Screen Shot 2022-04-12 at 11 20 09 AM](https://user-images.githubusercontent.com/40368514/162996577-73a14058-fb9d-4a9c-93a3-2f32b3c19223.png)

6. Get the equation constants from the linear regression equation on the plot. Input the slope and intercept. The sensor offset is calculated. The slope and sensor offset will be used as input into the Pi later.

   _**Raw Pressure (mbar) = Slope (mbar/deg C) * Raw Temperature (deg C) + Intercept (mbar)**_ 

7. Using the equations below, the spreadsheet calculates the temperature corrected pressure and depth. Make sure that the GRAY columns of the corrected Temperature and Water Depth (on the right side) are calculating across the correct cells (e.g., length of the data varies). This data is plotted on the Plots sheet. 

   _**Temperature Corrected Pressure (mbar)** = Raw Pressure – (Intercept – Total Pressure at Max Calibration Depth) – Slope* Raw Temperature_ 

   _**Temperature Corrected Water Depth (cm)** = (Temperature Corrected Pressure -Atmospheric Pressure) / Density of Water_ 

## Plots
Use these plots to make sure the calibration results make sense (e.g., are the measured water depths as expected). 

![Screen Shot 2022-04-12 at 11 01 45 AM](https://user-images.githubusercontent.com/40368514/162992795-a478cc60-f67c-4119-9fdf-dc708f105c1f.png)
