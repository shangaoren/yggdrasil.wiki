## Interrupt Mechanism ##
* An interrupt is defined by an interrupt vector (a function that will be executed when the interrupt will trigger) and a priority.  
* In ARM Cortex processor a interrupt with a lowest priority number will be considered as the priority interrupt, keep that in mind when setting up interrupts

* The Cortex have a priority register of 8Bits but they are not always all implemented. The priority register can be virtually splitted in two :  
* Higher bits represent preemption level  
* Lower bits represent subpriority level  

* If an interrupt with a highest preemption level (lowest value) will preempt every interrupt with a lower level interrupt. The subpriority level will be use to know what interrupt will be served first when two interrupt of the same preemption level trigger at the same time.

* When you start the kernel you will define the number of bits of the priority register that will be considered as Subpriority bits.

* Keep in mind that the kernel will use the priority given when the kernel is started
The kernel will use :  
\- _SystemInterruptPriority_ for systick interrupt  
\- _SystemInterruptPriority_+1 for serviceCall interrupt  
\- _FF_ for pendSv  

* Be careful, nothing that will use the kernel should have an equal or higher priority than systick or serviceCall  
pendSv have to be the interrupt with the lowest priority, or you will have hardfaults 

## Register an Interrupt ##

```
#!c++
kernel::Api::registerIrq(IRQn_Type irq, IntVectManager::IrqHandler handler);

```
This function will set an irq handler inside vector table, this function will be called when interrupt will trigger  
**args :** IRQn_Type irq the irq which you want to add the irqfunction, IntVectManager::IrqHandler handler the irq function you want to be called when the irq will trigger  
**return :** void  

## Unregister an Interrupt ##

```
#!c++
kernel::Api::unregisterIrq(IRQn_Type irq);

```
This function will set the default handler in the given irq  
**args :** IRQn_Type irq the irq you want to clear  
**return :** void


## Enable an Interrupt ##

```
#!c++
kernel::Api::enableIrq(IRQn_Type irq);

```
This function will enable an Interrupt, after calling this function, the interrupt can trigger anytime
**args :** IRQn_Type irq the irq which you want to enable  
**return :** void  
**remarks :** be careful if an irq is enabled before starting the kernel, as the vector table is not yet set so the default function defined in processor files will be called 

## Setting an Interrupt Priority ##

```
#!c++
kernel::Api::irqPriority(IRQn_Type irq, uint8_t preEmpt, uint8_t sub);

```
this function will set the irq PreEmpt priority and subpriority  
**args :** IRQn_Type the irq you want to set the priority, uint8_t preEmpt the PreEmption priority of the interrupt,
uint8_t sub the subPriority of the interrupt  
**return :** void  
**remarks :** this will set the priority and subPriority of the interrupt, be careful, if you exceed maximum value (number of bits available for preEmpt or Sub) values will be truncated, keep in mind that the number of bits for preEmption and subpriority are not set before the start of the kernel so the result will not be the one expected  



```
#!c++
kernel::Api::irqPriority(IRQn_Type irq, uint8_t priority);

```
this function will set the irq priority  
**args :** IRQn_Type the irq you want to set the priority, uint8_t the priority of the interrupt
**return :** void  
**remarks :** this will set the interrupt priority register whitout any care of Preempt and SubPriority settings


## Disabling an Interrupt ##

```
#!c++
kernel::Api::disableIrq(IRQn_Type irq);

```
this function will disable the Interrupt, after calling that the interrupt can not trigger anymore   
**args :** IRQn_Type irq the irq which you want to disable  
**return :** void 

## Clearing a Pending Interrupt ##

```
#!c++
kernel::Api::clearIrq(IRQn_Type irq);

```
this function will clear the pending Interrupt   
**args :** IRQn_Type irq the irq which you want to clear  
**return :** void  
**remarks :** this function is useful before enabling an interrupt, this will clear a pending interrupt and avoid the interrupt to trigger just after enabling it