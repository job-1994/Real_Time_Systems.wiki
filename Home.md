Welcome to the Real_Time_Systems wiki!

# Project Description
This project looked at L1 and L2 cache, and its effect on the timings of reading and writing to register and memory on the processor present in the Zybo board. The L1 cache is split into Data and Instruction cache, unlike the L2 cache, and each can be controlled through the Xil_Cache library. Writing to and from the addresses was done through the Xil_In and Xil_Out functions. Each of these functions can write 8-, 16- and 32-bit values to the desired address. An attempt was made to access a flash storage on the processor, however was unsuccessful. 

# Implementation
