This page describe all the function in Yggdrasil Api

# startKernel #
bool startKernel(interface::ISystem&, uint8_t, uint8_t)   
this function will initialise the system clock and then start the kernel  
**args :** a reference to an object inheriting from ISystem, an uint8_t to set system priority, an uint8_t to set the number of subPriority bits  
**return :** a bool indicating if kernel was started (not implemented yet)  
**remarks :** The serviceCall priority will be set to *systemInterruptPriority*+1 and systick priority to *systemInterruptPriority*, pendSv will have the lowest priority. **Be Carreful** all interrupts equals or higher than serviceCall can't use the system, **pendSV have to be the lowest priority** 

# wait #
void wait (uint32_t)  
this function will stop the caller for a certain amount of ms given by the parameter  
**args :** uint32_t ms, the number of ms to wait  
**return :** void  
**remarks :** this will stop the task calling but do not trigger schedule, this function is here to waste time, be sure to have set up the sysTick a 1ms period to be accurate  

# sleep #
void sleep (uint32_t)  
this function will set the Task in sleep mode for a certain amount of time given in ms by the parameter, this will trigger a schedule and will call an another task or go to idle state  
**args :** uint32_t ms, number of ms to sleep  
**return :** void   
**remarks :** be sure to have set up sysTick to 1ms period in order to be accurate  

# getTicks #
uint64_t getTicks()  
this function will return the number of ticks in ms since the kernel's startup  
**args :** no arguments  
**return :** uint64_t ms, the number of ms elapsed since kernel's startup  
**remarks :** be sure to have set up sysTick to 1 ms period to be accurate  


# registerIrq #
void registerIrq(IRQn_Type, IntVectManager::IrqHandler)  
this function will add an irq function to the vector table   
**args :** IRQn_Type irq the irq which you want to add the irqfunction, IntVectManager::IrqHandler handler the irq function you want to be called when the irq will trigger  
**return :** void  

# unregisterIrq #
void unregisterIrq(IRQn_Type)  
this function will replace the irq function by the defaultIsrHandler in the vectorTable  
**args :** IRQn_Type irq the irq you want to clear  
**return :** void

# irqPriority #
void irqPriority(IRQn_Type, uint8_t, uint8_t)
this function will set the irq priority and subpriority  
**args :** IRQn_Type the irq you want to set the priority, uint8_t preEmpt the PreEmption priority of the interrupt,
uint8_t sub the subPriority of the interrupt  
**return :** void  
**remarks :** this will set the priority and subPriority of the interrupt, be carefull, if you exceed maximum value (number of bits available for interrupts) values will be truncated

# irqPriority #
void irqPriority(IRQn_Type, uint8_t)
this function will set the irq priority  
**args :** IRQn_Type the irq you want to set the priority, uint8_t the whole priority of the interrupt (PreEmpt and Sub all in one)  
**return :** void  
**remarks :** this will set the interrupt priority ignoring PreEmpt and Sub priority settings (PreEmpt and Sub are Mixed)

# enableIrq #
void enableIrq(IRQn_Type)  
this function will enable the Interrupt   
**args :** IRQn_Type irq the irq which you want to enable  
**return :** void 
 
# disableIrq #
void disableIrq(IRQn_Type)  
this function will disable the Interrupt   
**args :** IRQn_Type irq the irq which you want to disable  
**return :** void 

# clearIrq #
void clearIrq(IRQn_Type)  
this function will clear the pending Interrupt   
**args :** IRQn_Type irq the irq which you want to clear  
**return :** void