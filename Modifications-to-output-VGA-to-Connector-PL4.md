In the [[Basic GODIL installation]] the VGA signals are picked up from the GODIL test connector.

It is possible to route the VGA signals to Connector PL4, which can be easier and neater to cable, but requires some modifications to the Atom and to the GODIL. The only downside is that because of the limited number of signals between the 6847 and PL4, there is only 1 bit of Green, and so orange will appear as yellow.

The following modifications are needed to the GODIL:
* The level shifters driving the Red, Green and Blue signals on PL4 need to be bypassed with 0R 0603 surface mount resistors at R80, R82 and R84.

The following modifications are needed to the Atom:
* De-solder resistor R6 and capacitor C22.
* Solder a wire between pin 28 of IC31 (the 6847 socket) to PL4 pin 9 (or make this connection between the pads of R6 and C22).

**Don't attempt this unless you have access to a microscope and surface mount soldering station.**

The from PL4 to the VGA Monitor are as follows:
* Pin 3 - Red via 330R resistor
* Pin 6 - Green via 330R resistor
* Pin 7 - Blue via 330R resistor
* Pin 8 - HSync
* Pin 9 - VSync
* Pin 10 - Ground

A small dongle can be made up from:
* 2x5 way IDC Socket
* 10cm long piece of 10 way IDC Cable
* 15 Pin HD-DSub Socket
* Three 330R resistors, for R,G,B, which can be fitted inside the HD-DSub Socket

To enable this mode, the jumper between GODIL pins B23 and B24 should be fitted. Note, on earlier implementations, this link was between pins C25 and A25, but this was changes to make space for the PS/2 Mouse Connections.
