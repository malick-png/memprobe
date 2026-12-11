
# memprobe: Measuring Memory Hierarchies Across Three Processor Architectures

**Malick Mhando** · CS 321 · Fall 2026 · [repository link]

## 1. What I measured and how

The goal of the memprobe project was to investigate how fast memory is on different architectures. The processorrs included: an x86-64 server chip, an Arm Linux chip, and Apple Silicon chip. The process invloved allocating a block of memory as a buffer and placing a node within a cache line. Each node contained the address of the next node. The nodes are spaced using a fixed stride. Using Sattolo's algorithm, the nodes are linked together into a single random cycle that visits every node once before returning to the starting node. The reason for this random pointer chain is so that the hardware prefetcher does not spot the pattern and hide every cache miss. The minimum value is considered because it is much closer to the true value. The mininum value has filtered out the noise caused by OS scheduling and interrupts which only add time. A mean value would include the noise. The measurements that were performed include a stride sweep which finds the cache line size. The stride sweep loops from 8 bytes to 1024 bytes, doubling each step. The reason why I started the loop from 8 bytes instead of 4 bytes is because a pointer is normally allocated 8 bytes in 64-bit systems. The working set sweep finds the cache capacities. During this sweep the stride size is fixed at 64 bytes. The working set sweep grows from 1 KiB to 256 MiB mutliplying by 1.25 each time.  The measurements were collected across 5 runs on each architecture. 

## 2. Results

For each architecture, include the figure and state what you found.

![Comparison](site/plots/comparison.png)

| architecture   | runs | line size (machine.txt) | fastest ns | slowest ns | ratio | first knee | worst run-to-run spread |
|:---------------|-----:|:------------------------|-----------:|-----------:|------:|:-----------|:------------------------|
| arm64-apple    |    5 | 128 B                   |       1.01 |      141.8 | 140.8 | 7.3 MiB    | 17.1x                   |
| arm64-linux    |    5 | 64 B                    |       1.18 |      135.7 | 115.2 | 11.5 MiB   | 2.9x                    |
| x86_64-linux   |    5 | 64 B                    |       1.09 |      143.8 | 132.2 | 28.4 KiB   | 4.7x                    |

x86_64-linux: The first knee occurs at 28.4 KiB. By consulting the x86-64 linux levels.csv file, I observed 3 plateaus for this architecture. The first plateuau occurs as the working set bytes grows from 1024 to 45440 bytes while ns_per_access statys between 0.951 ns to 0.989 ns. Thd second plateau occurs as the working set bytes grows from 56768 bytes to 423232 bytes while ns_per_access stays between 3.338 ns and 3.500 ns. The third plateau occurs as the working set bytes grows from 2018368 bytes to 18797888 bytes while ns_per_access stays between 10.136 ns and 15.006 ns. By observing the plotted graph from comparison.png and the worst spread column , the width of its shaded band is very not visible below 10^6 working set bytes. Th shaded band becomes slighly wider between  10^6 working set bytes and 10^7 working set bytes.  After 10^7 working bytes, the band becomes even wider showing the worst spread of 4.7x.

arm64-linux: The first knee occurs at 11.5 MiB. By consulting the arm-64 linux level.csv file, I observed 3 plateaus for this architecture. The first plateau occurs as the working set bytes grows from 1024 to 56768 bytes while ns_per_access stays between 1.178 ns and 1.180 ns. The second plateau occurs as the working set bytes grows from 88768 bytes to 338624 bytes while ns_per_access stays between 3.970 ns and 4.346 ns. After a steady climb across the middle working-set sizes, the third plateau occurs as the working set bytes grows from 36714688 bytes to 218836608 bytes while ns_per_access stays between 130.814 ns and 134.863 ns. By observing the plotted graph from comparison.png and the worst spread column, the width of its shaded band is not visible below 10^6 working set bytes, becomes slightly visible between 10^6 and 10^7 working set bytes, and reaches its widest spread just after 10^7 working set bytes with a worst spread of 2.9x before narrowing again on the final plateau.  

