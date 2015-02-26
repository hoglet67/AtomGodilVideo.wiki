Welcome to the AtomGodilVideo wiki!

The AtomGodilVideo project is an FPGA based video adapter for the Acorn Atom. It uses a OHO-Elektronik GODIL40_XC3S250E FPGA module to replace the Atom's existing mc6847 Video Display Generator (VDG). It supports the following features:
- 100% backwards compatible with mc6847.
- 640x480 60Hz VGA output from either the Atom PL4 or from the GODIL test connector.
- two independent 8KB banks of noise free Video RAM (#8000-#9FFF) with bank switching
- extended character generator including lower case and additional punctuation.
- all characters in the character generator are software programmable.
- extended 32x16 text modes using the character generator in various ways.
- extended 32x16 text mode allowing access to the Semigraphics 4 characters in 8 colours.
- new 80x40 text mode with per-character attributes controlling foreground and background characters, semigraphics and underline.
- a full implementation of a SID sound chip, including filters.
- a PS/2 Mouse Interface (256x192 resolution, 3 buttons)
- a simple UART (fixed character format, no flow control) with a baud rate programmable up to 115,200 baud.
- 32 Hardware mouse pointer icons (CLEAR 4 only) compatible with Atomic Windows.
- horizontal and vertical hardware scrolling in all Atom modes, and in 80x40 text mode.
- left, right, top, bottom margins for hardware scrolling in all Atom modes.
- major.minor version register for software compatibility checking.

For further information, see the following pages:
- [[Buying a GODIL]].
- [[Basic GODIL Installation]].
- [[Instructions for programming the GODIL using the Xilinx Tools]].
- [[GODIL memory map and register description]].
- [[Modifications to output VGA to Connector PL4]].
- [[Modifications to map GODIL Registers to #BDxx]].
- [[Useful Links]].

