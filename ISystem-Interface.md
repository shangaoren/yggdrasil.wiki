ISystem is an interface, this mean that this class can't be instanciated because it is abstract.
You should inherit from this class and then give a reference to it to the kernel.

When inheriting from this class you need to implement these functions


## getSystemCoreFrequency ##
```
#!c++
virtual uint32_t getSystemCoreFrequency() = 0;

```

this function should return the value in Hz representing the core frequency, it is used to calculate the systick value in order to get 1ms tick clock.


## getPeripheralClock1Frequency ##
```
#!c++
virtual uint32_t getPeripheralClock1Frequency() = 0;

```
This function should return the value in Hz of APB1 clock Frequency. The system does not make use of this function but you can use it when configuring peripherals.


## getPeripheralClock2Frequency ##
```
#!c++
virtual uint32_t getPeripheralClock2Frequency() = 0;

```
This function should return the value in Hz of APB2 clock Frequency. The system does not make use of this function but you can use it when configuring peripherals.


## initSystemCoreClock ##
```
#!c++
virtual bool initSystemClock() = 0;

```
This function should initialise the system clock at it's working speed, it is called by the system when you start the kernel. The function return a boolean which is true when the initialisation was successfull and false otherwise.
In case of false return, the kernel does not start and _startKernel_ function return false too.

# Example #

This example show how to initialise the clock on STM32L475IOTA board 

## hpp file ##

```
#!c++

#include <cstdint>
#include "../../../yggdrasil/interfaces/ISystem.hpp"
#include "../../../yggdrasil/kernel/Processor.hpp"

class System : public interface::ISystem
{

public :
	//initialise clock of the board, maximum speed using internal oscillator
	bool initSystemClock(void) override
	{
		//prevent to initialise system a second time
		if(s_initialised)
			return false;
		else
			s_initialised = true;

		FLASH->ACR = ((FLASH->ACR & ~(FLASH_ACR_LATENCY)) | (FLASH_ACR_LATENCY_4WS));
		if((FLASH->ACR & FLASH_ACR_LATENCY) != FLASH_ACR_LATENCY_4WS)
			return false;

		PWR->CR1 = ((PWR->CR1 & ~(PWR_CR1_VOS)) | (PWR_CR1_VOS_0));
		RCC->CR |= RCC_CR_HSION;

		uint32_t timeout = 100;
		while((RCC->CR & RCC_CR_HSIRDY) != RCC_CR_HSIRDY)
		{
			timeout--;
			if(timeout == 0)
				return false;
		}

		RCC->ICSCR = ((RCC->ICSCR & ~(RCC_ICSCR_HSITRIM)) | (16<<RCC_ICSCR_HSITRIM_Pos));
		RCC->CR |= RCC_CR_MSION;

		timeout = 100;
		while((RCC->CR & RCC_CR_MSIRDY) != RCC_CR_MSIRDY)
		{
			timeout--;
			if(timeout == 0)
				return false;
		}
		RCC->CR |= RCC_CR_MSIPLLEN;
		RCC->CR |= RCC_CR_MSIRGSEL;
		RCC->CR = ((RCC->CR & ~(RCC_CR_MSIRANGE)) | (RCC_CR_MSIRANGE_11));
		RCC->ICSCR = ((RCC->ICSCR & ~(RCC_ICSCR_MSITRIM))|(0 << RCC_ICSCR_MSITRIM_Pos));
		PWR->CR1 |= PWR_CR1_DBP;

		RCC->PLLCFGR = ((RCC->PLLCFGR & ~(RCC_PLLCFGR_PLLSRC | RCC_PLLCFGR_PLLM | RCC_PLLCFGR_PLLN | RCC_PLLCFGR_PLLR))
				| (RCC_PLLCFGR_PLLSRC_HSI | 10 << RCC_PLLCFGR_PLLN_Pos));
		RCC->PLLCFGR |= RCC_PLLCFGR_PLLREN;
		RCC->CR |= RCC_CR_PLLON;

		timeout = 100;
		while((RCC->CR & RCC_CR_PLLRDY) != RCC_CR_PLLRDY)
		{
			timeout--;
			if(timeout == 0)
				return false;
		}

		RCC->CFGR = ((RCC->CFGR & ~(RCC_CFGR_SW)) | (RCC_CFGR_SW_PLL));

		timeout = 100;
		while((RCC->CFGR & RCC_CFGR_SWS) != RCC_CFGR_SWS_PLL)
		{
			timeout--;
			if(timeout == 0)
				return false;
		}

		RCC->CFGR = ((RCC->CFGR & ~(RCC_CFGR_HPRE)) | (RCC_CFGR_HPRE_DIV1));
		RCC->CFGR = ((RCC->CFGR & ~(RCC_CFGR_PPRE1)) | (RCC_CFGR_PPRE1_DIV1));
		RCC->CFGR = ((RCC->CFGR & ~(RCC_CFGR_PPRE2)) | (RCC_CFGR_PPRE2_DIV1));

		s_systemCoreClock = 80000000;
		s_peripheralClock1 = 80000000;
		s_peripheralClock2 = 80000000;
		return true;
	}

	uint32_t getSystemCoreFrequency() override
	{
		return s_systemCoreClock;
	}

	uint32_t getPeripheralClock1Frequency() override
	{
		return s_peripheralClock1;
	}

	uint32_t getPeripheralClock2Frequency() override
	{
		return s_peripheralClock2;
	}

	static System& instance()
	{
		return s_instance;
	}

private:
	static uint32_t s_systemCoreClock;
	static uint32_t s_peripheralClock1;
	static uint32_t s_peripheralClock2;

	static System s_instance;
	static bool s_initialised;



};
```  

## cpp File ## 


```
#!c++

#include "l475IotASystem.hpp"
uint32_t l475IotA::System::s_systemCoreClock = 8000000; //default speed at startup
uint32_t l475IotA::System::s_peripheralClock1 = 8000000; //default speed at startup
uint32_t l475IotA::System::s_peripheralClock2 = 8000000; //default speed at startup
l475IotA::System l475IotA::System::s_instance;
bool l475IotA::System::s_initialised = false;

```

You can find more examples in the bsp repository, for multiple boards