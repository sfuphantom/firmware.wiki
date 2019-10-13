# Welcome to the firmware wiki!

Team Phantom writes embedded C firmware on a TI Hercules microcontroller. We use a **TMS570LS12**, currently in the **LAUNCHPADXL2** format. The launchpad can be seen below and here: [LAUNCHXL2-TMS57012](https://www.digikey.ca/product-detail/en/texas-instruments/LAUNCHXL2-TMS57012/296-41109-ND/)

![Launchpad](http://www.ti.com/diagrams/med_launchxl2-tms57012_jmi_0008_sm.jpg)

> Send a message to Jarod on slack if you don't have a launchpad

## Getting Started
Start here to set up your dev environments, and compile code for the first time on the launchpad.
- [Project 0!](http://processors.wiki.ti.com/index.php/LAUNCHXL2_TMS57012:_Project_0) This is how you first start up once 
you have your launchpad, and write your first blinky code.
  - It will go through how to download Code Composer Studio and Halcogen. Halcogen generates the lower level drivers for us to use on the microcontroller.
  - Also, in general, when using Halcogen, use 2k resolution at 100% display in case buttons/check box are not in place

- When you've finished Project 0, browse through the TMS570 information below. Then move on to the **Next Steps in Learning** section to continue with more tutorials.

## TI TMS570122x Information

The following info can be found here: [TI TMS570LS12 WIKI](http://processors.wiki.ti.com/index.php/LAUNCHXL2-TMS57012)

Launchpad info:
- [Jumper settings](http://processors.wiki.ti.com/index.php/LAUNCHXL2_TMS57012:_JumperSettings) - different jumpers will provide connections between different parts of the board
- [Schematics](http://processors.wiki.ti.com/images/c/c1/LAUNCHXL2_TMS57012_RM46_REVA.pdf) - useful when you need to see which pins map to what outputs
- [Board design and parts](http://processors.wiki.ti.com/images/f/f6/LAUNCHXL2_TMS57012_RM46_REVA_Eagle.zip) - if you are curious about the pcb design of the launchpad

Microcontroller info:
- [Datasheet](http://www.ti.com/lit/pdf/spns190) - explains overview of the MCU, footprint, pin count, pin mux/IO
- [Technical Reference Manual](http://www.ti.com/lit/ug/spnu515c/spnu515c.pdf) - huge document, use as a reference when needed, has every single thing about the microcontroller

HET pins as GIO:
- [Forum post](http://e2e.ti.com/support/microcontrollers/hercules/f/312/t/443311?How-to-us-HET-pins-as-GPIO-) - Although the TMS570 has two GPIO ports (A and B), only a few are exposed in our package (144LQFP). Turns out we can make use of the HET pins as general purpose I/O luckily.

Code Composer Studio:
- Download Code Composer Studio [here](http://processors.wiki.ti.com/index.php/Download_CCS).

HALCoGen (Hardware Abstraction Layer Code Generator):
- Download HALCoGen [here](http://www.ti.com/tool/HALCOGEN).


J-link Support:
- [Adding J-link to CCS as a debugger](https://www.segger.com/products/debug-probes/j-link/technology/ides/ti-code-composer/) - Needed to use the J-link to debug any of the VCUs in Code Composer Studio

SCI for VCU REV2:
- [FTDI FT230 Driver](https://www.ftdichip.com/Drivers/D2XX.htm) - FTDI driver required for the UART/SCI to USB converter on the VCU. (Allows communication between VCU and PC serial terminal)

freeRTOS for VCU REV2:
- [freeRTOS Halcogen port to TMS570LS1227PGE](http://www.ti.com/lit/an/spna237/spna237.pdf) - Needed since Halcogen doesn't provide a specific configuration for our MCU variant. 
  * Follow the above link, the last step of the tutorial is to change the linker file. This sets up the memory addresses of the MCU, and defines where freeRTOS will be stored. Because we are creating our own TMS5701227PGE_FREERTOS port, we need to specify these ourselves.
  * In Code Composer, select the existing Halcogen-generated linker file (sys_link.cmd) in the lefthand projects pane underneath your source folder. Right click it and select 'Exclude from Build'. Instead of typing it out like the tutorial shows, download [this linker file](https://drive.google.com/file/d/11EAmr2052TALEpvosiloZ6-3n_6EoCpF/view?usp=sharing) and paste it into your source folder. 
  * (We have to do this since Halcogen will keep trying to regenerate the wrong linker whenever we want to change any other halcogen driver parameter. There's [another alternative](https://e2e.ti.com/support/microcontrollers/hercules/f/312/t/350144?Halcogen-and-linker-file) that is a little less clean but does the job too.)
## Next Steps in Learning

Once you have set up your launchpad and mastered Project 0, you're ready for the next steps! Below you will find a series of videos on different peripherals of our microcontroller. You'll learn how to communicate using different serial protocols, how to read sensors using analog to digital converters, output pulse-width modulated waves and a lot more..

- If you would like another quick overview of [Creating a project and using Halcogen](
https://www.youtube.com/watch?v=RB5lAcAtwx0&index=16&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6)

- [Using the SCI for UART Communication](https://www.youtube.com/watch?v=PpalANwuzIo&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6&index=19) - Check out [this](https://github.com/sfuphantom/firmware/files/3203704/3716.SCI_RX_exercise.pdf) file to see the code more clearly

- [Using the 12-bit ADC for analog inputs](https://www.youtube.com/watch?v=YOBWhFE0LZg&t=1s) - (hint: you may need to look in the schematics to find out what pin our ambient light sensor is)

- [Using the NHET to generate PWM (pulse-width modulation)](https://www.youtube.com/watch?v=O1BlOvi8Sn0&index=18&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6)

- [MibSPI Overview](https://www.youtube.com/watch?v=kfQSalFZuPQ&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6&index=13) - Multi-input buffered SPI, basically a faster version of SPI (for bonus points: figure out how many different SPI and MibSPI buses are on our microcontroller - TMS570LS1224/1227)

- [CAN Communication](https://www.youtube.com/watch?v=TrKQN-sor-s&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6&index=14) - This is vital to be able to communicate in the automotive industry
(can be a bit tricky, might be helpful to take a look at the examples folder as well)

## freeRTOS Learning
After becoming comfortable with some of the peripherals on the TMS570, you're ready to enter the world of real time operating systems! Follow the links below to learn more about how freeRTOS works and the details behind its operation. It's highly encouraged to create your own mini projects that build upon these fundamentals. 

- [What is freeRTOS?](http://socialledge.com/sjsu/index.php/FreeRTOS_Tutorial) - Intro to the functions and basics of freeRTOS. Read through the document and watch the Youtube videos linked inside.

- [freeRTOS Blinky LEDs with 2 Tasks](https://e2e.ti.com/support/archive/launchyourdesign/m/boosterpackcontest/666075) - Create two tasks, each one to blink an LED at a different frequency.
- [freeRTOS Intro & VCU Initial Code](https://docs.google.com/presentation/d/17uuB0VvrH2xczvabXV6e7dGGPUkRXGiUy5f6Qywzq4k/edit?usp=sharing) - Elvis' presentation on a high level intro to freeRTOS. Also explains the two main tasks in the initial VCU code.

- [freeRTOS Project 0](http://hwtourist.blogspot.com/2013/08/hercules-launchpad-freertos-project-0.html) - Setting up freeRTOS in Halcogen with the TMS570. Creates two tasks and sends data between them with a queue. 

- [freeRTOS Notes from Soroush](https://drive.google.com/drive/folders/1bTWNZHDc-WTdab3haZyTCMZ8r35ohnEH?usp=sharing) - Read these reports, they explain a lot about freeRTOS!

NOTE: If using a Launchpad or VCU REV0, make sure to select TMS570LS1224PGE_FREERTOS in Halcogen. If using a VCU REV1 or above, the MCU is a TMS570LS1227PGE which does NOT have a freeRTOS version in Halcogen. [This document](http://www.ti.com/lit/an/spna237/spna237.pdf) needs to be followed to create the right Halcogen setup.

![Logo_Underline_Purple](https://user-images.githubusercontent.com/18123877/57973206-0fc38480-795a-11e9-927f-67041a1900e5.png)

