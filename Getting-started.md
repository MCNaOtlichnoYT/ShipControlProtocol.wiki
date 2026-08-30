This software is planned able to control airship of any size if it has a certain propulsion logic.
This will not work with airplanes and will not work with helicopters.
Steps to use this:
1. Build an airship of any form or size. Only requirement is your power logic.
1.1. Main propeller.
Your main propeller must be powered using this schematic:
Motor -> Shafts -> Gearshift -> Analog transmission
Attach a gear adjacent to transmission and it powers your propeller.
Put a Redstone IO underneath gearshift and transmission. Make sure that with unpowered gearshift your propeller goes forward.
(ADD PIC)
If not you can use inverted gearshift (from Create: Connected) or put a gearbox (it also reverses).
1.2. Rotation propellers
Your rotating propeller should spin in different directions: one pushes air forward and other pushes it backward making your airship turn.
All propellers are connected to one shaft and it is controlled like main propeller (have a second system like in 1.1.)
(ADD PIC)
1.3. Both controllers are connected to a same power source that is running at maximum speed possible (make sure to have enough SU to run all propellers at once at full speed)
1.4. Also have a clutch to shut off ALL propellers manually without computer (link to a lever)
1.5. Also place a navigation table, do not insert anything in it
1.6. Connect your computer to all Redstone IO and to Navigation table using cables and wired modems. For aesthetics you can use a full block modem (it acts as a cable too)
(ADD PIC)
1.7. Run the command on your PC and you'll have three files downloaded to it.
2. Configuring your airship
2.1. You have to change certain values in the scp_config file. Change IDs of Redstone relays. Relays underneath gearshifts are marked as "reverse" and relays underneath transmissions are marked as "speed". To see your IDs right click according modem. Probably you only need to change numbers. Also check id is your NavTable.
2.2. Run the panel.lua file and look at the image. Compare it with what you see on minimap when looking forward. If it is same then everything is fine. Else try changing value called "heading offset" in the config file until it is correct.
Hint: if it is 180 degrees wrong then try 2. Else try 1 and 3. 
2.3. Run panel.lua again and confirm.
There you can enter coordinates (x and z) of your destination.
2.4. ALWAYS SHUT OFF PROPELLERS WITH YOUR MANUAL SHUT-OFF SWITCH/CLUTCH WHEN YOUR FLIGHT IS FINISHED. OTHERWISE YOUR AIRSHIP WILL FLY TO SOME UNDEFINED PLACE.

