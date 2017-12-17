## 清除过期本地M2库
```
find ~/.m2/repository/ -atime +15 -iname '*.pom' -print0 | while read -d '' -r pom; do echo rm -rf "$(dirname $pom)"; done
```

## Java 工具库

JOL ,JMH

## profiler tool

Yourkit ,jprofiler