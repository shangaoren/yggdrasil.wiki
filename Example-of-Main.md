```
#!c++


#include "bsp/discovery/l475IotA/l475IotASystem.hpp" //Get bsp function (initialisation function)
#include "yggdrasil/kernel/Processor.hpp" //Get processor defiinitions
#include "yggdrasil/kernel/Api.hpp"  //Get Kernel Api functions
#include "yggdrasil/kernel/Event.hpp" //Get Events
#include "yggdrasil/kernel/Task.hpp" //Get Tasks

using namespace kernel;
using namespace bsp::discovery::l475IotA;


void ledFct(uint32_t parameter)
{
	RCC->AHB2ENR |= RCC_AHB2ENR_GPIOBEN;
	GPIOB->MODER = ((GPIOB->MODER & ~(GPIO_MODER_MODE14)) | (GPIO_MODER_MODE14_0));
	GPIOB->PUPDR &= ~GPIO_PUPDR_PUPD14;
	while(true)
	{
		GPIOB->BSRR = GPIO_BSRR_BS14;
		Api::sleep(500);
		GPIOB->BSRR = GPIO_BSRR_BR14;
		Api::sleep(500);
	}
}
TaskWithStack<128> ledTask = TaskWithStack<128>(ledFct,10,"test",0);


int main()
{
	ledTask.start();
	if(!Api::startKernel(System::instance(),0,1))
		__BKPT(0);
}



```