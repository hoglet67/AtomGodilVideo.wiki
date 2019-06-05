The GODIL contains several registers controlling it's operation, plus the SID registers.

Two addresses are given for each register: the first is with the SID Address jumper on the GODIL fitted, the second is with the SID Address jumper of the GODIL removed.

| Description | SID Address Jumper On | SID Address Jumper Off |
|-------------|-----------------------|------------------------|
| UART Data Register | #BDB0 | #9DB0 |
| UART Control/Status Register | #BDB1 | #9DB1 |
| UART Baud Rate Register | #BDB2-#BDB3 | #9DB2-#9DB3 |
| SID Registers | #BDC0-#BDDC | #9FC0-#9FDC |
| Mode Extension Register | #BDE0 | #9FE0 | 
| Character Address Register | #BDE1 | #9FE1 | 
| VGA80x40 Hardware Cursor Column Register | #BDE2 | #9FE2 | 
| VGA80x40 Hardware Cursor Row Register | #BDE3 | #9FE3 | 
| VGA80x40 Control Register 1 | #BDE4 | #9FE4 | 
| VGA80x40 Control Register 2 | #BDE5 | #9FE5 |
| Horizontal Scroll Offset | #BDE6 | #9FE6 |
| Vertical Scroll Offset | #BDE7 | #9FE7 |
| Pointer X Location| #BDE8 | #9FE8 |
| Pointer Y Location | #BDE9 | #9FE9 |
| Pointer Control/Status | #BDEA | #9FEA |
| Scroll Left Margin | #BDEB | #9FEB |
| Scroll Right Margin | #BDEC | #9FEC |
| Scroll Top Margin | #BDED | #9FED |
| Scroll Bottom Margin | #BDEE | #9FEE |
| Version | #BDEF | #9FEF |
| Character Data Registers  | #BDF0-#BDFB | #9FF0-#9FFB | 
| VGA80x40 Character Values | #8000-#8C7F | #8000-#8C7F | 
| VGA80x40 Character Attributes | #8C80-#98FF | #8C80-#98FF |

All of the registers are read/write, unless otherwise stated.

## UART Data Register

Address: #BDB0 or #9DB0

Default value: #00

Writing to this register causes a character to be transmitted, and sets Tx Ready bit to 0.

Reading from this register returns the last received, and sets the Rx Available bit to 0.

The character format is fixed at 1 Start bit, 8 Data bits, 1 Stop bits, No Parity.

## UART Control/Status Register

Address: #BDB1 or #9DB1

Default value: #01

This register is read only, and indicates the transmit and receive status.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Emulate Break |  Disabled | Enabled |
| Bit 6 | Emulate Escape | Disabled | Enabled |
| Bit 5-2 | Unused | | |
| Bit 1 | Rx Available | Not Available |  Available |
| Bit 0 | Tx Ready | Not Ready |  Ready |

Emulate Break emulates the BREAK key being pressed when character #19 (Ctrl^Z) is received (AtomFPGA only).

Emulate Escape emulates the ESCAPE key being pressed when character #1B (Ctrl^]) is received (AtomFPGA only).

Tx Ready is set to 0 when a character is written to the data register, and is set to 1 when the character has been transmitted.

Rx Available is set to 1 when a character is received, and is set to 0 when the data register is read.

## UART Baud Rate Register

Address: #BDB2 or #9DB2 (Lo Byte) 
Address: #BDB3 or #9DB3 (Hi Byte) 

Default value: #0045 (115,200 baud)

This value should be set to 8,000,000 / baudrate.

Examples:

| Baud Rate | Value |
|-----------|--------|
| 300 | #682A |
| 600 | #3415 |
| 1200 | #1A0A |
| 2400 | #0D05 |
| 4800 | #0682 |
| 9600 | #0341 |
| 19200 | #01A0 |
| 38400 | #00D0 |
| 57600 | #008A |
| 115200 | #0045 |

## SID Registers

Address: #BDC0-#BDDC or #9FC0-#9FDC

See the SID Datasheet for the function of these registers.

## Mode Extension Register

Address: #BDE0 or #9FE0

