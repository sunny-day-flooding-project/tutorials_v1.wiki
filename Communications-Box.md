# Comms Box Construction Manual
## Comms Box Cover
The Polycase Box comes with 2 footers and 8 screws (note: the screws are identical for the case and footers). The company installation instructions (green sheet) are in the box. The mounting flanges are not used for a pole-mounted box. Leave the plastic covering for continued protection. Use Philips screwdriver to secure or remove lid to box. The screws are initially hard to screw in, press hard, but make sure not to strip the threads. 

![Picture3](https://user-images.githubusercontent.com/89156971/146406005-21bb88b9-a8b8-43a8-a7c9-0be1a20f3071.png)

## Install DIN Rail
Cut DIN rail to fit in box vertically along the center mounting holes.  Length and/or position of cuts may have to be adjusted so that slots in DIN rail line up with mounting holes. Eyeball it to make sure the slots align. Fasten the DIN rail inside the Comms box with 10-24 3/8 machine screws or equivalent.

![Picture4](https://user-images.githubusercontent.com/89156971/146406182-7009da51-5f63-4820-9e16-efa888b4c081.png)

## Install Cable Gland
Location of the hole is about 2.085” over and 1.217” down from upper left of bottom (see photo). Make sure the hole for power cord gland leaving room for nut and power supply on inside. Can cover O-ring with lubricant for additional water seal.

![Picture5](https://user-images.githubusercontent.com/89156971/146406523-a7cb8b0f-d042-4e6b-9fdb-7b61426a486e.png)

The cable gland is 0.821” in diameter. Measure the diameter on the step drill bit (also called a sheet metal drill) and find/mark the size that matches the gland diameter. Note, drill a smaller hole if necessary to achieve a tight fit. If available, use a drill press which can set a lock on the diameter you want.

![Picture6](https://user-images.githubusercontent.com/89156971/146406785-8c7da39c-cf45-4674-b5df-296f7c2f8983.png)

After you drill the hole, screw gland in by hand and then with a wrench. Add a nut to back of gland and tighten using a wrench.

![Picture7](https://user-images.githubusercontent.com/89156971/146406970-4d728b8a-1a7c-481a-8179-c3ee9ebb65dc.png)

## Attaching Equipment to the DIN Rail
Attach the power supply to bottom of DIN rail. Some of them are spring set and some click.

![Picture8](https://user-images.githubusercontent.com/89156971/146407209-d62e4b2f-e694-4b03-bc7d-84dc2906139d.png)

Attach the fuse holder (direction doesn’t matter) to the DIN rail. Put flesh with the power supply. You should also hear a click.

![Picture9](https://user-images.githubusercontent.com/89156971/146407352-5f809fca-0f72-40ce-87e5-a717e9b38bd1.png)

## Setting up the Raspberry Pi Stack
Attach 1 black DIN rail connector w/ spring to 1 blue mounting plate using number 8 or 6 counter sink with an Allen wrench.

![Picture10](https://user-images.githubusercontent.com/89156971/146407581-0cc513c6-1051-45d1-91a6-ddebfc95aa42.png)

Open Raspberry Pi. Only touch sides of the Pi. Ground yourself before touching the Pi. Install the heat sinks on the Raspberry Pi board, but not on RAM chip as this would interfere with the UPS board.

![Picture11](https://user-images.githubusercontent.com/89156971/146407934-ee47cc3b-e863-4307-b3c7-24f321bf3d34.png)

Using 4 nylon stand-offs and fasteners (M2.5 15mm+6mm) attach the Pi to the blue mounting board. Screw the nut on the bottom of the blue board.

![Picture12](https://user-images.githubusercontent.com/89156971/146408051-57a1881d-46d6-48ab-b5cf-1c7df1ee8169.png)

Attach Pi camera ribbon cable to the Pi board:
* Unlock/pinch the ribbon holder to release ribbon and delicately remove from camera.
* Unlock/pinch the ribbon holder on the Pi board.
* Place metal side of the ribbon flesh with the metal in the ribbon holder on the Pi board and pinch the holder back into place.
* Make sure the ribbon is well aligned and not skewed.
* The ribbon is filled with wires that we don’t want crushed or bent so be careful with where you place the ribbon.

![Picture14](https://user-images.githubusercontent.com/89156971/146409477-0446e17e-3d03-40f6-bd5c-4d9cf1491805.png)

![Picture15](https://user-images.githubusercontent.com/89156971/146409554-e712461e-27bf-405d-87ef-45c951c66b4b.png)

Attach LiFePowered Pi+ (UPS device) to Raspberry Pi with 2-10mm stand-offs at either end of GPIO (general purpose input/output) header pins. The battery faces downwards, and you attach the header on the UPS to the GPIO header on the Pi. Make sure the pins are aligned and then wiggle/push the headers together.

![Picture16](https://user-images.githubusercontent.com/89156971/146410020-f26295f7-a50d-4cf1-85af-4516c874e969.png) 

Carefully, remove the 2 header protectors from the top side of the UPS device board just installed. Make sure to not bend the pins when removing the protectors.

![Picture17](https://user-images.githubusercontent.com/89156971/146410158-2fb129bc-6514-46d3-ab59-fc5d2f421df1.png)

Attach the fan board atop UPS board with 2-5 mm stand-offs on the header side (button should be facing upwards), and 2-15mm stand-offs with one additional nut as a spacer. Put the nut on the pi board and then screw in the standoff and then the fan board. Use 4 screws to connect the four corners of the fan board to the standoffs.

![Picture18](https://user-images.githubusercontent.com/89156971/146410376-48a63d4e-878f-4712-9447-38b52119bf55.png)

Put the Pi stack on the DIN rail. See Attaching equipment to the DIN rail section above for more photos/instructions. There is a strong spring that you must push in to clip the platform onto the rail. The blue bottom should be facing the power supply. 

![Picture19](https://user-images.githubusercontent.com/89156971/146410540-7a7a3f04-ab16-4395-b795-932107649c2b.png)

## Camera
* Attach the 3D printed camera mount to the DIN rail. Attach the DIN rail connector to the bottom of the camera mount. Use two M4x16 screws and hex nuts with an Allen wrench and pliers to install. Attach the 3D printed camera mount to the DIN rail.
* Unlock/pinch the ribbon holder and attach the ribbon to the camera, with the metal contacts facing the camera board. Minimize bends in the ribbon.
* Attach the ball mount to the Pi camera. 

![Picture21](https://user-images.githubusercontent.com/89156971/146411013-dd85829b-6e94-435a-8277-2bbcdc0bf204.png)

* Attach the ball mount to the camera mount. Place it low so that the camera lens will fit in the comms box. 
* Remove cap on the lens and cap on the camera. Attach lens to camera. Reattach the lens cap to protect the lens. Adjustment piece that comes with the lens is not needed. Screw all 3 locations tight so that the lens doesn’t move. Point the camera towards the power supply. Check comms box lid will close and adjust ball mount attachment if it doesn’t. 
* Install camera system onto DIN rail using the DIN connector

![Picture22](https://user-images.githubusercontent.com/89156971/146411496-de44d452-e1ba-4779-93a0-a5cc531abe45.png)

## Power
Prepare power cord to attach to power supply ACL (alternating current load) and ACN (neutral) by stripping insulation and tinning the hot and neutral wires (usually black and white). **Green = ground, Black = power, White = neutral**
* Cut off end of power cord.
* Carefully use box cutter to cut outer insulation (jacket) of the power cord to expose 3 inches of wires, bend and flex the cord iteratively as you are cutting.
* Don’t cut the insulation on the wires inside the cord (e.g., black, white, and green jackets).

![Picture23](https://user-images.githubusercontent.com/89156971/146411945-39e93443-0e36-4a45-87e4-0e3c11c0173b.png)

* Use wire striper tool to strip the wire insulation. 
* Twist tip of the exposed wired, solder using AOYUE Int 968A - heat tip and add solder between the tip and wire, cover on the top. We want the copper wire to be covered in the melted solder so it is a solid unit.

![Picture24](https://user-images.githubusercontent.com/89156971/146412250-0e53c36b-7080-4757-abf9-08ab7acd9087.png)

* Route the power cord and wires through cable gland on the side of the comms box. We will go back and tighten the cable gland later.

Test power supply is working.
* Remove power supply from DIN rail if necessary
* Attached wires to power supply. White goes into opening labeled ACN and black goes into ACL. Use the screw to clamp wires down.
* Plug power supply into outlet.
* Test power supply with voltmeter and adjust using screw to get outcoming voltage reading of 5.0 Volts
* Unplug power.

![Picture25](https://user-images.githubusercontent.com/89156971/146412722-6603ae9d-af5a-47be-8419-ed5eac3c6b58.png)

You can leave the power supply unclipped from the DIN because there are some more wires to connect. Use small zip ties to tidy the wires.

![Picture26](https://user-images.githubusercontent.com/89156971/146412857-8ef3d80d-9bbc-435e-83b2-6ce690a123dd.png)

Insert a 3 Amp AT fuse into fuse holder. Push hard.

![Picture27](https://user-images.githubusercontent.com/89156971/146412994-4a9ecdab-d1a1-4e1a-ac9a-e7742c01dc45.png)

The UPS device is powered by a micro-USB cord connected to the power supply. To prepare the micro-USB for power:
* Cut off unused USB-A connector.
* Carefully remove/strip outer insulation of the cable so that there is enough wire for the black (ground) to reach the power supply ground and red (power) to attach to the fuse holder.
* Tin the ends of all the black and red wires (w/ or w/out extensions) and connect. If there isn’t enough wire, extend them using additional wire, solder, and heat shrink tubes to secure extension.
* Make a red jumper wire to connect power supply positive to the other side of fuse. Need small amount of wire to do this. Tin both sides.

![Picture28](https://user-images.githubusercontent.com/89156971/146413365-24eb72da-f29a-4bf2-b0aa-c67d3e36658d.png)

To make the connection between the power supply and the UPS device.
* USB-A Ground (black) connects to negative on power supply box (–v).
* USB-A Power (red) connects to the fuse.
* Red jumper wire connects the fuse to positive on power supply box (+v).
* The fuse should be in the middle of the red wire at the end.
* Plug in the power cable into an outlet and see if light on the Raspberry Pi stack comes on!
* Tidy up by twisting wires together and using heat shrink tubing where needed. 

![Picture29](https://user-images.githubusercontent.com/89156971/146414093-05da0ea1-c484-4dda-b2b4-cead919e06c1.png)

Attach all components to DIN rail in comms box. Now that all interior comms box components are installed, use a wrench to tighten the compression cable gland on the wire jacket (black insulator) of the power supply and create a watertight seal. 

![Picture30](https://user-images.githubusercontent.com/89156971/146414495-f78f6fb4-682d-4755-be80-88486550c556.png)

## Optical Dome
Remove the comms box lid by unsnapping it from the four hinges. Remove the protective plastic covering from the lid.

Use a 3" hole saw on a drill press to cut a hole for the optical dome.
* The top and right sides of the hole should be about two centimeters inside the inner ridge on the comms box lid. This may change slightly depending on the desired camera angle.
* Run the drill press at 450 rpm and cut the 3 inch hole slowly in progressive steps, applying lubricant to the cutting surface intermittently. Trying to drill the whole too fast without enough lubricant could cause cracking in the case cover.

![Picture31](https://user-images.githubusercontent.com/89156971/146415331-04c8eea9-7b88-423b-a5f5-747189f7fcfd.JPG)

Use an acrylic welding cement (similar to PVC pipe cement, but for polycarbonates) along the outside of the comms box lid to bond to the flange of the optical dome. The flange of the optical dome should be inside the comms box lid.



