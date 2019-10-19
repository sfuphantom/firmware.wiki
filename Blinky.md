# VCU Blinking LEDs

LEDs are the best! They are the fundamental component to any good debugging or disco party. Let's blink some LEDs on the VCU.

## Classic GIO
This tutorial assumes you have done project 0 before. If you have not, please go to the Home page on the right and review it. 

1. Figure out which pins of the VCU have LEDs attached. For this we will need the [schematic](https://github.com/sfuphantom/vcu-hw/blob/rev2/PHANTOM_VCU/PHANTOM_VCU.pdf). 

2. Hit the download button on the top right of the github page, otherwise the schematic is a little hard to read.
3. Take a look at page 7. There are some LEDs that can be turned on here. 

![image](https://user-images.githubusercontent.com/18123877/67139031-33884080-f200-11e9-85f6-e193d53bb05f.png)
***

4. Note the label attached to each one: K1_EN, K2_EN, K3_EN. These are important to make the connection with the microcontroller pins. 

5. Check out page 4. The big yellow rectangle in the middle represents the TMS570 microcontroller. On the right you can see that the K1_EN, K2_EN, and K3_EN pins are connected to some GIO pins on the TMS570. 

![image](https://user-images.githubusercontent.com/18123877/67139056-82ce7100-f200-11e9-8451-ff31106e118a.png)
***

6. Using this information, blink the LEDs the same way you would in Project 0. (Halcogen initialization & CCS code)

**NOTE**: When creating the Halcogen project, make sure to select the **TMS570LS1227PGE**. When creating the CCS project, make sure you select the SEGGER J-Link Emulator as the Connection, and the TMS570LS1227 as the Device.

7. Try out different LED patterns, check out how the pin numbers correlate to the order of the LEDs on the physical circuit board.