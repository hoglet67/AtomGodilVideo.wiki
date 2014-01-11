All of the following registers are write-only

## SID Registers

Address: #BDC0-#BDDC or #9FE0-#9FFC

See the SID Datasheet for the function of these registers.

## Mode Extension Register

Address: #BDE0 or #9FC0

Default value: #82

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | VGA80x40 Mode  | Disabled | Enabled |
| Bit 6 | Unused | | |
| Bit 5 | Unused | | |
| Bit 4 | Unused | | |
| Bit 3 | Unused | | |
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

Address: #BDE1 or #9FC1

Default value: #00

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Enable Character Writing  | Disabled | Enabled |
| Bit 6-0 | Character Address | | |

***

## VGA80x40 Hardware Cursor Column Register

Address: #BDE2 or #9FC2

Default value: #00

This register controls the horizontal character position of the cursor in the VGA80x40 mode. Legal values are from 0 to 79, with 0 being the left most column.

***

## VGA80x40 Hardware Cursor Row Register

Address: #BDE3 or #9FC3

Default value: #00

This register controls the vertical character position of the cursor in the VGA80x40 mode. Legal values are from 0 to 39, with zero being to top most row.

## VGA80x40 Control Register 1

Address: #BDE4 or #9FC4

Default value: #82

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

Address: #BDE5 or #9FC5

Default value: #00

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

## Character Data Registers

Address: #BDF0-#BDFB or #9FD0-#9FDB

These 12 registers allow the character selected by the Character Address register to be re-programmed.

Each character is 8 horizontal pixels by 12 vertical pixels. There is one register for each row of the character. Bit 7 corresponds to the left most pixel, and Bit 0 the right most pixel.

## VGA80x40 Characters

Address: #8000-#8C7F

(3200 locations = 80x40)

## VGA80x40 Attributes

Address: #8C80-#98FF

(3200 locations = 80x40)

| Bit | Description |  0   |  1   |
|----------|----------------|-----|-----|
| Bit 7 | Semigraphics | Disabled |  Enabled|
| Bit 6 | Foreground Colour | No Red | Red |
| Bit 5 | Foreground Colour | No Green | Green | 
| Bit 4 | Foreground Colour  | No Blue | Blue |
| Bit 3 | Underline | Disabled | Enabled |
| Bit 2 | Background Colour | No Red | Red |
| Bit 1 | Background Colour | No Green | Green | 
| Bit 0 | Background Colour  | No Blue | Blue |
