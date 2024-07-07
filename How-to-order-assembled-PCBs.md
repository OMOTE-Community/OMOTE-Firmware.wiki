OMOTE is an open-source DIY project and is currently not officially for sale. However, you can use the files in this GitHub repository to order your own assembled PCBs. This guide explains how to order from JLCPCB, but various other manufacturers like PCBWay also offer assembly. JLCPCB has the advantage that they have direct access to the components from LCSC, so you don't have to worry about procurement. In any case, ordering assembled PCBs in small batches is very expensive. You can try to order 5 or more PCBAs and resell spare PCBs to the community (Discord) to make some money back.

### 1. PCB Specifications

Go to https://cart.jlcpcb.com/quote and upload the file [gerber.zip](https://github.com/CoretechR/OMOTE/blob/main/PCB/production/gerber.zip). After uploading, the website will show a preview. Layers and dimensions are automatically selected. You can choose the number of PCBs in steps of five. The PCB thickness should be left at 1.6mm or else the 3D-printed case won't fit right. The solder mask color can be chosen freely and only affects the manufacturing time slightly. For the surface, you can choose between HASL (tin) and ENIG (gold). ENIG is more expensive and gives the PCBs an even, gold surface. HASL is the budget option, but should also work fine in this case. Optionally you can have the JLCPCB order number remoted from the board. 

![grafik](https://github.com/CoretechR/OMOTE/assets/13223470/9bc2a864-b475-4bc0-b704-f2ac53b65507)

### 2. Assembly Specifications

Click on the toggle button on "PCB Assembly" and a new set of options appears. Select standard as the PCBA type and choose Both Sides for the assembly. JLCPCB will add their own rails to the board, which can later be snapped off. Make sure to select "confirm parts placement" so you can confirm the placement before manufacturing. There are some ways to reduce costs: You can select to populate only a few (2 minimum) PCBs. You can also solder the buttons yourself and have JLCPCB only assemble the top side. Press confirm to continue.

![grafik](https://github.com/CoretechR/OMOTE/assets/13223470/b7206fe2-bb68-4f6c-b789-f745417a3a78)

### 3. Assembly Details

In the new window, click next to continue to the bill of materials. Here you need to add two files: The BOM contains the part designators and their LCSC order numbers. The CPL file contains the positions and rotations of these parts. You can use the ready-made file from the [production](https://github.com/CoretechR/OMOTE/tree/main/PCB/production) folder in the OMOTE repository:
* [BOM.xlsx](https://github.com/CoretechR/OMOTE/tree/main/PCB/production/BOM.xlsx)
* [CPL.csv](https://github.com/CoretechR/OMOTE/tree/main/PCB/production/CPL.csv)

Click "Process BOM & CPL" to continue. 
Now you should see a list of all parts, their cost and their availability status. It might happen, that a part is temporarily out of stock, like here: 

![grafik](https://github.com/CoretechR/OMOTE/assets/13223470/1da3e468-c336-4d5a-8f0a-f221f6ee5814)

In this case, LCSC offers this diode from different manufacturers. You can simply click on the part, select "search part" and pick a replacement. 

The IR-LED (D2) is special as it is a through-hole component and must be assembled by hand. You can buy it separately and solder it yourself or choose the "BOM with D2.xlsx". In that case, someone from JLCPCB will ask you how they should assemble this part, which might lead to some delays.

After clicking next, you will see a 3D preview of the assembled PCB. The CPL.csv should already contain the correct part positions and rotations. You can still double-check the preview and compare it to the KiCad layout. 

![grafik](https://github.com/CoretechR/OMOTE/assets/13223470/ac9a289f-985b-44a7-ba02-1559e563a698)

On the next page, you can check the cost and finally add the PCBA to your shopping cart. 

![grafik](https://github.com/CoretechR/OMOTE/assets/13223470/11012005-1bc5-45d5-a4e5-fe008b40bd81)

After ordering your assembled boards, a technician looks at your files and you will have a last chance to confirm the data before it is manufactured. If there are no questions or issues, the boards should be ready to ship after a week.