Here are some of the common terms and acronyms we use. Click the links to learn more.

- [ADC](https://www.arrow.com/en/research-and-events/articles/engineering-resource-basics-of-analog-to-digital-converters) Analog to Digital Converter, this allows us to read analog voltages from sensors and use them in a digital form the microcontroller likes.

- [AIR](https://www.reddit.com/r/FSAE/comments/9neuzb/newbie_electrical_questions/) - Accumulator Isolation Relay, this is a big power switch that separates the high voltage battery from the motor controller.

- [BMS](https://batteryuniversity.com/learn/article/how_to_monitor_a_battery) - Battery Management System, this ensures our battery cells are running safely.

- [CAN](https://www.csselectronics.com/screen/page/simple-intro-to-can-bus/language/en) - Controller Area Network, this is a really reliable and robust 2-wire serial communication protocol used in almost every car today.

- [DAC](https://en.wikipedia.org/wiki/Digital-to-analog_converter) - Digital to Analog Converter, this allows the microcontroller to send out analog voltages.

- [HALCoGen](http://www.ti.com/tool/HALCOGEN) - Hardware Abstraction Layer Code Generator, this is a GUI-type interface that allows us to select all the drivers and pin initializations we want (i.e. GPIOs, ADC, SPI, CAN, etc..). It then auto-generates the low-level driver code for us to use in Code Composer.

- HV - High Voltage, per the SAE rules this is any voltage greater than 60V.

- [I2C](https://learn.sparkfun.com/tutorials/i2c/all) - Inter-Integrated Circuit, this is a 2-wire serial communication protocol, used often for small sensors and LCDs.

- [J-Link](https://www.segger.com/products/debug-probes/j-link/) - This is a debugger from Segger, it allows us to debug code on our microcontroller.

- [JTAG](https://www.xjtag.com/about-jtag/what-is-jtag/) - Joint Test Action Group, this is the protocol used by debuggers to interact with the microcontroller.

- [Logic Analyzer](https://blog.saleae.com/what-is-a-logic-analyzer/) - Testing device that acts as a digital oscilloscope. It is used for testing communication protocols mostly.

- LV - Low Voltage, per the SAE rules this is any voltage below 60V.

- [MCU](https://marvelcinematicuniverse.fandom.com/wiki/Marvel_Cinematic_Universe) - Marvel Cinematic Universe (MicroController Unit)

- [SPI](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/all) - Serial Peripheral Interface, this is a 4-wire serial communication protocol, very commonly used due to its high speed.

- [TMS570](http://www.ti.com/microcontrollers/hercules-safety-mcus/overview.html) - TI's Hercules line of microcontrollers, it is a ARM Cortex R4 and is automotive safety certified.

- [UART](https://learn.sparkfun.com/tutorials/serial-communication/uarts) - Universal Asynchronous Receiver Transmitter, this is a 2-wire serial communication protocol, our team uses it for BMS communication and displaying data on a laptop serial port.

- [VCU](https://github.com/sfuphantom/firmware/wiki/VCU-&-TMS570s) - Vehicle Control Unit, this is the main microcontroller in our vehicle.

- [XDS110](http://www.ti.com/tool/TMDSEMU110-U) - This is a debugger from TI, it is built in to the TMS570 launchpad.