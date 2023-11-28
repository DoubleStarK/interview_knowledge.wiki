## Golang中的垃圾回收步骤

## Golang中GC触发方式
- 手动调用runtime.gc
- 自动触发:触发条件由 runtime.forcegcperiod 变量控制，默认为2 分钟。当超过两分钟没有产生任何 GC 时，强制触发 GC。
- 自动触发:触发内存的阀值，内存达到上次gc后的2倍
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/6dae1a3c-ffc8-4ba6-ab5f-12749791e21b)
