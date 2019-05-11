# Processor Family #

For a given processor you need to define a symbol representing his family, for example in case of STM32L475VGT6 you need to define **STM32L4**  

you can define :  
**STM32F3**  
**STM32F4**  
**STM32L4**  

**Consequences**  

This will enable the initialisation code of you processor, this is mandatory to get the right *SystemInit* function

# Processor #

For a given processor you need to define a symbol representing this processor, for example in case of STM32L475VGT6 you need to define **STM32L475xx**  

**Consequences**

This will have the effet to define the size of Vector table and the alignement of vector table, the second effect is to include the right header for your processor.

You can find all defines available in yggdrasdil/kernel/processor 

# NDEBUG #

To be able to debug your application easily, you have to define the symbol **NDEBUG** , this will enable debug features.  

**Consequences**  

This have the effect to do NOP operations in idle task instead of being in WFI (wait for interrupt) state and so will consume more energy.

# KDEBUG #

To be able to debug kernel you have to define the symbol **KDEBUG**, this will enable debug features of the kernel.

** Consequences **

Some assertion are activated inside kernel's code for mostly for tasks lists check

# System View #

To enable SystemView you have to define the symbol **SYSVIEW**,  
This will activate systemView, it still an in developpement feature  


**Consequences**  

Will enable all the code needed to use system view in the kernel, the code will be sightly slower and will use more memory