Default value: #00

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | VGA80x40 Mode  | Disabled | Enabled |
| Bit 6 | Hardware Scroll Mode | Disabled | Enabled |
| Bit 5 | Bank Select for video side of Video Ram | Bank 0 | Bank 1 |
| Bit 4 | Bank Select for 6502 side of Video Ram | Bank 0 | Bank 1 |
| Bit 3 | Character Set | Alternative | Original |
| Bit 2-0 | Extension Mode | See below | See below |

| Extension Mode | Description |
|----------------|-------------|
| 0 | Normal Atom behaviour |
| 1 | Semi graphics 4 (with 8 colours) and text |
| 2 | Text only (with 2 colours) but no semi graphics |
| 3 | Semi graphics 6 (with 4 colours) but no text |
| 4 | Lower case character use #C0-#FF (not inverted) |
| 5 | Lower case character use #40-#7F (not inverted) and #C0-#FF (inverted) |
| 6 | Lower case character use #80-#BF (not inverted) |
| 7 | Lower case character use #80-#9F (not inverted) |

## Character Address Register

Address: #BDE1 or #9FE1

Default value: #00

This register is used to map a specific character of the character generator into the character data registers, so that the character definition can be updated.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Enable Character Writing  | Disabled | Enabled |
| Bit 6-0 | Character Address | | |

***

## VGA80x40 Hardware Cursor Column Register

Address: #BDE2 or #9FE2

Default value: #00

This register controls the horizontal character position of the cursor in the VGA80x40 mode. Legal values are from 0 to 79, with 0 being the left most column.

***

## VGA80x40 Hardware Cursor Row Register

Address: #BDE3 or #9FE3

Default value: #00

This register controls the vertical character position of the cursor in the VGA80x40 mode. Legal values are from 0 to 39, with zero being to top most row.

## VGA80x40 Control Register 1

Address: #BDE4 or #9FE4

Default value: #82

This register controls the operation of the VGA80x40 mode.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Enable VGA Output  | Disabled | Enabled |
| Bit 6 | Enable Hardware Cursor | Disabled | Enabled |
| Bit 5 | Hardware Cursor Flash | No Flashing | Flashing |
| Bit 4 | Hardware Cursor Size | Small | Large |
| Bit 3 | Enable Character Attributes  | Disabled | Enabled |
| Bit 2 | Default Foreground Colour | No Red | Red |
| Bit 1 | Default Foreground Colour | No Green | Green | 
| Bit 0 | Default Foreground Colour  | No Blue | Blue |

## VGA80x40 Control Register 2

Address: #BDE5 or #9FE5

Default value: #00

This register controls the operation of the VGA80x40 mode.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Unused | | |
| Bit 6 | Unused | | |
| Bit 5 | Unused | | |
| Bit 4 | Unused | | |
| Bit 3 | Unused | | |
| Bit 2 | Default Background Colour | No Red | Red |
| Bit 1 | Default Background Colour | No Green | Green | 
| Bit 0 | Default Background Colour  | No Blue | Blue |

## Horizontal Scroll Offset

Address: #BDE6 or #9FE6

Default value: #00

This register controls the horizontal scroll offset, if hardware scrolling is enabled.

Legal values are:
* 0 to 79 in mode VGA80x40.
* 0 to 15 in modes 1a, 1, 2 and 3.
* 0 to 31 in modes 0, 2a, 3a, 4a, and 4.

In modes 0 and VGA80x40, horizontal scrolling is in units of 1 character.

In modes 1, 2, 3 and 4, horizontal scrolling is in units of 8 pixels.

In modes 1a, 2a, 3a and 4, horizontal scrolling is in units of 4 pixels.

## Vertical Scroll Offset

Address: #BDE7 or #9FE7

Default value: #00

This register controls the vertical scroll offset, if hardware scrolling is enabled.

Legal values are:
* 0 to 39 in mode VGA80x40.
* 0 to 15 in mode 0.
* 0 to 63 in modes 1a, 1 and 2a.
* 0 to 95 in modes 2 and 3a.
* 0 to 191 in modes 41 and 4.

In modes 0 and VGA80x40, vertical scrolling is in units of 1 character.

