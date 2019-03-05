## java perf
Tool:

https://github.com/brendangregg/FlameGraph

https://github.com/jvm-profiling-tools/perf-map-agent
## step 0
configure java process with -XX:+PreserveFramePointer; To test whether your jvm support this flag, type this command `java -XX:+PrintFlagsFinal -version` to find whether there's that flag. If it appeared ,then it's supported.

## step 1 
>
 sudo  perf record -F 99 -p 41769 -- sleep 30

## step 2
>
sudo ./FlameGraph/jmaps

## step 3
>
sudo perf script |./FlameGraph/stackcollapse-perf.pl --all | ./FlameGraph/flamegraph.pl --color=java --hash > out.svg

or

sudo perf script | ./FlameGraph/pkgsplit-perf.pl| ./FlameGraph/flamegraph.pl > out1.svg

## Error solve
打开jmaps文件，可以看到如下代码：
```
AGENT_HOME=${AGENT_HOME:-/usr/lib/jvm/perf-map-agent} # from https://github.com/jvm-profiling-tools/perf-map-agent
```
需要手动将AGENT_HOME替换为刚才编译后的per-map-agent/out/目录。


执行./jmaps脚本出错，ERROR: not root user? exiting...
这是因为当前用户不是root, 直接注释掉jmaps脚本中的如下代码即可：
```
if [[ "$USER" != root ]]; then
    	echo "ERROR: not root user? exiting..."
    	exit
fi
```
