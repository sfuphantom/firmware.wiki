# Welcome to the firmware wiki!

Team Phantom writes embedded C firmware on a TI Hercules microcontroller. We use a TMS570LS1224, currently in the LAUNCHPADXL2 format. The launchpad can be seen here:

https://www.digikey.ca/product-detail/en/texas-instruments/LAUNCHXL2-TMS57012/296-41109-ND/5213135

Send a message to Joe and Will on slack to see if he has any extra launchpads.
EDIT: We just ordered 5 new ones :)

## TI TMS570 Information

The following info can be found here: http://processors.wiki.ti.com/index.php/LAUNCHXL2-TMS57012

Getting started:
* Project 0! This is how you first start up once you have your launchpad (http://processors.wiki.ti.com/index.php/LAUNCHXL2_TMS57012:_Project_0)

Launchpad info:
* jumper settings - different jumpers will provide connections between different parts of the board
* schematics - useful when you need to see which pins map to what outputs
* board design and parts - if you are curious about the pcb design of the launchpad

Microcontroller info:
* Datasheet - huge document, use as a reference when needed, has every single thing about the microcontroller

## Next Steps in Learning

Once you have set up your launchpad and mastered Project 0, you're ready for the next steps! Below you will find a series of videos on different peripherals of our microcontroller. You'll learn how to communicate using different serial protocols, how to read sensors using analog to digital converters, output pulse-width modulated waves and a lot more..

* [OPTIONAL] If you would like another quick overview of creating a project and using Halcogen
https://www.youtube.com/watch?v=RB5lAcAtwx0&index=16&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6

* Using the SCI for UART Communication
https://www.youtube.com/watch?v=PpalANwuzIo&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6&index=19

* Using the 12-bit ADC for analog inputs
(hint: you may need to look in the schematics to find out what pin our ambient light sensor is)
https://www.youtube.com/watch?v=YOBWhFE0LZg&t=1s

* Using the NHET to generate PWM (pulse-width modulation)
https://www.youtube.com/watch?v=O1BlOvi8Sn0&index=18&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6

* MibSPI Overview - Multi-input buffered SPI, basically a faster version of SPI
(for bonus points: figure out how many different SPI and MibSPI buses are on our microcontroller - TMS570LS1224)
https://www.youtube.com/watch?v=kfQSalFZuPQ&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6&index=13

* CAN Communication - This is vital to be able to communicate in the automotive industry
(can be a bit tricky, might be helpful to take a look at the examples folder as well)
https://www.youtube.com/watch?v=TrKQN-sor-s&list=PLISmVLHAZbTTsPaPRmme9Rbqy5GNWHyR6&index=14



