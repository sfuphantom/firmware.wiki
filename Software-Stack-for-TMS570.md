## This is a diagram of the software stack for the TMS570. The TMS570 is used in our vehicle for both the VCU and BMS. 

![image](https://user-images.githubusercontent.com/18123877/72478983-0c61f080-37a8-11ea-93a3-f4f59d064347.png)

The lowest layer is the platform layer. This contains the TMS570LS1227 IC held on the VCU (and BMS Master) PCBs. 

The layer above is the Halcogen drivers layer. Halcogen automatically generates APIs for using the low level peripheral drivers of the MCU, based on an easy-to-use GUI.

The phantom wrappers layer is a very thin layer wrapped around the most-used halcogen drivers. They make it easier to use the communication protocols like UART, SPI, I2C, and CAN. The CAN driver is the most useful since it includes all our specific vehicle CAN messages. 

The device drivers layer is a collection of small libraries for each of the ICs and sensors used in the vehicle. These usually are using communication protocols to gather data, and provide easy APIs that abstract any configuration or register-setting with the sensor/IC. 

The top-most layer is a freeRTOS-based application layer. This is where the vehicle functions and state machine are held. 


