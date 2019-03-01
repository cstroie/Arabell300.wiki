The microcontroller supports low baud rates, as 300 baud.
The problem is the Serial-USB bridge, one needs to make sure the bridge is able to handle such speed.

For example, CH340, as the one found in cheap Chinese clones of Arduino Nano v3, works perfectly.