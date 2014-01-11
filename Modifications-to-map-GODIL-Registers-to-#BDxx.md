In the [[Basic GODIL installation]], the GODIL registers end up at #9Fxx.

There exists some Acorn Atom software (mostly written by Kees van Oss) that makes use of a SID chip, and that expects this to be at address #BDC0-#BDDF.

It is possible to configure the GODIL so that the SID appears at this address, but some modifications are needed to the Atom. The problem that needs to be overcome is that the Video Bus Buffers (IC27-29) are only enabled for memory access between #8000 and #9FFF. They also need to be enabled for access to #BD00-#BDFF. There are two ways to achieve this, detailed below.

To enable this mode, the jumper between GODIL pins D25 and B25 should be fitted.

In addition, one flying lead is needed to connect nBXXX from IC23 pin 12 to the GODIL pin D1.

### Option 1 - Replace IC23 with a GAL

It's possible to replace IC23 with a suitably programmed GAL16V8 that will enable the Video Bus Buffers also when address #BDxx is accessed.

This is the configuration both myself and Roland are using.

The following extra signals need routing to the GAL:
* A8 (e.g. from IC20 pin 23)
* A9 (e.g. from IC20 pin 22)
* nBCXX (e.g. from IC49 pin 7)

The GAL PLD and JEDEC files are available here:
* https://github.com/hoglet67/AtomGodilVideo/tree/master/gal

I used a Lattice GAL16V8D 15QPN which was programmed with a cheap Genius G540 off eBay.

The GAL is 20 pin DIP, and IC23 is a 16 pin DIP, so the GAL will overhang the socket. Pin 1 of the GAL goes in Pin 1 of the socket, and then pins 10 and 12 on the GAL must be linked to connect the GND pin.

For more details, see:
* http://stardot.org.uk/forums/viewtopic.php?f=44&t=7320&start=120#p76977
* http://stardot.org.uk/forums/viewtopic.php?f=44&t=7320&start=210#p77832

### Option 2 - Bypass ICs 27-29 with wire links

This worked in my Atom, but not in Roland's. The problem is that data bus line D6 ends up being loaded with three 1K5 GODIL pullups in parallel, which is too much load for some 6502's to drive.

ICs 27-29 are removed, and replaced with wire links. Be careful with IC29, as this is underneath the GODIL and there is very little clearance. Check carefully for shorts.

For more details, see:
* http://stardot.org.uk/forums/viewtopic.php?f=44&t=7320&start=30#p75622

I would not recommend this option.
