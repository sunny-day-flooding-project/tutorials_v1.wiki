# Location Scouting
* Screenshots of available WIFI networks and strength (e.g., use mobile app) 
* Photos: grate; grate in relation to pole; note anything that will block the camera view (e.g., flags, trees) 
* Power supply on pole; confirm that power is turned on and supplies power at all times
* Test Bluetooth connection if possible 
* IRB Wi-Fi in-person handouts, check office hours of local businesses for install day 

# Deployment Field Kit
* Sensors:
    * Comms Box with pole mounting kit installed and labels placed
    * Pole mounting hardware (bring stainless steel hose clamps of assorted sizes)
    * Pressure Logger (w/ labels, batteries, desiccant) 
* Other tech:
    * Field Laptop and Notebook (plus charger)
    * Monitor (including adapter) and keyboard for pi (in case something goes wrong) 
    * Cell phone with hotspot (tip: connect Pi to hotspot ahead of time) 
    * RTK GPS + chargers 
    * extension cords (e.g., 12 ft) 
    * USB-C cord (and small jumper cable if alkaline battery powered sensor) in case we need to talk to sensor directly 
    * Micro-HDMI to Micro-HDMI (or HDMI depending on what the monitor accepts) cable 
* Toolbox:
    * Assorted hand tools, cordless driver (5/16 bit), measuring tape, hex keys set (metric and English)/multitool, electrical tape, sharpie, scissors, needle nose pliers, super lube, hose clamps and spare hose clamps, zip ties and/or electrical tape to tidy power cord, tape measurer, PVC cutter, ½” coupler, PVC Cement (e.g., for sensor length adjustment in the field), voltmeter (to check for power) 
    * Field solder supplies: heat gun, solder pieces 
* Health and Safety:
    * Traffic cones, safety vests, gloves, table, chairs, hand towel, paper towels, medical emergency kit 
* Large Items:
    * Ladder, grate-lifting tool, crowbar
    * Tool belt, bucket for carrying gross stuff

# Prior to Deployment
* Label comms box and sensor; add components to catalog spreadsheet  
* Set up database to receive data 
* Verify comms box settings in ~/bin/config.ini, dataHandler.sh, webcam.sh 
* Check for public WiFi and/or reach out locally to request use (if no WiFi, it will require a return trip when we get access) 
* Test sensor connection over bluetooth 
* Program sensor settings 
* Remove large sensor test files (system will download all to catch up using a lot of battery) 
* Fully charge sensor battery 

# Installation
## Comms Box
* On-site establish WiFi connectivity 
    * Enable cell hotspot so pi connects to it 
    * Connect field laptop to local wifi (best) or cell hotspot 
    * Power up box: either plug in somewhere, or open and hold power button a few seconds (power button is small button on far side of micro-usb connector) 
    * Connect via laptop realVNC to enter new ssid and pw _manually_ into /etc/wpa_supplicant/wpa_supplicant.conf. 
        * Note: realVNC takes a couple minutes after power up to be ready and mistakes in wpa_supplicant can cause wifi to fail! 
    * Reboot 
    * Turn off cell phone hotspot during reboot 
    * Verify connectivity through local wifi 
* Test sensor connection over bluetooth 
* Install box on pole 
* Test Bluetooth range 
* Aim, focus and set zoom on camera. 
    * Verify by running ~/bin/webcam.sh to take picture or raspistill -t 0 -rot 270 after turning on direct capture mode in the VNC server 
* Enable dataHandler.sh and webcam.sh (if named with ‘.off’ extension, remove the extension)
## Sensor
* Verify or correct sensor length for deployment location depth 
* Has sensor programming been verified (esp. sampling time and date/time)? 
    * Optionally leave sensor sampling quickly until fully installed.
* Power up sensor and hit reset button 
* Verify connection with comm box 
* Verify date/time and sampling rates are correct 
* Seal sensor 
* Measure accurately from bottom of sensor to top of tube (=distance below mounting point) 
* Install sensor
    * Re-verify connectivity. 
    * If sensor was left sampling quickly, set to correct sampling rate.
* Survey sensor package and surrounding area using RTK GPS