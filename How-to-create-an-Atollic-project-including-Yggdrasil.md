This tuto is here to explain how to do a Project in atollic and add Yggdrasil inside

## Create the Project ##

1. Go to File->New->C/C++ Project
2. Select C++ Managed Build and click Next
3. Write your project name and select the location you want to use, select Executable->Embedded C++ Project and click next
4. Select your target and click next
5. Uncheck everything in Runtime Library and check everything in Optimization and click Next
6. Select your Debug Probe
7. Leave Configurations and click Finish

## Clean Project Files ##

1. Read [this page]() before in case your using a Processor not yet supported by Yggdrasil
2. Delete *Drivers* Folder
3. Delete Code in *main.c* and rename it *main.cpp*
4. Delete Everything in src except *main.cpp* and startup file (in my case *startup_stm32l432xx.s*)

## Add Yggdrasil Files 

Clone Yggdrasil repository in src folder of your project with your favourite git tool, you should end up in atollic with a sub folder named *yggdrasil* inside you src folder (Atollic should have auto refreshen the files)

## Setting up project parameters ##

1. Right Click on your project and select *Properties* or press Alt+Enter
2. Go to C/C++ General -> Paths and Symbols -> Includes Tab and delete all includes except src for all languages
3. Go to C/C++ General -> Paths and Symbols -> Symbol Tab and add processor family symbol **STM32L4** in my case 
4. Go to C/C++ Build -> Settings -> C++ Compiler -> General and select the last version of GNU++ available (for me it's gnu++ 14)
5. Click Apply, rebuild if asked and quit

## Write Your Main ##

1. Includes theses files to use Yggdrasil
```
#!c++

#include "yggdrasil/kernel/Processor.hpp"
#include "yggdrasil/kernel/Api.hpp"
#include "yggdrasil/kernel/Kernel.hpp"
#include "yggdrasil/kernel/Task.hpp"
```

2. Start your Tasks
3. Start the kernel with *Api::startKernel(SytemInterface,systemPriority,numberOfSubPriorityBits);* , any code after this in main won't be executed, make sure to have started at least one Task before starting kernel

**ENJOY =)**