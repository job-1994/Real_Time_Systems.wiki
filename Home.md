Welcome to the Real_Time_Systems wiki!

# Project Description
This project looked at L1 and L2 cache, and its effect on the timings of reading and writing to Register and Memory on the processor present in the Zybo board. Several combinations of these were used to identify timing bottlenecks. As a subpart, the difference between 8-, 16- and 32-bit operations was also observed.

# Implementation
The implementation was done using the Vivado SDK, implementing C code, which was uploaded to the boards processor. In the code, the `Xil_Cache` library was used to enable and disable different parts of the cache. The L1 cache is split into Data (D) and Instruction (I) Cache, whereas the L2 cache is separate from processor core. The combinations tested where as follows:
* I & D & L2 Disabled
* I & D & L2 Enabled
* I & D Enabled & L2 Disabled
* I & D Disabled & L2 Enabled
* I Enabled & D & L2 Disabled
* D Enabled & I & L2 Disabled
For each of these, the Write and Read operations were performed for 8-, 16- and 32-bit values. In order to test the functionality of the code, at first the base address of the following sections of the processor memory were tested for all above configurations:
* RAM0 (Memory)
* RAM1 (Memory)
* DDR (Memory)
* DMA (Register)
* SD (Register)
These operations were evaluated on the clock cycles taken to complete the operations. These were measured using the 'XTime' Library. 