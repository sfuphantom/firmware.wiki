Here are some of the common errors we've run into, and the solutions we've found that fix them.

### 1) If you are getting the error of unable to open source file "stdint.h"

![Error](https://user-images.githubusercontent.com/18123877/57494378-c4d0af80-727d-11e9-9508-9901881bb2f3.png)

Solution: Try to see that all your include files are correct also ensure that you are using the proper connection type, as shown below 

![Includes](https://user-images.githubusercontent.com/18123877/57494397-e7fb5f00-727d-11e9-9523-f9fed4dfba4a.png)

![Debugger Connection](https://user-images.githubusercontent.com/18123877/57494414-f6e21180-727d-11e9-99ec-8f965516085a.png)

### 2) If you're getting an error "Cannot open source file F021.h" - shown below. 

![F021Error](https://user-images.githubusercontent.com/33042545/57495211-f8add400-7281-11e9-9467-d60882ab6c35.PNG)

Solution: Check to ensure you have the include files as shown below. 

![1](https://user-images.githubusercontent.com/33042545/57495213-fba8c480-7281-11e9-80e9-7e26b6b146e0.png)
![2](https://user-images.githubusercontent.com/33042545/57495215-fd728800-7281-11e9-8f10-23d66f3c2af2.png)
![3](https://user-images.githubusercontent.com/33042545/57495216-fea3b500-7281-11e9-9a7e-75983353af0f.png)
![4](https://user-images.githubusercontent.com/33042545/57495219-006d7880-7282-11e9-9754-36e810904346.png)

### 3) The following ''LoopBackType_t" error occurred when implementing mibSPI:
 
![1](https://user-images.githubusercontent.com/33042545/57496225-aa4f0400-7286-11e9-9194-2f452d4f2ad5.png)

Solution: Replace "Digital" with "Digital_Lbk". 

![2](https://user-images.githubusercontent.com/33042545/57496226-aa4f0400-7286-11e9-9df4-f8804069b0b8.png)

### 4) Error: Program "make" is not found in PATH. 

This is likely due to something wrong with your build configurations. This can often happen when importing projects across different versions of CCS.

![image](https://user-images.githubusercontent.com/18123877/61509107-e5b23100-a9a1-11e9-876c-c0ffa14b9fec.png)

Solution: Check the 'Use default build configuration' checkbox. Found by right-clicking project, selecting properties and navigating to C/C++ Build:

![image](https://user-images.githubusercontent.com/18123877/61509009-71778d80-a9a1-11e9-9533-b6968ce348bf.png)

### 5) Run Time Support Library not found: 

![image](https://user-images.githubusercontent.com/18123877/61509802-2f504b00-a9a5-11e9-97df-460eb980f587.png)

Solution: Navigate to project properties and select the Run Time Support library to be automatic.

![image](https://user-images.githubusercontent.com/18123877/61509838-53139100-a9a5-11e9-995f-8f8820190b9e.png)

### 6) Cannot find file libc.a

![image](https://user-images.githubusercontent.com/18123877/61509885-763e4080-a9a5-11e9-8d9c-e015b8b7b1da.png)

Solution: in the ARM Linker File Search Path of Project Properties, include the file and directories as shown below.

![image](https://user-images.githubusercontent.com/18123877/61509962-c917f800-a9a5-11e9-92b4-db34eafc473b.png)

### 7) Debugging not launching

![image](https://user-images.githubusercontent.com/18123877/61510205-cff33a80-a9a6-11e9-9180-6a2e2528a704.png)

Solution: Check the auto-run after launch checkbox 

![image](https://user-images.githubusercontent.com/18123877/61510275-07fa7d80-a9a7-11e9-9e8d-61cd71c6f662.png)