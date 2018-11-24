In the case you have a processor that is not yet supported by Yggdrasil you can add it.

## Get the processor Sources Files ##

1. Create a project with the new processor just like a regular new Yggdrasill project

2. Copy processor's files into /yggdrasil/processor/[vendor]/[processor type], in case of stm32l496AG you need to add system_stm32l4xx.c, system_stm32l4xx.h and stm32l496xx.h, correct files includes if needed

3. You have to write processor's clock initialisation function, it have to implement the interface **ISystem**, you can find some example in the bsp repository.

4. You have to write the kernel/Processor.hpp file : add the path of the processor include file, the vector table size and vector table alignement Defines (they can be found in device datasheet).
