## Introduction

This page covers the how to install the GODIL into your Atom.

The starting point for most users should be the basic installation, which require no modifications to the Atom and just one flying lead between the GODIL and the Atom.

Beyond this, modifications are described that:
* make the VGA signals available on PL4, for neater cabling.
* relocate the GODIL register block to #BDXX, for compatibility with existing Atom SID software.

## Jumpers and Connections Reference

This diagram shows the jumpers and connections to the GODIL.
![godil_jumper_and_connections.png](https://raw2.github.com/hoglet67/AtomGodilVideo/master/docs/godil_jumper_and_connections.png)

The two power supply jumpers must always be fitted as shown.

**Please check and then double check they have been put in the right place**

## Basic Installation

The basic installation of the GODIL into the Atom results in:
* the GODIL registers mapped to #9FC0-#9FFF.
* VGA available on the GODIL test connector at the bottom of the GODIL.

Start by carefully removing the following ICs:
* IC31 - the 6847.
* IC30 - a 74LS138 address decoder.
* IC32-IC43 - the 2114L Video RAMs.

The GODIL then replaces IC31 (the 6847).

**Important: Orient the GODIL so the 2x7 pin programming connector is towards the rear of the Atom.**

Connect a flying lead from nWRS (e.g. pin 10 of one of the empty Video RAM sockets - IC32-IC43) to pin D1 on the GODIL.

## Preserving Atom Reset Behaviour

This step is optional. To keep the Atom in Text Mode when Reset held down, connect a second flying lead to from nRESET (e.g. pin 40 of the 6502 - IC22) to pin C1 of the GODIL.

## Making up Video/Audio Cables

You need to make up a video cable that will connect the 1x9 way test connector at the bottom of the GODIL to the VGA input on a LCD monitor. This can be quite fiddly, and requires a reasonable level of soldering ability.

You'll need:
* An old VGA cable
* A 1x8 piece of 0.1" header strip
* Eight 0.1" jumpers (to connect the header strip to the GODIL test connector)
* Resistors: 180R, 680R and 3K3
* Capacitor: 4.7nF
* Some small heat-shrink tubing

Cut one connector off the VGA cable, strip back the insulation, and make up a cable according to the following diagram:

![godil_test_connector.png](https://raw2.github.com/hoglet67/AtomGodilVideo/master/docs/godil_test_connector.png)

You'll need to use a multimeter to determine which wire connects to which pin on the remaining VGA connector. The Red, Green, Blue and HSync signals are usually individually screen. Carefully strip these back, and connect each of the screens back to pin 1.

## Modification 1 - VGA to Connector PL4

In the basic installation described above, the VGA signals are picked up from the GODIL test connector.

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

To enable this mode, the jumper between GODIL pins C25 and A25 should be fitted.

## Modification 2 - Moving the GODIL Registers to #BDxx

In the basic installation described above, the GODIL registers end up at #9Fxx.

There exists some Acorn Atom software (mostly written by Kees van Oss) that makes use of a SID chip, and that expects this to be at address #BDC0-#BDDF.

It is possible to configure the GODIL so that the SID appears at this address, but some modifications are needed to the Atom. The problem that needs to be overcome is that the Video Bus Buffers (IC27-29) are only enabled for memory access between #8000 and #9FFF. There are two ways to achieve this, detailed below,

To enable this mode, the jumper between GODIL pins D25 and B25 should be fitted.

In addition, one flying lead is needed to connect nBXXX from IC23 pin 12 to the GODIL pin D1.

### Option 1 - Bypass ICs 27-29 with wire links

This worked in my Atom, but not in Roland's. The problem is that data bus line D6 ends up being loaded with three GODIL pullups in parallel, which is too much load for some 6502's to drive.

ICs 27-29 should be removed, and replaced with wire links.

Be careful with IC29, as this is underneath the GODIL and there is very little clearance. Check carefully for short.

For more details, see:
* http://stardot.org.uk/forums/viewtopic.php?f=44&t=7320&start=30#p75622

### Option 2 - Replace IC23 with a GAL

It's possible to replace IC23 with a suitably programmed GAL16V8.

This is the configuration both myself and Roland are using.

The following extra signals need routing to the GAL:
* A8 (e.g. IC20 pin 23)
* A9 (e.g. IC20 pin 22)
* nBCXX (e.g. IC49 pin 7)

For more details, see:
* http://stardot.org.uk/forums/viewtopic.php?f=44&t=7320&start=120#p76977
* http://stardot.org.uk/forums/viewtopic.php?f=44&t=7320&start=210#p77832