In modes 1a, 1, 2a, 2, 3a, 3, 4a and 4, vertical scrolling is in units of 1 pixels.

## Pointer X Location

Address: #BDE8 or #9FE8

Default value: #7F (centre of the screen)

This register returns the X location of the pointer, from 0 (left) to 255 (right).

The register is read-only - currently the pointer position cannot be set programmatically.

## Pointer Y Location

Address: #BDE9 or #9FE9

Default value: #A0 (centre of the screen)

This register returns the Y location of the pointer, from 255 (top) to 64 (bottom).

The register is read-only - currently the pointer position cannot be set programmatically.

## Pointer Control/Status

Address: #BDEA or #9FEA

Default value: #80

Writing to this register allows the pointer to be enabled/disabled, and allows a the pointer image to be selected from 32 available pointer.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Disable Pointer | Enabled | Disabled |
| Bits 6-5 | Unused | | |
| Bits 4-0 | Pointer Image Selection | | |

Reading from this register indicated whether the pointer is enabled, and returns the current status of the left, middle and right mouse buttons.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Disable Pointer | Enabled | Disabled |
| Bit 6-3 | Unused | | |
| Bit 2 | Middle Mouse Button | Pressed | Not Pressed |
| Bit 1 | Right Mouse Button | Pressed | Not Pressed |
| Bit 0 | Left Mouse Button  | Pressed | Not Pressed |

## Character Data Registers

Address: #BDF0-#BDFB or #9FD0-#9FDB

These 12 registers allow the character selected by the Character Address register to be re-programmed.

Each character is 8 horizontal pixels by 12 vertical pixels. There is one register for each row of the character. Bit 7 corresponds to the left most pixel, and Bit 0 the right most pixel.

## Scroll Left Margin

Address: #BDEB or #9FEB

Default value: #00

This register the controls the left margin of the hardware scroll window. Units are the same as the horizontal scroll offset. A value of zero will eliminate the margin.

This is not used in the VGA80x40 mode.

## Scroll Right Margin

Address: #BDEC or #9FEC

Default value: #00

This register the controls the right margin of the hardware scroll window. Units are the same as the horizontal scroll offset. A value of zero will eliminate the margin.

This is not used in the VGA80x40 mode.

## Scroll Top Margin

Address: #BDED or #9FED

Default value: #00

This register the controls the top margin of the hardware scroll window. Units are the same as the vertical scroll offset. A value of zero will eliminate the margin.

This is not used in the VGA80x40 mode.

## Scroll Bottom Margin

Address: #BDEE or #9FEE

Default value: #00

This register the controls the bottom margin of the hardware scroll window. Units are the same as the vertical scroll offset. A value of zero will eliminate the margin.

This is not used in the VGA80x40 mode.

## Version

Address: #BDEF or #9FEF

Default value: #12

The lower nibble is the minor version number. This will be incremented for backwards compatible changes, such as the addition of new features that leave existing feature unchanged.

The upper nibble is the major version number. The will be incremented for non-backwards compatible changes, such as changes to existing feature.

Patch releases (i.e. bug fixes) that do not affect software compatibility will *not* change the version number.

## VGA80x40 Character Values

Address: #8000-#8C7F

These memory locations control the character displayed on the screen in VGA80x40 mode. This address block comprises 3,200 location, one byte for each of the 80x40 character.

The character value is used as an index into the same character generator as the 6847 uses.

These memory locations are read/write.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Inverse | Disabled |  Enabled |
| Bit 6-0 | Character |  |  |


## VGA80x40 Character Attributes

Address: #8C80-#98FF

These memory locations control the attributes character displayed on the screen in VGA80x40 mode. This address block comprises 3,200 location, one byte for each of the 80x40 character.

These memory locations are read/write.

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Semigraphics | Disabled |  Enabled |
| Bit 6 | Foreground Colour | No Red | Red |
| Bit 5 | Foreground Colour | No Green | Green | 
| Bit 4 | Foreground Colour  | No Blue | Blue |
| Bit 3 | Underline | Disabled | Enabled |
| Bit 2 | Background Colour | No Red | Red |
| Bit 1 | Background Colour | No Green | Green | 
| Bit 0 | Background Colour  | No Blue | Blue |