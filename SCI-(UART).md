# VCU Serial Interface

The TMS570 has capability for two different SCI (Serial Communication Interface) modules. (Note that SCI is the same concept as UART.) One is a normal SCI module, SCI1, the other is a LIN module which can be used as SCI, called SCI2. 

The launchpad uses SCI2 for serial communications with the PC. The VCU uses SCI1 for serial communications with the PC. The BMS Master (same circuit board the VCU uses) of course also uses SCI1 for serial communication with the PC, but also uses SCI2 for serial communications with the BMS slaves. 

## Halcogen Setup
1. Create a new project with the TMS570LS1227PGE.

2. Once created, go to the Driver Enable tab and select 'Enable SCI Driver'. (Note that for the launchpad, you would select SCI2 driver, SCILIN:LIN in SCI mode)

![image](https://user-images.githubusercontent.com/18123877/67139221-6fbca080-f202-11e9-90bb-ed58d626a109.png)
***
3. In the PINMUX tab, select SCI. 

![image](https://user-images.githubusercontent.com/18123877/67139232-8b27ab80-f202-11e9-9a3d-00ecba1985d8.png)
***
4. In the SCI tab, make sure the RX INT is selected.

![image](https://user-images.githubusercontent.com/18123877/67139242-a98da700-f202-11e9-9259-ad8b7baa8ebc.png)
***
5. Set the data format as shown below, baudrate 9600, 8 bit length, 2 stop bits, no parity.

![image](https://user-images.githubusercontent.com/18123877/67139248-cc1fc000-f202-11e9-97d6-0a949ac285ac.png)
***
6. In the VIM, make sure SCI Level 0 Interrupt is selected. 

![image](https://user-images.githubusercontent.com/18123877/67139261-04270300-f203-11e9-8ad3-191176806707.png)
***

The Halcogen should now be ready. Click generate code and proceed to Code Composer.

## Code Composer Setup
1. Create a new project. Select the TMS570LS1227 as the Target and the SEGGER J-Link Emulator as the Connection. 

2. Make sure to select an Empty Project. Do not select one with a main.c file as Halcogen generates sys_main.c for you already.

3. Set the project name to be the same as the Halcogen project you just created.

![image](https://user-images.githubusercontent.com/18123877/67139347-20776f80-f204-11e9-83ed-4353ed95a59e.png)
***
5. Create the project.

6. Include the 'include' folder in the file search path. Right click your project and select 'properties'.

7. In sys_main.c include the sci.h header file and create a char "command". This will hold the received characters from the serial terminal.

![image](https://user-images.githubusercontent.com/18123877/67139374-6c2a1900-f204-11e9-994a-dccfdb44057a.png)
***
8. Fill out the code below. Note that it is identical to the launchpad SCI, except that we use sciREG instead of scilinREG.

![image](https://user-images.githubusercontent.com/18123877/67139390-967bd680-f204-11e9-86dd-e9a13ae237f3.png)
***
9. Make sure you have these notification functions at the bottom of sys_main.c. sciNotification is the ISR (interrupt service routine) for that SCI Level 0 interrupt we initialized. The interrupt fires whenever the user enters a character into the terminal. The function itself will echo back that character so you can actually see it show up in the terminal, and waits to receive the next one.

![image](https://user-images.githubusercontent.com/18123877/67139447-23269480-f205-11e9-8fab-d76ae6979b60.png)
***
10. Run the code, open up a terminal and see if it works! You should also see some LEDs light up on the VCU whenever you are typing things into your terminal. 