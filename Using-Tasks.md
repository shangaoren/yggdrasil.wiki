A task is an kernel entity that should run in loop to execute some code.  

## A Task ##

### Name ###

When defining a Task you should give it a name, when giving a name you could identify more easily your task when debugging, this name will be displayed when using systemView

### Main Function ###

A Task use a main function, that will be executed. This main function should contain an infinite loop to be executed multiple times. This function should sleep or wait for an event at given times in order to let the scheduler execute other tasks. If your task has the higher priority and if this task doesn't wait for an event or never sleeps tasks with lower priorities will never been executed.   
This main function have to return void (no return parameter) and take a uint32_t as parameter

### Priority ###

A task is defined with a priority, the higher is the priority number, the more important your task is. When Scheduling if two task are ready to be executed the one's with higher priority will always be executed first

### Parameter ###

This is the parameter you will give to your main function. You could use a uint32_t or cast a pointer in uint32_t to pass some object to your main function

### Stack ###

The stack is the memory reserved for your task. It is used for main function's variable and is used for stacking when calling function or when stacking for interrupt and context switching.  

## Create a Task ##

There is two ways to create tasks :


### Task ###

```
#!c++
constexpr Task(uint32_t stack[], uint32_t stackSize, TaskFunc function, uint32_t taskPriority, const char* name = "undefined", uint32_t parameter = 0)

```
Using with function you have to give a stack to your function  
**uint32_t stack[] :** An array of uint32_t that will be used for task's stack, this should be aligned on a uint32_t in memory (you can use the attribute  *\_\_attribute\_\_((aligned(4)))* )  
**uint32_t stackSize :** The size of the stack (the array) gived on first parameter  
**TaskFunction function :** The main function of the task, should be a TaskFunc type *void func(uint32_t parameter)*  
**uint32_t taskPriority :** The priority of your task, the higher is the value, the more important is your task for scheduler  
**const char* name :** The name of your task, used for debug purposes, this parameter has a default value which is *"undefined"*  
**uint32_t parameter :**  The parameter that will be passed to your task function, this parameter has a default value which is 0  

### TaskWithStack ###

```
#!c++
constexpr TaskWithStack<StackSize>(TaskFunc function, uint32_t taskPriority, const char* name = "undefined", uint32_t parameter = 0)

```
Using TaskWithStack<> function the constructor will create the Stack with the Task  
**Template StackSize :** The template parameter StackSize will define the size of the Stack, this number is given in number of uint32_t   
**TaskFunction function :** The main function of the task, should be a TaskFunc type *void func(uint32_t parameter)*  
**uint32_t taskPriority :** The priority of your task, the higher is the value, the more important is your task for scheduler  
**const char* name :** The name of your task, used for debug purposes, this parameter has a default value which is *"undefined"*  
**uint32_t parameter :**  The parameter that will be passed to your task function, this parameter has a default value which is 0  


## Start a Task ##

To start a Task you just have to call *start()* on your task object  

```
#!c++
taskObj.start();

```

## Examples Of Using a Task ##

### A Sleeping task ###

```
#!c++
void ledFct(uint32_t parameter)
{
	RCC->AHB2ENR |= RCC_AHB2ENR_GPIOBEN;
	GPIOB->MODER = ((GPIOB->MODER & ~(GPIO_MODER_MODE14)) | (GPIO_MODER_MODE14_0));
	GPIOB->PUPDR &= ~GPIO_PUPDR_PUPD14;
	while(true)
	{
		GPIOB->BSRR = GPIO_BSRR_BS14;
		Api::sleep(parameter);
		GPIOB->BSRR = GPIO_BSRR_BR14;
		Api::sleep(parameter);
	}
}
TaskWithStack<128> ledTask = TaskWithStack<128>(ledFct,1,"test",500);

void main()
{
   ledTask.start();
   Api::startKernel(System,0,1);
}

```
this task will toogle a led on and off every x miliseconds given by the parameter, here the led will switch every 500 ms


### A task waiting for an event ###

```
#!c++
Event toogleLed = Event();
void ledFct(uint32_t parameter)
{
	RCC->AHB2ENR |= RCC_AHB2ENR_GPIOBEN;
	GPIOB->MODER = ((GPIOB->MODER & ~(GPIO_MODER_MODE14)) | (GPIO_MODER_MODE14_0));
	GPIOB->PUPDR &= ~GPIO_PUPDR_PUPD14;
	while(true)
	{
		GPIOB->BSRR = GPIO_BSRR_BS14;
		toogleLed.wait();
		GPIOB->BSRR = GPIO_BSRR_BR14;
		toogleLed.wait();
	}
}
TaskWithStack<128> ledTask = TaskWithStack<128>(ledFct,1,"test",0);

void main()
{
   ledTask.start();
   Api::startKernel(System,0,1);
}

```

This task will toogle the led on and off everytime the event *toogleLed* will rise, the task will sleep the rest of the time