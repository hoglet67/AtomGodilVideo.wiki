## Introduction

This page covers the how to install the GODIL into your Atom.

The starting point for most users should be the basic installation, which require no modifications to the Atom and just one flying lead between the GODIL and the Atom.

Beyond this, modifications are described that:

Make the VGA signals available on PL4, for neater cabling.
* See [[Modifications to output VGA to Connector PL4]].

Relocate the GODIL register block to #BDXX, for compatibility with existing Atom SID software.
* See [[Modifications to map GODIL Registers to #BDxx]].

## Jumpers and Connections Reference

This diagram shows the jumpers and connections to the GODIL.
![godil_jumper_and_connections.png](https://raw.githubusercontent.com/hoglet67/AtomGodilVideo/master/docs/godil_jumper_and_connections.png)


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

Connect a flying lead from nWRS (e.g. pin 10 of one of the empty Video RAM sockets - IC32-IC43) to pin D7 on the GODIL.

Once the GODIL is installed in the Atom, the Atom can be powered up and the GODIL programmed in-circuit. Until the GODIL is programmed, it will not be possible to use the Atom.

## Preserving Atom Reset Behaviour

This step is optional, but recommended. To keep the Atom in Text Mode when Reset held down, connect a second flying lead to from nRESET (e.g. pin 40 of the 6502 - IC22) to pin C1 of the GODIL. This will also reset the video to 32x16 and stop the SID from playing music when break is pressed.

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

![godil_test_connector.png](https://raw.githubusercontent.com/hoglet67/AtomGodilVideo/master/docs/godil_test_connector.png)

You'll need to use a multimeter to determine which wire connects to which pin on the remaining VGA connector. The Red, Green, Blue and HSync signals are usually individually screen. Carefully strip these back, and connect each of the screens back to pin 1.

## Connecting a PS/2 Mouse

A PS/2 Mouse can be connected to header pins C24 (+5V), A24 (CLK), C25 (DATA) and A25 (0V).

The only thing to be aware of is that there is very little space above the GODIL when the case is closed, so a low profile female pin header should be used, otherwise the Atom case may not close properly.