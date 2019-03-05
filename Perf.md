## java perf
Tool:

https://github.com/brendangregg/FlameGraph

https://github.com/jvm-profiling-tools/perf-map-agent
## step 0
configure java process with -XX:+PreserveFramePointer; To test whether your jvm support this flag, type this command `java -XX:+PrintFlagsFinal -version` to find whether there's that flag. If it appeared ,then it's supported.

## step 1 
>
 sudo  perf record -F 99 -p 41769 -- sleep 30;

## step 2
>
sudo ./FlameGraph/jmaps

## step 3
>
sudo perf script |./FlameGraph/stackcollapse-perf.pl --all | ./FlameGraph/flamegraph.pl --color=java --hash > out.svg

or

sudo perf script | ./FlameGraph/pkgsplit-perf.pl| ./FlameGraph/flamegraph.pl > out1.svg