
## Memory-Efficient Hash Joins

[Memory-Efficient Hash Joins](http://www.vldb.org/pvldb/vol8/p353-barber.pdf)

* late materializing scans: each column is fetched only when needed
* Data-Independent Random Access:  probe 端属于DIRA,hash表小于L2 大小，probe 侧性能，可以非常高，


## What happens during a join ? disseting CPU and Memory Optimization effects .

(http://www.vldb.org/conf/2000/P339.pdf)

* memory access latency has limited progress,so memory access is expensive, optimal use of memory cache becomes crutial for obtaining good performance.

* CPUs get more powerful not only through ever higher cpu clock speeds but also due to increasing parallelism inside the cpu internal.

* CPU inter-stage parallelism : CPU intruction pipeline.

* CPU intra-stage parallelism :  CPU superscalar, multiple copies of certain (pipeline) units that can be active simutaneously.

* Three aspects that dertermine the memory access costs: latency, bandwidth, TLB.




