
## Memory-Efficient Hash Joins

[Memory-Efficient Hash Joins](http://www.vldb.org/pvldb/vol8/p353-barber.pdf)

* late materializing scans: each column is fetched only when needed
* Data-Independent Random Access:  probe 端属于DIRA,hash表小于L2 大小，probe 侧性能，可以非常高，


## What happens during a join ? disseting CPU and Memory Optimization effects .

(http://www.vldb.org/conf/2000/P339.pdf)

* memory access latency has limited progress,so memory access is expensive, optimal use of memory cache becomes crutial for obtaining good performance.

* CPUs get more powerful not only through ever higher cpu clock speeds but also due to increasing parallelism inside the cpu internal.

* Integer division is one of the slowest instructions on most CPUs e.g. on current x64 CPUs a 64-bit integer division has a latency of up to 90 clock cycles whereas a multiplication has a latency of only 3 clock cycles.

* CPU inter-stage parallelism : CPU intruction pipeline.

* CPU intra-stage parallelism :  CPU superscalar, multiple copies of certain (pipeline) units that can be active simutaneously.

* Three aspects that dertermine the memory access costs: latency, bandwidth, TLB.

## Performance-Optimal Filtering: Bloom Overtakes Cuckoo at High Throughput

(https://www.vldb.org/pvldb/vol12/p502-lang.pdf)
* the more hash functions, the higher tl but typically the lower f
* the larger the size, the lower f becomes, but due to more cache and TLB misses, tl may increase
* If the filter size is set too small, the bitvector of a Bloom filter gets “overly populated” and f increases. On the other hand, if the size chosen is too large, cache miss probability increases, making lookups more expensive

consider four dimension:

* the precision given by the false-positive rate f
* the space efficiency (i.e., the memory footprint)
* the computational efficiency, which refers to the CPU work of lookups
* the memory bandwidth efficiency

* a cache line is the unit of memory transfer 

parition the blocked bloom filter has two advantages:
* It reduces the number of required hash bits and therefore reduces computation efforts caused by hashing
* It can change the random access within a block to a sequential access pattern which greatly improves CPU efficiency

* Integer division is one of the slowest instructions on most CPUs e.g. on current x64 CPUs a 64-bit integer division has a latency of up to 90 clock cycles whereas a multiplication has a latency of only 3 clock cycles.


# Optimistically Compressed Hash Tables & Strings in the USSR

https://sigmodrecord.org/publications/sigmodRecord/2103/pdfs/16_och-gubner.pdf

* The Unique Strings Self-aligned Region (USSR) accelerates handling frequently occurring strings, which are widespread in real-world data sets, by creating an on-the-fly dictionary of the most frequent strings. This allows executing many string operations with integer logic and reduces memory pressure
* In contrast to the heap, all strings within the USSR are known to be unique, which enables fast operations on these strings
* To make it cache resident and ecient, the USSR has a limited size. Once it is full, strings need to be allocated on the heap as usual. 

#### Global Dictionaries Cons
* because random access to the dictionaries is common, the dictionaries must fully reside in main memory. For systems that must manage data sets larger than main memory (e.g. analytical column stores), this is a major problem

* systems that support parallel and distributed execution, including those designed or optimized for the cloud, face the problem that bulk loading or updating tables in parallel would require continuous synchronization in order to maintain a consistent global dictionary
*  dictionaries incur significant overhead for inserts, updates, and deletes in effect they are a mandatory secondary index on every string column

#### USSR Data Structure Details

*  USSR implementation limits its capacity to 768 kB: it consists of a hash table (256 kB) and a data region (512 kB)

* The 512 kB data region starts at a self-aligned memory address (i.e., the pointer has 0s in its lowest 19 bits).
* The self-aligned memory address guarantees that all pointers inside the data region start with the same 45-bit prefix. This allows to very eciently test whether a string pointer points inside the USSR (by applying a mask)
* The data region stores the string data and materializes the string’s hash value just before it
* The data region stores the string data and materializes the string’s hash value just before it. These numbers are stored aligned, so the data region effectively consists of 64k slots of 8 bytes where a string can start. Given that each string takes at least two slots (one for the hash and one for the string) the USSR can contain maximally 32k strings

* there is a fast linear probing hash table, consisting of 64k 4-byte buckets. Each bucket consists of a 16-bit hash extract and a 16-bit slot number that points into the data region to the start of the string. The lowest 16-bits of the string hash are used for locating the bucket, and the next 16-bits are the extract used to quickly identify collisions. The load factor is always below 50% (64k buckets for at most 32k strings).




