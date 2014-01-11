Create a new directory called AtomGodil and copy the Top.bit file to this directory

Create the PROM File:
=====================

Start iMPACT 10.0

Choose "create a new project" and click OK

Choose "Prepare a PROM file" and click Next

Select 3rd Party SPI PROM
PROM File Name GodilPROM
In Location, browse to the AtomGodil folder
All other values leave as default and click Next

Select Auto Select PROM Density and click Next

Click Finish

In the Add Device popup that appears, click OK.

In the File Browser, browse to the Top.bit and select Open

In the Add Device popup that appers, click No, then Click OK

From the top menu, select Operations/Generate File...

Exit iMPACT, and don't bother saving the project

Program the PROM File into the GODIL:
=====================================

Start iMPACT 10.0

Choose "create a new project" and click OK

Select "Configure Device using Boundary-Scan (JTAG)"

Click Finish

Select Enable Programming of SPI Flash Device Attached to this FPGA

Choose Top.bit and click Open

Select the GODILProm.mcs file and click Open

Select the following SPI Flash Device: M25P16 and click OK

Hilight the Attached Flash device on the left and make sure the Verify and Erase Before Programming check boxes are ticked, then click OK

From the top menu, select Operations/Program...

Programming should take about 40 seconds. Look carefully for any errors.

Exit iMPACT, and don't bother saving the project
