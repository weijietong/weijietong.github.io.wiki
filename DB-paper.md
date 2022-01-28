
## Memory-Efficient Hash Joins

[Memory-Efficient Hash Joins](http://www.vldb.org/pvldb/vol8/p353-barber.pdf)

* late materializing scans: each column is fetched only when needed
* Data-Independent Random Access:  probe 端属于DIRA,hash表小于L2 大小，probe 侧性能，可以非常高，