arm64-apple: The first knee occurs at 7.3 MiB. By consulting the arm64 apple levels.csv file, I observed 2 clear cache plateaus before a steep climb into main memory. The first plateau occurs as the working set bytes grows from 1024 to 110912 bytes while ns_per_access stays between 1.005 ns and 1.132 ns apart from a single-point spike of 1.536 ns at 3904 bytes. The second plateau occurs as the working set bytes grows from 216704 bytes to 2523008 bytes while ns_per_access stays between 6.285 ns and 7.028 ns. Above 36714688 bytes, latency levels off in main memory between 126.109 ns and 140.243 ns before rising to 160.971 ns at 218836608 bytes. By observing the plotted graph from comparison.png and the worst spread column, the width of its shaded band is not visible below 10^6 working set bytes, opens up dramatically between 10^6 and 10^7 working set bytes showing the worst spread of 17.1x, and widens again near 10^8 working set bytes. 

## 3. Comparison

The x86_64 linux has the deepest cache heirarchy with 3 distinct cache levels as evidenced by the 3 plateaus. An L1 cache at 0.951-0.989 ns, an L2 cache at 3.338 ns-3.500 ns and an L3 cache at 10.136ns-15.006 ns.

The arm_64 apple has only 2 cache levels as evidenced by its two plateaus. An L1 cache at 1.005 ns-1.132 ns and an L2 cache at 6.285 ns and 7.028 ns. 

## 4. Average memory access time

The Averager Memory Access Time is calcuated using the formula AMAT = Hit Time + Miss Rate X Miss Penalty.
The Hit time is the time required to access the requested information in a given level of memory. In this case the hit time would be the L1 hit time or the fastest ns_per_access time.
The miss penalty is the time required to process a miss which in this case would be an architecture's slowest ns_per_access time minus the fastest ns_per_access time.

x86_64-linux: Hit Time = 1.09 ns, Miss Penalty = 143.8 - 1.09 = 142.71 ns
arm64-linux: Hit Time = 1.18 ns, Miss Penalty = 135.7 - 1.18 = 134.52 ns
arm64-apple: Hit Time = 1.01 ns, Miss Penalty = 141.8 - 1.01 = 140.79 ns

With an assumed hit rate of 95%, the AMAT for each architecture would be as follows
x86_64-linux: 1.09 + (0.05 x 142.71) = 1.09 + 7.14 = 8.23 ns
arm64-linux: 1.18 + (0.05 x 134.52) = 1.18 + 6.73 = 7.91 ns 
arm64-apple: 1.01 + (0.05 x 140.79) = 1.01 + 7.04 = 8.05 ns

With an assumed hit rate of 99%, the AMAT for each architecture would be as follows:
 x86_64-linux: 1.09 + (0.01 x 142.71) = 1.09 + 1.43 = 2.52 ns
 arm64-linux: 1.18 + (0.01 x 134.52) = 1.18 + 1.35 = 2.53 ns
 arm64-apple: 1.01 + (0.01 x 140.79) = 1.01 + 1.41 = 2.42 ns

As evidenced, the AMAT for each architecture is sensitive to the assumed hit rate. A higher hit rate lowers the AMAT of each architecture.

## 5. What these measurements cannot support

These three architectures are shared virtual machines which means that other hosts are also competing for these machines and have their own processes running on them as well as other background processes that normally occur in thr systems. This affects the measurements as evidenced by the worst spread column specifically the arm64-apple spread of 17.1x

Solid conclusions: The x86-64 linux L1 knee occurs at 28.4 KiB which almost matches its actual 32 KiB L1 cache size.
Suggestive conclusions: The arm64-apple knee at 7.3 MiB may correspond to its actual 12 MiB L2 cache size however, its high spread of 17.1x shows the measurements may have been affected.
Unsupported conclusions: According to the machine-txt document under arm64 linux run-9, the reported size of its L3 cache is 128 MiB. However the sharpest jump for this archtecture occurs at 11.5 MiB rather than 128 MiB. This may be caused by the sharing of cloud machines. 

Based on these conclusions, I realized that the first knee or sharpest jump does not exactly determine which cache level caused it.
## 6. References
M. C. Wilson, “Sattolo’s Algorithm,” June 2004. Available: https://algo.inria.fr/seminars/sem03-04/wilson2-slides.pdf
“Sattolo Cycle,” Rosetta Code, Feb. 13, 2024. https://rosettacode.org/wiki/Sattolo_cycle.
A. Patino, “Cache Hit Rate: What It Measures, What It Doesn’t, and When to Stop Using It,” Aerospike, Apr. 2026. https://aerospike.com/blog/cache-hit-rate/.