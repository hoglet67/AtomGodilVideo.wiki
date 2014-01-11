This diagram shows the jumpers and connections to the GODIL.
![godil_jumper_and_connections.png](https://raw2.github.com/hoglet67/AtomGodilVideo/master/docs/godil_jumper_and_connections.png)

The two power supply jumpers must always be fitted.

**Please check and then double check they have been put in the right place**
## Minimal Configuration

The minimal configuration results in:
* the GODIL register mapped to #9FC0-#9FFF
* VGA available on the GODIL test connector at the bottom

Start by carefully removing the following ICs:
* IC31 - the 6847
* IC30 - a 74LS138 address decoder
* IC32-IC43 - the 2114L Video RAMs

The GODIL then replaces IC31 (the 6847).

**It should be oriented so the 2x7 pin programming connector is towards the rear of the Atom.**

One flying lead to connect nWRS is required. This signal can be picked up from pin 10 of one of the Video RAMs, and should be connected to pin D1 on the GODIL.




## Preserving Atom Reset Behaviour

To keep the Atom in Text Mode when Reset held down, a second flying lead to n





