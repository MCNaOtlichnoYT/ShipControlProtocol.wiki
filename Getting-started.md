This software is planned able to control airship of any size if it has a certain propulsion logic.
This will not work with airplanes and will not work with helicopters.
Steps to use this:
1. Build an airship of any form or size. Only requirement is your power logic.
1.1. Main propeller.
Your main propeller must be powered using this schematic:
Motor -> Shafts -> Gearshift -> Analog transmission
Attach a gear adjacent to transmission and it powers your propeller.
Put a Redstone IO underneath gearshift and transmission. Make sure that with unpowered gearshift your propeller goes forward.
If not you can use inverted gearshift (from Create: Connected) or put a gearbox (it also reverses).
1.2. Rotation propellers
Your rotating propeller should spin in different directions: one pushes air forward and other pushes it backward making your airship turn.
All propellers are connected to one shaft and it is controlled like main propeller (have a second system like in 1.1.)
1.3. Both controllers are connected to a same power source that is running at maximum speed possible (make sure to have enough SU to run all propellers at once at full speed)
1.4. 