## java perf
Tool:

https://github.com/brendangregg/FlameGraph

https://github.com/jvm-profiling-tools/perf-map-agent

## step 1 
>
 sudo  perf record -F 99 -p 41769 -- sleep 30;

## step 2
>
sudo ./FlameGraph/jmaps

## step 3
>
sudo perf script | ./FlameGraph/pkgsplit-perf.pl| ./FlameGraph/flamegraph.pl > out1.svg