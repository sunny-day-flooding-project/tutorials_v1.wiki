# Sensor Construction Manual - Alkaline battery pack version
![1](https://user-images.githubusercontent.com/89156971/146249947-ada22808-51f2-4296-a001-b7cf75cd6dc7.png)

## Tools Needed
* Saw to cut PVC pipe (chop saw or equivalent work best on 2" PVC)
* Ratcheting PVC cutter for ½” PVC
* Drill
* X-acto knife or similar
* Measuring tool
* Soldering iron
* Heat shrink
* DuPont connector crimper

## Supplies Needed
* PVC pipe primer and glue
* Headers for OLA and Bluetooth module
* Dupont connector crimp ends
* Dupont connector shrouds
* M2.5x12mm Hex head machine screws – to screw the OLA into carrier and mount BLE board 
* Desiccant packs
* Foam padding

## Building Sensor Housing
Cut PVC pipe pieces in the following lengths:
* 2” PVC (battery side of tee): 7"
* 2” PVC (electronics side of tee): 3.5” 
* ½” PVC (tee to threaded ½” PVC connector): 2” [e.g., ‘short’]
* ½" PVC for down-tube (length determined by stormwater infrastructure depth): [e.g., ‘long’]

Glue PVC parts together:
* If not using rubber cap, glue PVC cap to one of the 2" battery-length PVC
* Glue that piece to end of PVC Tee
* Glue _2” PVC electronics side piece (e.g., the 3.5” long piece)_ to the other end of the tee.
* Insert _3D printed indexing_ part up from bottom of ½” hole in _tee_ (big side up).
* Glue _short ½” piece_ to _PVC tee_.
* Glue _½" union_ to end of _short ½” piece_ with the female part up (like the picture at the start of the manual).
* For the sensor (bottom) end, glue the _1” to ½” reducing adapter_ to the _1” NPT to 1” Socket connect adapter_.
* Glue ½” PVC tube (the long one) which has been cut to the correct length or longer to the _1” to ½” reducing adapter_.
* If ½” tube has been cut to the correct length, glue the remaining part of the ½” union (may still be attached to the tee) to the tube.  Otherwise, leave this un-glued until the correct length has been established.

## Building Electronics Carrier
### Open Log Artemis (OLA)
OLA sensor is delicate and susceptible to static discharge. Set on static mat or static free bag (the thing it came in).

* Use an x-acto knife or similar to cut the MEAS jumper on the OLA board (as described on https://learn.sparkfun.com/tutorials/openlog-artemis-hookup-guide/hardware-overview under the “VIN Pin” section).  The consequences of this are that the OLA will always need to be powered by battery or, in order to power the OLA from USB or the lithium battery port again, those pins will have to be connected back together (e.g. with a alligator clips or jumper caps).  Be certain that the battery is not connected if these pins are connected back together.
    * Use a voltmeter on Ohm setting to check resistance between the 2 connected pins – before cut, it should be 0 (no resistance), after the cut you should see a large reading (e.g., mega-ohm order of magnitude).
    * Can use IC clips to act as a jumper when connecting to computer and MAKE SURE the battery is disconnected 
* Solder the 8-pin header on the OLA board by inserting it into the 8 holes on the OLA. The short pins should be on the micro-SD card side of the OLA board (e.g., the bottom side) -- the USB and other 2 connectors are on the top side of the OLA board. Try to get the header pins perpendicular.  
* Insert formatted micro-SD card into OLA. Be careful so that the card holder on the sensor doesn’t fail, listen for the click.
* Attach OLA to 3D printed carrier with M2.5x8mm Socket head machine screws so that USB-C and battery ports are facing outwards. Screws should self-tap into plastic. (If not, or plastic is stripped, use nuts on the back.) When securing any device, be careful to not over-tighten and strip the threads. 

**When powering the OLA off of batteries, MAKE SURE THE BATTERIES ARE INSTALLED IN THE PROPER DIRECTION.** The picture below show the proper battery orientation. When installing batteries in the pressure logger be VERY VERY SURE that the positive end of the battery pack lines up with the red wire that goes to voltage input on the boards. Installing the battery pack backwards fries the OLA board such that we are left with a dead pressure logger.  

<img width="620" alt="image" src="https://user-images.githubusercontent.com/69706727/162589336-99acff36-e031-45e1-9b51-39b51b63f76e.png">

### Bluetooth (BLE) Board
The current design uses the Adafruit Bluefruit LE UART Friend board.

* Solder the 8-pin header on the BLE board by inserting it into the 8 holes on the BLE, long pin side of the header should be facing up on the top. BLE board the top side has the main module + switch; the bottom of the board is flat. Try to get the header pins perpendicular.  
* Check that the switch on the top of the BLE board is set to UART mode (not CMD) 
* Attach BLE board to electronics carrier using M2.5 Socket head machine screws. 

### Pressure Sensor
* Cut the grove connector off the end of the pressure sensor
* Strip the wires connected to the pressure sensor
* Cut extension wires so that the total length from pressure sensor to Qwicc adaptor is 45 inches/110 cm so that they can be easily connected to the OLA during assembly. Use enough wire so that the cable reaches comfortably out the end of the sensor housing for ease of assembly. 
* Twist together extension wires using power drill
* Connectors (as shipped)
    * Definition: Grove connector, from the sensor (the wires should be tinned, 4 conductor, <22 gage) 
        * black = ground 
        * white = SDA (data) 
        * green = SCL (clock) 
        * red = power 
    * Definition: Qwiic connector (goes to data logger)  
        * Black = GND 
        * Red = 3.3V 
        * Blue = SDA 
        * Yellow = SCL 
    * Application: To extend the wires, add heat shrink and solder wires in so that the following connections are made when complete: 
        * Black (grove) --> black (qwiic) 
        * White (grove) --> blue (qwiic) 
        * Green (grove) --> yellow (qwiic) 
        * Red (grove) --> red (qwiic)
* Install sensor in the cap
    * Drill a small starter hole to guide drilling a 10mm (or 25/64” on the step bit) hole in the center of the cap.  
    * Fasten the sensor into the hole.  Sensor O-ring goes on the outside of the cap 
    * Once the sensor is screwed inside the housing, needle nose pliers can be used to tighten  
* Apply non-hardening thread sealant to threads of cap and screw into 1” NPT to 1” Socket connect adapter 

### QWICC Adapter


### Electronics Cable
The electronics cable connects the OLA, the BLE board, the batteries, and optionally the float switch. The connectors pictured are, from left to right, battery connector, (optional) float switch connector, OLA connector, and BLE board connector.

![Capture](https://user-images.githubusercontent.com/89156971/149536145-6427a2ac-a4dd-4f2f-b534-e8c097c20662.JPG)

The connectors pictured are, from left to right, battery connector, (optional) float switch connector, OLA connector, and BLE board connector. Wires between the two connectors will be much shorter.

* All wires can be small gage (28-22 gage or so).
* Lengths from OLA to BLE can be around 6” (the boards are mounted quite close to one another).
* Power wires can be left at the length of the pigtail on the providing that the wires on the battery holder are long enough to easily reach outside the housing.

Color assignments for the wire are as follows (Tx means Transmit, Rx means Receive): 
* Black: Ground
* Red: Power
* Green: OLA Tx (BLE Rx)
* Yellow: OLA Rx (BLE Tx)
* Brown: Float switch signal

Connections are made as per the following diagram:

![Capture1](https://user-images.githubusercontent.com/89156971/149536545-060e7cde-bd1c-4484-8089-cca448ce6d6e.JPG)
* The battery connector comes with pigtails (wires already installed).
* All wires going into Dupont connectors get female socket connectors crimped on them.
* Multiple wires can be attached to a single Dupont connector (e.g. OLA GND) by crimping a single short piece of wire to the connector, strategically placing some shrink tubing on the short wire, soldering the multiple wires to the short wire, and then covering with shrink tubing (not in picture).
* When crimping, it may be necessary to crimp once with the larger die, then again with the smaller. Note that the connectors have two sets of arms which wrap around the wire when crimped. One set wraps around the conductor, and one around the insulator. Wire goes in on the left side (if you are a right handed).
* Make sure each pin is properly seated and locked by giving it a light pull after insertion.
* Use label maker to make a label to go on the face of the shroud that does not have holes/gaps in it (“Inward” or “Outward” depending on how you insert the wires in the shroud).
* Insert 8 pin connectors onto OLA and BLE boards. Connectors aren’t polarized, so make sure orientation is correct and shroud isn’t offset from pins.

_If using float switch:_
* Attach one black and one brown wire to wires coming from float switch (through epoxy) long enough to pass through other end of sensor housing.
* Crimp male Dupont connectors on the black & brown ends and insert into a 2 position shroud.

## Pressure Sensor
The wires from the red Bar02 pressure sensor must be soldered to wires that connect to the OLA data logger.

Extend enough wires to the sensor so that it can be easily connected to the OLA during assembly. The length of wire used will depend on the length of ½” PVC. Use enough wire so that the cable reaches comfortably out the end of the ½” PVC housing for ease of assembly.

Connectors (as shipped)
* Grove connector, from the sensor (the wires are tinned, 4 conductor, <22 gage):
o Black = ground
o White = SDA (data)
o Green = SCL (clock)
o Red = power

* Qwiic connector (goes to data logger): 
o black = GND
o red = 3.3V
o blue = SDA
o yellow = SCL

To extend the wires, add heat shrink and solder wires in so that the following connections are made when complete:
* Black (grove) --> black (qwiic)
* White (grove) --> blue (qwiic)
* Green (grove) --> yellow (qwiic)
* Red (grove) --> red (qwiic)

Install sensor in the 1" PVC threaded plug
* Drill a small starter hole to guide drilling a 10mm (or 25/64” on the step bit) hole in the center of the cap. 
* Fasten the sensor into the hole.  Sensor O-ring goes on the outside of the cap.
* Once the sensor is screwed inside the housing, needle nose pliers can be used to tighten.
* Apply non-hardening thread sealant to threads of the plug and screw into 1” NPT to 1” Socket connect adapter.

## Final Sensor Assembly
_If using float switch:_
* _Attach float switch to 3D-printed float switch carrier with two 8-32 x 1” stainless steel machine screws and add two 8-32 nylock nuts._
* _Attach float switch carrier to ½” pipe._


* Insert battery packs into long end of housing.  _If using float switch, keep float switch wire accessible._
* If not using float switch, attach rubber Quik Cap to end of housing with batteries.
* Insert electronics carrier board while connecting sensor cable, battery cable, and optionally float switch.
* Insert desiccant and foam padding to eliminate internal movement.
* Attach second rubber Quik Cap to open end of housing.




