Welcome to the Real_Time_Systems wiki!

# Project Description
This project was aimed at investigating L1 and L2 cache, and its effect on the timings of reading and writing to Register and Memory on the processor present in the Zybo board. Several combinations of these were used to identify timing bottlenecks. As a subpart, the difference between 8-, 16- and 32-bit operations was also observed.

# Implementation
The implementation was done in its entirety in the following file found [here](https://github.com/job-1994/Real_Time_Systems/blob/master/Final_Cache_Project/Final_Cache_Project.sdk/czv/src/memorytest.c)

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
These operations were evaluated on the clock cycles taken to complete the operations. These were measured using the `XTime` Library. 

After the code was tested, it was fairly obvious that accessing the same address would cause the configurations in which the cache was enabled to be able to react to the operations within the first cycle. Therefore a random number generator was used to generate random address locations to access for Read/Write operations. These would then be compared to the base address timing data. 

For all configurations the tests were run for 100 repetitions, the resulting data collected was the average clocks taken to complete the operations, as well as the max and min. For the RAM1 (Memory) and DMA (Register) locations the data for each run was collected, to show the effect of the levels of cache over time.  

Before every test run, all caches were cleared, to remove any prior knowledge. Testing showed that accessing the RAM0 memory location proved troublesome, as it contained operations for communication. This section was therefore tested separately from the others, as it interfered with the processes needed. Other considerations made were specific to accessing the DMA driver registers, namely that when attempting to write 16, or 32-bit numbers, the address intended for reading or writing had to be a multiple of 2 and 4 respectively. Otherwise the operation would timeout.

The only thing done in vivado design suite was to add the zynq processor to a block design, run the automate wiring process, and then connect the clock generator to the processor. This was then used to create a HDL-wrapper, for use in the SDK as the bitstream.

# Results
## Cache Configurations
### All Enabled vs All Disabled
The first results to be discussed are the explicit data, showing the progression of timing values after 100 iterations of Read and Write operations.

![](https://github.com/job-1994/Real_Time_Systems/blob/master/RAM1-Enabled.png)

The graph shows the rapid decline after the first iteration of the operations. This was a test on 8-bit R/W on the RAM1 location. The clock time for the write operation on the base address goes to 50 clock cycles after the first iteration, and stays there . The other operations show a slightly higher, and more irregular line, indicating that the process for writing to a random address, or reading from either cases is somewhat more volatile than the simple write operation. 

This graph is a trend which holds true for all memory/register regions, as long as they are in the configuration which enables all caches.

The opposite spectrum is shown in the graph below, in which the same memory block was tested, with the same bit size message, however all cache was disabled, effectively forcing the core of the processor straight to address in the entire memory block. As is to be expected, not only does the timings vary a bit more, they are also on average much higher than the previous graph. Another feature worth noting is that the clocks do not improve significantly from the start. This trend again holds true for all memory/register regions in the same cache configuration. 
![](https://github.com/job-1994/Real_Time_Systems/blob/master/RAM1-Disabled.png)

### L2 cache

The L2 cache was shown to have little effect on the timings within the processor, for example, the table below shows the average, max and min timings 


To dissect the effect of the L2 cache on timings, the L1 cache was enabled, and the L2 cache was turned on and off. The results are shown in the table below:

| RAM1 8-bit Read BaseAddress    | D&I&L2 Enabled| D&I Enabled - L2 Disabled|
| :------------- |:-------------:| :-----:|
| Average       | 58  | 56   |
| Maximum       | 266 |  156 |
| Minimum       | 54  |  54  |

As can be seen, the average clock cycles were 2 less when the L2 cache was disabled, the maximum was 110 less, and the minimum remained equal. It can be said that at 2 clock cycles difference, the average time taken for the Read operation is roughly equal. This observation holds for all base read and write operations, in these two cache configurations. It also holds true across all memory accesses, even when random addresses are chosen for the operations. The deviation from this pattern occurs when the random addresses are written to register addresses:

| DMA 8-bit write RandomAddress| D&I&L2 Enabled| D&I Enabled - L2 Disabled|
| :------------- |:-------------:| :-----:|
| Average       | 63  | 122   |
| Maximum       | 170 |  206 |
| Minimum       | 60  |  116  |

As can be seen, there is an almost doubling effect of the time taken to read from the address when the L2 Cache is disabled. This pattern holds true for all random address writing to register addresses.

### L1 (D,I) Cache
The difference between these 2 caches was the most consistent result of this project. The following pattern is true for all variations of operations, address allocations and address type (memory or register). When the Data cache was enabled, it allowed for a near factor of 3 speedier process, as shown in the figure below:
![](https://github.com/job-1994/Real_Time_Systems/blob/master/cacheConfig.png)

## 8-, 16-, 32-bit messages
For analysis of these methods, the cache configuration in which all levels are activated were used, as these offer the best timings possible. The size of the message seemed to have little effect on the clock cycles used to complete the operation. Below is a sample of data: 

| DDR Read BaseAddress| 8-bit| 16-bit|32-bit|
| :------------- |:-------------:| :-----:|:-----:|
| Average       | 53  | 53  | 47 |
| Maximum       | 166 | 152 | 144 |
| Minimum       | 52  | 52  |  46  |

Counter intuitively, the 32-bit message transaction operated at the lowest clock cycle count per operation in all three categories. For all the data, this order does not necessarily hold true, however it is noticeable that the values across all message sizes stay within a close range of each other.

## Memory vs Registers
Once more, the data used for this analysis is under the cache configuration of all cache engaged. The consensus across the base address data is that the memory took fewer clock cycles than the register, as shown in the figure below.

![](https://github.com/job-1994/Real_Time_Systems/blob/master/memvsreg.png)

For the written data to random addresses, the time taken is the same between memory and registers. The reading from random addresses had a strange trend, in which the memory addresses for RAM1 and DDR were faster than the SD and DMA register addresses, however the RAM0 addresses performed slower than the register addresses, as shown above.


# Discussion
The conclusions that can be drawn are that the worst case timing is the only one affected by activating both L1 and L2 caches, vs only L1. Generally speaking, they performed with the same average clock cycle consumption. Only when writing to random register addresses does the L2 being engaged give a significant advantage. Within the L1 cache, the Data section outperforms its neighbouring Instruction section by a factor of 3. The `Xil_IO` library with it's In and Out functions do not provide significant improvement for smaller message sizes over larger ones. Lastly, the Register addresses performed slower than the memory addresses, with one exception. The cause for this could be a simple statistical outlier.

The conclusion for this report could be that the Xil_IO methods for writing and reading could be optimized for the message size, as an 8-bit transmission should be able to be sent in a shorter time period than messages double or quadruple its size.

The intention was to also access flash memory, of which there was a 4kB section present in the processor, however to acces any flash memory, the `XFlash` C object had to be initialized using the `XFlash_Initialize` function. This function is supposed to return an integer, which corresponds to either a successful instantiation, or an error code for diagnostics. The code however simply got stuck on the command, and did not proceed to deliver any diagnostic information. This is therefore something to be implemented in the future.