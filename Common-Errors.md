Here are some of the common errors we've run into, and the solutions we've found that fix them.

### 1) If you are getting the error of unable to open source file "stdint.h"

![Error](https://user-images.githubusercontent.com/18123877/57494378-c4d0af80-727d-11e9-9508-9901881bb2f3.png)

**Solution**: Try to see that all your include files are correct also ensure that you are using the proper connection type, as shown below 

![Includes](https://user-images.githubusercontent.com/18123877/57494397-e7fb5f00-727d-11e9-9523-f9fed4dfba4a.png)

![Debugger Connection](https://user-images.githubusercontent.com/18123877/57494414-f6e21180-727d-11e9-99ec-8f965516085a.png)

### 2) If you're getting an error "Cannot open source file F021.h" - shown below. 

![F021Error](https://user-images.githubusercontent.com/33042545/57495211-f8add400-7281-11e9-9467-d60882ab6c35.PNG)

**Solution**: Check to ensure you have the include files as shown below and ARM Linker search path. 

Arm Linker > File Search Path,
<br /> On MAC: <br />
![1](https://user-images.githubusercontent.com/32022111/138615534-80ba7061-4467-4a1d-b2a0-d4ad924e7d17.png)
<br /> On Windows: <br />
![2](https://user-images.githubusercontent.com/32022111/138615581-ade2d149-ed8c-4f5c-829d-4250514a48f7.png)
<br /> Arm Compiler > Include Options,
<br /> On MAC: <br />
![3](https://user-images.githubusercontent.com/32022111/138615690-ffcd7726-6032-4ee4-a798-e49f6656d243.png)
<br /> On Windows: <br />
![4](https://user-images.githubusercontent.com/32022111/138615696-b101dcdf-ac62-4441-8689-9600ae56549b.png)

### 3) The following ''LoopBackType_t" error occurred when implementing mibSPI:
 
![1](https://user-images.githubusercontent.com/33042545/57496225-aa4f0400-7286-11e9-9194-2f452d4f2ad5.png)

**Solution**: Replace "Digital" with "Digital_Lbk". 

![2](https://user-images.githubusercontent.com/33042545/57496226-aa4f0400-7286-11e9-9df4-f8804069b0b8.png)

### 4) Error: Program "make" is not found in PATH. 

This is likely due to something wrong with your build configurations. This can often happen when importing projects across different versions of CCS.

![image](https://user-images.githubusercontent.com/18123877/61509107-e5b23100-a9a1-11e9-876c-c0ffa14b9fec.png)

**Solution**: Check the 'Use default build configuration' checkbox. Found by right-clicking project, selecting properties and navigating to C/C++ Build:

![image](https://user-images.githubusercontent.com/18123877/61509009-71778d80-a9a1-11e9-9533-b6968ce348bf.png)

### 5) Run Time Support Library not found: 

![image](https://user-images.githubusercontent.com/18123877/61509802-2f504b00-a9a5-11e9-97df-460eb980f587.png)

**Solution**: Navigate to project properties and select the Run Time Support library to be automatic.

![image](https://user-images.githubusercontent.com/18123877/61509838-53139100-a9a5-11e9-995f-8f8820190b9e.png)

### 6) Cannot find file libc.a

![image](https://user-images.githubusercontent.com/18123877/61509885-763e4080-a9a5-11e9-8d9c-e015b8b7b1da.png)

**Solution**: in the ARM Linker File Search Path of Project Properties, include the file and directories as shown below.

![image](https://user-images.githubusercontent.com/18123877/61509962-c917f800-a9a5-11e9-92b4-db34eafc473b.png)

### 7) Debugging not launching

![image](https://user-images.githubusercontent.com/18123877/61510205-cff33a80-a9a6-11e9-9180-6a2e2528a704.png)

**Solution**: Check the auto-run after launch checkbox 

![image](https://user-images.githubusercontent.com/18123877/61510275-07fa7d80-a9a7-11e9-9e8d-61cd71c6f662.png)

### 8) adcIsConversionComplete infinite loop

If your code is stuck in this infinite loop, you are just waiting for the ADC in the microcontroller to finish conversion and set a flag in the registers. If the flag is never set then there is likely a hardware issue inside the IC and the loop will never exit. 

Online forums say this is simply a hardware issue and the microcontroller should be replaced.

![image](https://user-images.githubusercontent.com/18123877/75621501-0488c080-5b4a-11ea-83ee-448e9034cf15.png)

### 9) Error: too few arguments in function call (for ltoa function)

This usually means you have missed an argument in the function call. If it is for ltoa and you only have 2 arguments but it wants 3, this could be that you are using too new of a compiler. 

![image](https://user-images.githubusercontent.com/18123877/96660939-ccfc9d80-12ff-11eb-8fca-ac604568f913.png)

**Solution**: Switch to a v18 compiler version. 

![image](https://user-images.githubusercontent.com/18123877/96661098-26fd6300-1300-11eb-8f60-8b253ee4ef73.png)

### 10) ERROR: mklib: gmake error during rtsv744_A_be_v3D16_eabi.lib build

This means that the expected runtime support library was not found. 

![image](https://user-images.githubusercontent.com/18123877/96661226-6d52c200-1300-11eb-9fe1-2d8b6aa4e26a.png)


**Solution**: Download the file and include it in the proper folder. It should now be found even if set as automatic in the runtime support library section of the Project Properties. If still not found then navigate and select if specifically.
 
![image](https://user-images.githubusercontent.com/18123877/96661269-86f40980-1300-11eb-882f-96b8847eba64.png)

# freeRTOS Errors

### 1) unresolved symbol vApplicationMallocFailedHook, first referenced in ./source/os_heap.obj

If you have this error, then you have likely selected the 'Use Malloc Failed Hook' checkbox in Halcogen. 

![image](https://user-images.githubusercontent.com/18123877/66723214-51ead800-edcb-11e9-822d-18be7ca678a8.png)

**Solution 1**: To solve the error, deselecting the checkbox should work. Alternatively, you can set the configUSE_MALLOC_FAILED_HOOK parameter to 0 in FreeRTOSConfig.h, which is essentially what HalcoGEN is changing with its checkbox.

![image](https://user-images.githubusercontent.com/18123877/66723319-6e3b4480-edcc-11e9-89b7-b6c8d813a404.png) 

If you actually need to use the Malloc Failed Hook, then you need to read a bit about it [here](https://drive.google.com/file/d/1Brwfy3_d-BbTyghljIZgeDwFgw1u1aIK/view?usp=sharing)on page 68. When freeRTOS attempts to allocate memory for something (tasks,queues,semaphores, etc...) it needs to use C's 'malloc' function which allocates memory on the **heap**. If that allocation fails for some reason, you can provide a function/callback/hook that does some error handling. This function is called vApplicationmallocFailedHook().

![image](https://user-images.githubusercontent.com/18123877/66723232-8d85a200-edcb-11e9-8d73-c52138c78110.png)

**Solution 2**: create the function in your application (sys_main.c) that does whatever you need in case of this memory allocation failure error.

![image](https://user-images.githubusercontent.com/18123877/66723297-2f0cf380-edcc-11e9-8e92-3d1cc4506443.png)

### 2) unresolved symbol vPortYieldWithinAPI, first referenced in ./source/sys_vim.obj

HalcoGEN spelled 'Yield' wrong -_- ... Make sure you follow their spelling for this function otherwise you'll get errors. 

![image](https://user-images.githubusercontent.com/18123877/66723818-801fe600-edd2-11e9-8152-108c86dc4aad.png)

### 3) unresolved symbol vPreemptiveTick, first referenced in ./source/sys_vim.obj

![image](https://user-images.githubusercontent.com/18123877/69485205-117e7100-0df1-11ea-8163-2ea64b203ad1.png)

You need to make sure the ISR in the VIM is listed as **vPortPreemptiveTick **for this to work properly.. 

![image](https://user-images.githubusercontent.com/18123877/66723818-801fe600-edd2-11e9-8152-108c86dc4aad.png)

### 4) unresolved symbol xQueueCreateCountingSemaphoreStatic, first referenced in ./source/os_mpu_wrappers.obj	or unresolved symbol xQueueCreateMutexStatic, first referenced in ./source/os_mpu_wrappers.obj

**Solution**: Static allocation of memory is something new in freeRTOS V9. It allows RAM to be statically allocated at compile time. For these static functions, you need to make sure the configSUPPORT_STATIC_ALLOCATION parameter is set to 1 in FreeRTOSConfig.h

![image](https://user-images.githubusercontent.com/18123877/66724249-aa74a200-edd8-11e9-842f-49159380d8f3.png)

The user guide doesn't have any info on this since it doesn't cover freeRTOS V9 or V10. Luckily the [reference manual for V10.0](https://freertos.org/wp-content/uploads/2018/07/FreeRTOS_Reference_Manual_V10.0.0.pdf) is easily accessible. 

![image](https://user-images.githubusercontent.com/18123877/66724293-16570a80-edd9-11e9-82ec-b41c4f03ceba.png)

### 5) unresolved symbol vApplicationGetIdleTaskMemory, first referenced in ./source/os_tasks.obj or unresolved symbol vApplicationGetTimerTaskMemory, first referenced in ./source/os_timer.obj

**Solution**: Follow the steps from the freeRTOS.org [page on FreeRTOSConfig.h](https://www.freertos.org/a00110.html) it is super useful! 

If configSUPPORT_STATIC_ALLOCATION is set to 1 then RTOS objects can be created using RAM provided by the application writer.

If configSUPPORT_STATIC_ALLOCATION is set to 0 then RTOS objects can only be created using RAM allocated from the FreeRTOS heap.

If configSUPPORT_STATIC_ALLOCATION is left undefined it will default to 0.

If configSUPPORT_STATIC_ALLOCATION is set to 1 then the application writer must also provide two callback functions: vApplicationGetIdleTaskMemory() to provide the memory for use by the RTOS Idle task, and (if configUSE_TIMERS is set to 1) vApplicationGetTimerTaskMemory() to provide memory for use by the RTOS Daemon/Timer Service task. Examples are provided below.

Put the following code in your application (sys_main.c is the easiest).

```C
/* configSUPPORT_STATIC_ALLOCATION is set to 1, so the application must provide an
implementation of vApplicationGetIdleTaskMemory() to provide the memory that is
used by the Idle task. */
void vApplicationGetIdleTaskMemory( StaticTask_t **ppxIdleTaskTCBBuffer,
                                    StackType_t **ppxIdleTaskStackBuffer,
                                    uint32_t *pulIdleTaskStackSize )
{
/* If the buffers to be provided to the Idle task are declared inside this
function then they must be declared static – otherwise they will be allocated on
the stack and so not exists after this function exits. */
static StaticTask_t xIdleTaskTCB;
static StackType_t uxIdleTaskStack[ configMINIMAL_STACK_SIZE ];

    /* Pass out a pointer to the StaticTask_t structure in which the Idle task’s
    state will be stored. */
    *ppxIdleTaskTCBBuffer = &xIdleTaskTCB;

    /* Pass out the array that will be used as the Idle task’s stack. */
    *ppxIdleTaskStackBuffer = uxIdleTaskStack;

    /* Pass out the size of the array pointed to by *ppxIdleTaskStackBuffer.
    Note that, as the array is necessarily of type StackType_t,
    configMINIMAL_STACK_SIZE is specified in words, not bytes. */
    *pulIdleTaskStackSize = configMINIMAL_STACK_SIZE;
}
/*———————————————————–*/

/* configSUPPORT_STATIC_ALLOCATION and configUSE_TIMERS are both set to 1, so the
application must provide an implementation of vApplicationGetTimerTaskMemory()
to provide the memory that is used by the Timer service task. */
void vApplicationGetTimerTaskMemory( StaticTask_t **ppxTimerTaskTCBBuffer,
                                     StackType_t **ppxTimerTaskStackBuffer,
                                     uint32_t *pulTimerTaskStackSize )
{
/* If the buffers to be provided to the Timer task are declared inside this
function then they must be declared static – otherwise they will be allocated on
the stack and so not exists after this function exits. */
static StaticTask_t xTimerTaskTCB;
static StackType_t uxTimerTaskStack[ configTIMER_TASK_STACK_DEPTH ];

    /* Pass out a pointer to the StaticTask_t structure in which the Timer
    task’s state will be stored. */
    *ppxTimerTaskTCBBuffer = &xTimerTaskTCB;

    /* Pass out the array that will be used as the Timer task’s stack. */
    *ppxTimerTaskStackBuffer = uxTimerTaskStack;

    /* Pass out the size of the array pointed to by *ppxTimerTaskStackBuffer.
    Note that, as the array is necessarily of type StackType_t,
    configTIMER_TASK_STACK_DEPTH is specified in words, not bytes. */
    *pulTimerTaskStackSize = configTIMER_TASK_STACK_DEPTH;
}

Examples of the callback functions that must be provided by the application to

supply the RAM used by the Idle and Timer Service tasks if configSUPPORT_STATIC_ALLOCATION

is set to 1.
```
### 6) unresolved symbol xTimerPendFunctionCall, first referenced in ./source/os_mpu_wrappers.obj	

**Solution**: For the function to be valid, make sure configUSE_TIMERS in FreeRTOSConfig.h is set to 1. 

![image](https://user-images.githubusercontent.com/18123877/66728747-b0c84580-edfb-11e9-8dc4-9b504e2fb655.png)

![image](https://user-images.githubusercontent.com/18123877/66728768-cdfd1400-edfb-11e9-8faa-c9fca81dd016.png)

Check to see if INCLUDE_xTimerPendFunctionCall exists in FreeRTOSConfig.h. If it doesn't, add it in a USER CODE section and define it to 1.

![image](https://user-images.githubusercontent.com/18123877/66728717-837b9780-edfb-11e9-9b55-615f2e5ecd8b.png)

### 7) unresolved symbol MPU_xTimerCreate, first referenced in ./source/os_mpu_wrappers.obj

![image](https://user-images.githubusercontent.com/18123877/73396614-9f198980-4296-11ea-9c80-184112368b78.png)

**Solution**: For some reason when using the TMS570LS1227 with the freeRTOS port things get funky.. all these problems don't seem to show up when just using the easy TMS570LS1224PGE_FREERTOS Halcogen file. In the file os_mpu_wrappers.c, MPU_xTimerCreateStatic exists but MPU_xTimerCreate does NOT. (But it does in the TMS5701224 project..)

**configUSE_TIMERS must be set to 1 and configSUPPORT_DYNAMIC_ALLOCATION must be set to 1 in freeRTOSConfig.h for these timer functions to be available.**

Because MPU_xTimerCreate does not exist, it needs to be added to os_mpu_wrappers.c as follows, please add all lines that are highlighted below.

![image](https://user-images.githubusercontent.com/18123877/73396829-09cac500-4297-11ea-8d64-8c9e6b1b077d.png)

```C
#if( configSUPPORT_DYNAMIC_ALLOCATION == 1)
TimerHandle_t MPU_xTimerCreate( const char * const pcTimerName, const TickType_t xTimerPeriodInTicks, const UBaseType_t uxAutoReload, void * const pvTimerID, TimerCallbackFunction_t pxCallbackFunction)

{
    TimerHandle_t xReturn;
    BaseType_t xRunningPrivileged = prvRaisePrivilege();
    xReturn = xTimerCreate( pcTimerName, xTimerPeriodInTicks, uxAutoReload, pvTimerID, pxCallbackFunction);
    portRESET_PRIVILEGE( xRunningPrivileged );
    return xReturn;
}
#endif
```




