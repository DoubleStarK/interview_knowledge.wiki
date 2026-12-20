## Go语言重要更新
- 远古巨变：Go 1.5 (2015) —— 自举与 GC 的翻身仗
  - 自举 (Bootstrapping)： Go 语言编译器从 C 语言切换为用 Go 语言编写
  - 1.5 之前 GC 延迟很高，1.5 之后引入了三色标记法和写屏障，性能有了质的飞跃
- 依赖管理时代：Go 1.11 (2018) —— Go Modules 诞生
  - 1.11 引入了 Modules，解决了依赖地狱和版本控制问题，彻底终结了 GOPATH 时代。以前代码必须放在 $GOPATH/src 下，现在可以随便放
- 调度器的大补丁：Go 1.14 (2020) —— 抢占式调度
  - 在 1.14 之前，如果一个 goroutine 写了个死循环（没有函数调用），调度器是无法抢占它的，会导致 P 被占用，其他 G 饿死
- 语言特性的巅峰：Go 1.18 (2022) —— 泛型
- 修复千古巨坑：Go 1.22 (2024) —— For 循环变量陷阱

## GMP模型（[比较好的一篇文章](https://blog.csdn.net/xmcy001122/article/details/119392934)）
- 为什么要M:N模型？因为如果是1:1那就没什么意义了，创建协程还是会绑定一个线程，不节省资源；如果是M:1（thread）的话，就没办法发挥多核优势，所以最后是M:N
- 在 Go 1.1版本之前，其实用的就是GM模型。除了G和M以外，还有一个全局协程队列。M如果想要获取G，就需要访问一个全局队列。因此这个全局队列有一把全局的大锁，这把大锁，就成为了性能瓶颈。
![GM模型](https://github.com/user-attachments/assets/aebe6a33-70e2-4fcd-a0e4-6ce19261f730)

- golang在原有的GM模型的基础上加入了一个调度器P，即GMP模型
   - 新建 G 时，新G会优先加入到 P 的本地队列；如果本地队列满了，则会把本地队列中一半的 G 移动到全局队列。
   - M想要运行G，就得先获取P，然后从 P 的本地队列获取 G。P 的本地队列为空时，就从全局队列里去取。
   - workstealing机制：如果全局队列为空时，M 会从其他 P 的本地队列偷（stealing）一半G放到自己 P 的本地队列。
   - handoff机制：如果M执行G时被阻塞，则交出绑定的P给其他空闲M。
   - M默认10000个，P默认GOMAXPROCS个
![image](https://github.com/user-attachments/assets/9e145734-2ac2-4587-9340-ead929de1c3c)
![image](https://github.com/user-attachments/assets/80a24f78-b38c-4e3d-b42e-3efa898ee61b)

## 怎么设置GOMAXPROCS？（[golang gomaxprocs 不匹配引起 runtime 调度性能损耗](https://xiaorui.cc/archives/6334)）
- GOMAXPROCS不是越大越好，设置过大，会导致上下文切换频繁导致性能下降。一般来讲，用默认值即可！即cpu核心数量
- 如果涉及到很多阻塞的syscall(或io密集型)，则可以适当调大GOMAXPROCS，要用性能测试数据作为标准。

## Golang的运行时内存指标都有什么？有何区别？

指标 (MemStats) | 对应含义 | 与物理内存的关系
-- | -- | --
Alloc | 堆内存占用。当前程序里活着的、没被 GC 的对象大小。 | 不等于物理内存。这只是“有效载荷”。你的 5MB 计算结果指的就是这个。
HeapSys | 向系统申请的堆空间。Go 觉得可能要用，先从 OS 拿来的地皮。 | 接近物理内存。即使数据删了，Go 也会先留着这块地，不会立刻还给 OS。
Sys | 总虚拟内存申请。包括堆、栈、GC 元数据、代码段等总和。 | 物理内存的上限。它是 Go 进程向系统宣称“我可能要用这么多”。
RSS (OS 层级) | 实际物理内存占用。这是 Docker/K8s 监控到的真实数值（OOM 的唯一标准）。 | 真实开销。等于 Sys 中已经被程序“触碰过（写入过）”的内存页。

## GC 和内存分配怎么优化？
- 减少堆分配：预分配 slice/map、复用 buffer（sync.Pool）、用 strconv.AppendInt/[]byte 代替 fmt 和字符串拼接、避免不必要的接口装箱/指针。
- 用 go build -gcflags=-m 看逃逸；用 pprof alloc/heap 找热点；关注 GC CPU 开销和分配速率，不只是 STW 停顿。
- 调 GOGC/GOMEMLIMIT 是最后手段，先减少分配；延迟敏感服务要同时看 GC assist 对 CPU 的挤压和容器内存限制。

## channel、mutex、atomic 怎么选？常见坑有哪些？
- channel：适合传递所有权/事件/背压；不要用 channel 保护每个字段；mutex：保护共享可变状态，锁粒度小、持有时间短；RWMutex 只在读远多于写且实测收益时用。
  - 背压：下游处理不过来时，通过限制上游继续发送的速度，避免队列无限增长、内存耗尽和整条链路雪崩。
```
上游 10 万条/s ──▶ [有界队列] ──▶ 下游 2 万条/s
                     队列满时：阻塞 / 限流 / 合并 / 拒绝
```
- atomic.Value/atomic.Pointer：适合不可变快照、计数器、标志位；存进去的对象发布后不能原地修改。
- 常见坑：nil channel 永久阻塞；关闭已关闭 channel 或向已关闭 channel 发送会 panic（通常由发送方关闭）；for range 只有关闭才结束；goroutine 泄漏；select + default 忙等；循环里 time.After 造成定时器堆积（旧版本更明显，优先复用 ticker/timer）；复制含 mutex 的结构体；并发写 map 直接 fatal；用 go test -race 查数据竞争。

## context、超时和重试怎么用？
- 每个 RPC/HTTP/DB 调用都要有超时；context 从请求入口向下传，用完 cancel() 释放；不要存进结构体、不要在请求路径用 context.Background()。
- 重试只对幂等操作；退避 + 抖动 + 最大次数 + 总超时预算；配合熔断/限流，避免重试风暴；区分明确失败、超时、状态未知。
- 交易场景：下单超时≠失败，属于 Unknown；没有幂等键/状态查询，不要自动重发。超时后先查询/对账，再决定补偿。

## 限流、背压、熔断怎么做？
- 限流：按交易所/接口/账号做令牌桶，本地预限流 + 处理 429/限频错误；给关键路径（撤单、对冲）留配额，不能被普通报价改单挤占。
- 背压：有界队列、拒绝/合并/降级策略明确；监控队列深度和等待时间；快慢消费者隔离。
  - 什么是背压：下游处理不过来时，通过限制上游继续发送的速度，避免队列无限增长、内存耗尽和整条链路雪崩。
```
上游 10 万条/s ──▶ [有界队列] ──▶ 下游 2 万条/s
                     队列满时：阻塞 / 限流 / 合并 / 拒绝
```
- 熔断：closed → open → half-open；下游连续失败时快速失败，避免线程/连接/内存被拖死；half-open 小流量探测恢复。
- singleflight 合并并发回源（如同时拉快照/配置），避免缓存击穿和重复请求。
  - 什么是singleflight：Go 的`golang.org/x/sync/singleflight` ，让 同一个 key 的并发在飞请求只执行一次 ，其余调用等待并共享这一次的结果。
```
100 个并发请求 key = "config:v42"
        │
        ▼
   singleflight
        │  只放行 1 个
        ▼
   查 DB / 拉快照
        │
        └──▶ 99 个等待者共享同一个结果
```

## 线上 CPU 高、延迟高、goroutine 泄漏怎么定位？
- 先看指标：QPS、p99、CPU throttling、GC/分配、goroutine 数、队列深度、锁等待、下游 RTT/错误率；确认是全量还是单实例/单品种。
- 用 pprof：go tool pprof http://host:6060/debug/pprof/profile?seconds=30（CPU）、/debug/pprof/heap（内存）、/debug/pprof/goroutine?debug=1（协程栈）、block/mutex；必要时 go tool trace。
- 常见根因：热路径大日志/序列化、锁竞争、channel 堆积、goroutine 泄漏（无退出条件）、连接池/文件句柄耗尽、DNS/TLS、GC 或容器 CPU limit 抖动；修复后压测对比。

## pprof相关
- 如何抓取pprof：go tool pprof localhost:9090/debug/pprof/{goroutine,heap,profile} , 分别为 {协程数量，对象分配，cpu占用}
- 查看当前堆占用情况 curl -s localhost:8080/debug/pprof/heap?debug=1 | head -n 100
```
opd-budgetbackend-live-sg(ops4|10.210.45.3:8080)@~/go/src/git.garena.com/shopee/sz-devops/OPD/budget/budget_backend$ curl -s  localhost:8080/debug/pprof/heap?debug=1 | head -n 100                                                        
heap profile: 1237: 472410560 [109390: 9473642080] @ heap/1048576                                                                                                                                                                          
417: 122978304 [417(对象数量): 122978304（占用字节）] @ 0xdc5d2a 0xdc5bd1 0xdc0a28 0xdc6b09 0xdc6b0a 0x449e26 0x449d71 0x449d71 0x449d71 0x449d71 0x43cdd3 0x46d781                                                                                              
#       0xdc5d29        github.com/allegro/bigcache/v3/queue.NewBytesQueue+0x2a9        /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/queue/bytes_queue.go:65                                                                     
#       0xdc5bd0        github.com/allegro/bigcache/v3.initNewShard+0x150               /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/shard.go:443                                                                                
#       0xdc0a27        github.com/allegro/bigcache/v3.newBigCache+0x587                /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/bigcache.go:98                                                                              
#       0xdc6b08        github.com/allegro/bigcache/v3.New+0x168                        /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/bigcache.go:46                                                                              
#       0xdc6b09        budget_backend/internal/pkg/mylog.init.0+0x169                  /root/go/src/git.garena.com/shopee/sz-devops/OPD/budget/budget_backend/internal/pkg/mylog/logger.go:20                                             
#       0x449e25        runtime.doInit+0x125                                            /usr/local/go/src/runtime/proc.go:6222                                                                                                             
#       0x449d70        runtime.doInit+0x70                                             /usr/local/go/src/runtime/proc.go:6199                                                                                                             
#       0x449d70        runtime.doInit+0x70                                             /usr/local/go/src/runtime/proc.go:6199                                                                                                             
#       0x449d70        runtime.doInit+0x70                                             /usr/local/go/src/runtime/proc.go:6199                                                                                                             
#       0x449d70        runtime.doInit+0x70                                             /usr/local/go/src/runtime/proc.go:6199                                                                                                             
#       0x43cdd2        runtime.main+0x1d2                                              /usr/local/go/src/runtime/proc.go:233                                                                                                              
                                                                                                                                                                                                                                           
232: 121634816 [232: 121634816] @ 0xdbfd3e 0xdbfc15 0xdc406f 0xdc118d 0xfc3450 0xfc4a8b 0xfc3b27 0x46d781                                                                                                                                  
#       0xdbfd3d        github.com/allegro/bigcache/v3/queue.(*BytesQueue).allocateAdditionalMemory+0x9d        /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/queue/bytes_queue.go:119                                            
#       0xdbfc14        github.com/allegro/bigcache/v3/queue.(*BytesQueue).Push+0x194                           /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/queue/bytes_queue.go:97                                             
#       0xdc406e        github.com/allegro/bigcache/v3.(*cacheShard).set+0x3ae                                  /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/shard.go:142                                                        
#       0xdc118c        github.com/allegro/bigcache/v3.(*BigCache).Set+0x8c                                     /root/go/pkg/mod/github.com/allegro/bigcache/v3@v3.1.0/bigcache.go:152                                                     
#       0xfc344f        budget_backend/internal/cache.(*defaultLocalCache).Set+0x6f                             /root/go/src/git.garena.com/shopee/sz-devops/OPD/budget/budget_backend/internal/cache/cache.go:47                          
#       0xfc4a8a        budget_backend/internal/cache.RefreshCache+0xe8a                                        /root/go/src/git.garena.com/shopee/sz-devops/OPD/budget/budget_backend/internal/cache/cache.go:188                         
#       0xfc3b26        budget_backend/internal/cache.Init.func1+0x206                                          /root/go/src/git.garena.com/shopee/sz-devops/OPD/budget/budget_backend/internal/cache/cache.go:79  

```

- 查看当前堆内存占用详情：curl -s localhost:8080/debug/pprof/heap?debug=1 | grep -i "memstats" -A 20
```
curl -s localhost:8080/debug/pprof/heap?debug=1 | grep -i "memstat" -A 20
# runtime.MemStats
# Alloc = 783868320
# TotalAlloc = 44116188536
# Sys = 4945497752
# Lookups = 0
# Mallocs = 600895999
# Frees = 599813017
# HeapAlloc = 783868320
# HeapSys = 4675043328 分配过的
# HeapIdle = 3882647552 闲置但未归还
# HeapInuse = 792395776
# HeapReleased = 3825942528
# HeapObjects = 1082982
# Stack = 1605632 / 1605632
# MSpan = 1592832 / 52485120
# MCache = 9600 / 15600
# BuckHashSys = 3529951
# GCSys = 206202944
# OtherSys = 6615177
# NextGC = 1508420848
# LastGC = 1772255292281436381
```

## 什么是g0什么是m0
- go进程最初创建的系统线程是m0，一个go进程有且仅有一个m0。
- 每一个m都有且仅有一个g0
- g0和m0都是在汇编层面就赋值了

## Go程序的启动过程
- 从runtime/asm_amd64.s进入，其中调用了一些golang函数，可以大致描述go程序的启动过程
- runtime.check:进行各种检查，包括类型的长度Sizeof、结构体字段的偏移量、CAS操作、指针操作、原子操作、汇编指令、栈大小检查等
- runtime.args:处理命令行参数
- runtime.osinit:绑定cpu个数
- runtime.schedinit:初始化堆栈空间，**调度器processor**数量设置，GC参数设置（不启动GC）
- runtime.newproc:创建**g**用来执行runtime.main
- runtime.mstart:**启动m**调度g
- runtime.main:执行init，启动GC，执行用户main函数

## Golang中的垃圾回收步骤
https://juejin.cn/post/7111515970669117447
- Go1.4之前，采用的是简单的 STW-标记-清除 方式，性能非常差。

- Go1.5-Go1.7 引入了三色标记法和插入写屏障, 在标记阶段可以并发执行，减少了STW时间. 插入写屏障：标记过程中被根引用对象标记为灰色，栈对象全都标记为灰色，但是需要STW重新扫描所有栈对象。

- Go1.8 为了减少重新扫描栈的性能损耗，引入了 混合写屏障：该写屏障会将覆盖的对象标记成灰色(删除写屏障)并在当前栈没有扫描时将新对象也标记成灰色(插入写屏障)，新建对象直接标记为黑色。
    - sweep termination（清理终止）：STW，所有的 P（处理器）都会进入 safe-point（安全点），如果当前垃圾收集循环是强制触发的，处理还未清理的内存管理单元
    - the mark phase（标记阶段）：开启写入屏障、协助线程，将根对象入队；**恢复程序执行**，标记进程 和 协助线程 会开始**并发标记**内存中的对象（三色标记）。对于任何指针写入和新的指针值，都会被写屏障覆盖，而所有新创建的对象都会被直接标记成黑色
    - mark termination（标记终止）：STW，关闭 GC工作线程 以及 协助线程，清理处理器上的线程缓存
    - the sweep phase（清理阶段）：关闭写屏障，**恢复程序执行**，并发清理内存单元

<img width="902" alt="image" src="https://github.com/1130646208/interview_knowledge/assets/20124029/780a29e1-247f-4567-b019-9d943183f41c">


## Golang STW机制的演变（字节跳动）[不错的文章](https://community.apinto.com/d/34057-golang-gc)
Golang v1.3之前采用传统采取标记-清除法，需要STW，暂停整个程序的运行。
在v1.5版本中，引入了三色标记法和插入写屏障机制，其中插入写屏障机制只在堆内存中生效。但在标记过程中，最后需要对栈进行STW。
Go 在 1.8 的时候为了简化 GC 的流程，同时减少标记终止阶段的重扫成本，将 Dijkstra 插入屏障和 Yuasa 删除屏障进行混合，形成混合写屏障。该屏障提出时的基本思想是：对正在被覆盖的对象进行着色，且如果当前栈未扫描完成，则同样对指针进行着色。

## Golang中GC触发方式
- 手动调用runtime.gc
- 自动触发:触发条件由 runtime.forcegcperiod 变量控制，默认为2 分钟。当超过两分钟没有产生任何 GC 时，强制触发 GC。
- 自动触发:触发内存的阀值，内存达到上次gc后的2倍

## 用户在并发CMS期间改了引用，Golang怎么通过写屏障保障三色不变性？[不错的文章](https://community.apinto.com/d/34057-golang-gc)
-  那如果用户在并发CMS期间改了引用，写屏障如何保证三色不变性: A: 插入屏障和删除屏障共同保证 插入写屏障:对象A引用C，A黑C白，会把C加入写屏障buf，最终flush到扫描队列。 删除屏障：被删除的对象，如果自身为灰色或者白色，那么被标记为灰色。（保护灰色到白色的路径不会断）。 插⼊写屏障和删除写屏障的短板： 插⼊写屏障：结束时需要STW来重新扫描栈，标记栈上引⽤的⽩⾊对象的存活； 删除写屏障：回收精度低，GC开始时STW扫描堆栈来记录初始快照，这个过程会保护开始时刻的所有存活对象。

## Golang http库设计原理，为什么不池化？（字节跳动）
- 原理：监听端口->如果有新连接直接启动goroutine处理没有池化
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/f9260c70-a2ff-4572-a6be-2b9e34ad930f)
- 为什么不池化？ 在 C++/Java 实现线程池时，通常可能为了解决创建取消线程开销过大的问题，同时也为不同优先级的请求提供不同的调度模式。 但是 Golang 已经实现了 M:N 的用户态线程 Goroutine,开销很小。对一些特殊的、知道量级的项目，采用goroutine池可能有一定意义，但是大部分情况下不需要，或许也需要严格的 bench。 用池是可以提升运行效率，降低内存使用的。所以内存吃紧的可以用池优化。不过一般的应用达不到这个量级。

## interface 的底层实现（字节跳动）
Go 语言根据接口类型是否包含一组方法将接口类型分成了两类：
- 使用 runtime.iface 结构体表示包含方法的接口
- 使用 runtime.eface 结构体表示不包含任何方法的 interface{} 类型；

**空接口定义**

runtime.eface 结构体在 Go 语言中的定义是这样的：
```golang
type eface struct { // 16 字节
	_type *_type
	data  unsafe.Pointer
}
//runtime/type.go
type _type struct {
    size       uintptr
    ptrdata    uintptr // size of memory prefix holding all pointers
    hash       uint32
    tflag      tflag
    align      uint8
    fieldalign uint8
    kind       uint8
    alg        *typeAlg
    // gcdata stores the GC type data for the garbage collector.
    // If the KindGCProg bit is set in kind, gcdata is a GC program.
    // Otherwise it is a ptrmask bitmap. See mbitmap.go for details.
    gcdata    *byte
    str       nameOff
    ptrToThis typeOff
}
```
Go 由于 interface{} 类型不包含任何方法，所以它的结构也相对来说比较简单，只包含指向底层数据和类型的两个指针。从上述结构我们也能推断出 — Go 语言的任意类型都可以转换成 interface{}。我们都知道，runtime._type 是 Go 语言类型的运行时表示。下面是运行时包中的结构体，其中包含了很多类型的元信息，例如：类型的大小、哈希、对其以及种类等。
- size 字段存储了类型占用的内存空间，为内存空间的分配提供信息；
- hash 字段能够帮助我们快速确定类型是否相等；
- equal 字段用于判断当前类型的多个对象是否相等，该字段是为了减少 Go 语言二进制包大小从 typeAlg 结构体中迁移过来的[4](https://draveness.me/golang/docs/part2-foundation/ch04-basic/golang-interface/#fn:4)； 我们只需要对 runtime._type 结构体中的字段有一个大体的概念，不需要详细理解所有字段的作用和意义。 runtime._type 是 Go 语言类型的运行时表示。下面是运行时包中的结构体，其中包含了很多类型的元信息，例如：类型的大小、哈希、对齐以及种类等。

**非空接口定义**

另一个用于表示接口的结构体是 runtime.iface，这个结构体中有指向原始数据的指针 data，不过更重要的是 runtime.itab 类型的 tab 字段。
```golang
type iface struct { // 16 字节
	tab  *itab
	data unsafe.Pointer
}
type itab struct {
    inter  *interfacetype
    _type  *_type
    link   *itab
    hash   uint32 // copy of _type.hash. Used for type switches.
    bad    bool   // type does not implement interface
    inhash bool   // has this itab been added to hash?
    unused [2]byte
    fun    [1]uintptr // variable sized
}
```
Go iface 结构体中有指向原始数据的指针 data，不过更重要的是 runtime.itab 类型的 tab 字段。

runtime.itab 结构体是接口类型的核心组成部分，每一个 runtime.itab 都占 32 字节，我们可以将其看成接口类型和具体类型的组合，它们分别用 inter 和 _type 两个字段表示：
除了 inter 和 _type 两个用于表示类型的字段之外，上述结构体中的另外两个字段也有自己的作用：
- hash 是对 _type.hash 的拷贝，当我们想将 interface 类型转换成具体类型时，可以使用该字段快速判断目标类型和具体类型 runtime._type 是否一致；
- fun 是一个动态大小的数组，它是一个用于动态派发的虚函数表，存储了一组函数指针。虽然该变量被声明成大小固定的数组，但是在使用时会通过原始指针获取其中的数据，所以 fun 数组中保存的元素数量是不确定的；

## Golang中不能recover的场景（触发了runtime.throw)
- 并发读写map
- 堆栈内存耗尽OOM，线程限制耗尽
- 启动nil的goroutine
- goroutine死锁


## 进程、线程和协程之间的区别
- 关系上：进程是操作系统分配资源的最小单位，进程之间数据相互隔离；线程运行在进程之中，共享进程的内存空间，是cpu调度的最小单位；协程运行在线程之中；
- 调度上：进程和线程由操作系统调度，需要切换到内核态；协程由用户态调度
- 适合场景：进程和线程适合cpu密集型，协程适合io密集型
- 典型例子：gouroutine和python的asyncio，前者可以并行，后者则是单线程事件循环
- 线程和协程的区别



 对比 | goroutine | thread 
 -- | -- | --
栈大小| 初始2kb，动态增长| 大小固定，通常MB级别
调度| runtime调度，M:N模型| 操作系统内核调度
通信| channel | 共享内存、锁
切换、创建开销|用户态开销小| 内核态开销大

## Golang和Java区别
- 函数重载
Go不允许函数重载，必须具有方法和函数的唯一名称。java允许函数重载。

- 封装
Java：class 关键字组织对象，所有方法和字段都定义在类内。
Go: struct 关键字组织对象，struct内可以有字段和方法（方法组织形式不是字节在struct内声明），也允许方法和字段脱离方法之外，这些方法属于包。

- 多态
Java通过类继承或接口来实现多态；Go 只能通过接口来模拟实现多态。（Java默认允许多态。而Go本身不支持多态。）
Go并不是面向对象的编程语言，Go不像Java、C++有类的概念，但可以基于结构体来实现类和类的方法的概念。
Go本身不支持多态，Go 语言的结构体明确不支持像Java这种形式的多态，外结构体的方法不能覆盖内部结构体的方法。但面向对象的多态性可以通过 Go 的接口特性来模拟。

- 访问权限
Go语言通过大小写控制包外可访问还是不可访问。（首字母大写是公有的（public），首字母小写是私有的（private）) Java通过访问修饰符（public、private、protected)来控制变量、方法或类的访问权限。

- 接口
Go：Duck typing方式，在使用时抽象出接口，有点先实现后抽象。Go 的 interface 写起来更自由，无需显式实现，只要实现了与 interface 所包含的所有函数签名相同的方法即可。
Java：提倡先定义，后实现。J需要在类的定义上显式地使用关键字实现了某些接口（implements），才可以说这个类具备了接口定义的能力。
在Go中实现接口并不需要使用类似于 Java 语言的 implements 关键字，结构体和接口会自动产生关联。

- 继承
Java的继承通过extends关键字完成，不支持多继承。
Go语言的继承通过匿名组合完成：基类以Struct的方式定义，子类只需要把基类作为成员放在子类的定义中，并且可以通过调整基类成员的位置改变内存布局，支持多继承。

- 值引用和地址引用
Go：所有对象默认是值应用，在对象前加&表示地址引用。
Java: 基础类型是值引用，其他对象是地址引用。

- 异常处理设计
Go语言没有类似于Java、.NET中的异常处理机制，虽然可以使用defer、panic、recover模拟，但官方并不主张这样做。Go语言的设计者认为应该在设计开发的时候充分考虑使用场景可能出现的情况，处理好已知和未知的错误与异常。

- 协程
协程是 Go 语言作为并发编程语言最为重要的特色之一，协程用起来比线程更加简单，占用的资源也更少。通常在一个进程里启动上万个线程就已经不堪重负，但是 Go 语言允许你在单机上启动百万协程也可以轻松应付。 Java并没有从语言层面默认提供协程的实现，而是更多靠社区第三方的协程类库。

- 并发编程
在Java中，通常借助于共享内存（全局变量）作为线程间通信的媒介，但在Golang中使用的是通道（channel）作为协程间通信的媒介，这也是Golang中强调的:
不要通过共享内存通信，而通过通信来共享内存

## 类型断言的实现，类型断言的性能？
- 空接口类型断言实质是将eface中_type与要匹配的类型进行对比，匹配成功在内存中组装返回值，匹配失败直接清空寄存器，返回默认值。
- 非空接口类型断言的实质是 iface 中 *itab 的对比。*itab 匹配成功会在内存中组装返回值。匹配失败直接清空寄存器，返回默认值。
- 空接口类型的类型断言代价并不高，与直接类型转换几乎没有性能差异

- 空接口类型使用type switch进行类型断言时，随着case的增多性能会直线下降
- 非空接口类型进行类型断言时，随着接口中方法的增多，性能会直线下降
- 直接进行方法调用要比非空接口类型进行类型断言要高效很多

## Go string底层实现（字节跳动）
golang中字符串底层是stringStruct，包含一个指向底层字节数组的指针和表示长度的整数
```golang
type stringStruct struct {
    str unsafe.Pointer
    len int
```

## Go slice底层实现
```golang
type slice struct {
	array unsafe.Pointer
	len   int
	cap   int
}
```

## map底层实现

map底层由hmap组成，其中最核心的字段是B和buckets（bmap），buckets数量等于2^B，一个bucket中存储8个k-v对。如果bucket满了，则存储到overflow bucket中。

```golang
type hmap struct {
	count     int
	flags     uint8
	B         uint8
	noverflow uint16
	hash0     uint32

	buckets    unsafe.Pointer
	oldbuckets unsafe.Pointer
	nevacuate  uintptr

	extra *mapextra
}

type mapextra struct {
	overflow    *[]*bmap
	oldoverflow *[]*bmap
	nextOverflow *bmap
}

```

![image](https://github.com/1130646208/interview_knowledge/assets/20124029/ffd86694-5d96-44eb-95cb-e8b5b81cf067)

- 寻址方式：计算key的hash值，先利用hash的低B位寻找bucket位置，再利用高8位定位元素在bucket中的位置。
- 扩容时机：
    1. bucket都快满了：loadFactor=(count/2^B) > 6.5 即 平均每个bucket中有6.5个元素就扩容
    2. overflow 的 bucket 数量过多（可能是删了很多元素）：当 B 小于 15，overflow 的 bucket 数量超过 2^B（普通bucket）扩容；当 B >= 15，如果 overflow 的 bucket 数量超过 2^15，则扩容。
- map扩容原理：
    1. 对应扩容时机1，会触发双倍扩容：buckets指向新开辟的桶，oldbuckets指向原来的旧桶，旧桶的键值对会**渐进式**分流到两个新桶中。全部驱逐完了会删除旧桶。
    2. 对应扩容时机2，会触发等量扩容：创建和旧桶数目一样多的新桶，然后把原来的键值对迁移到新桶中。
    3. 渐进式扩容：插入或修改、删除 key 的时候，都会尝试进行搬迁 buckets 的工作，每次最多搬迁两个bucket
- map暂时没有实现缩容，只能重新创建一个新的map并将元素搬进来

## sync.Map原理简述
- 通过 read 和 dirty 两个字段实现数据的读写分离，读的数据存在只读字段 read 上，将最新写入的数据则存在 dirty 字段上
- 读取时会先查询 read，不存在再查询 dirty，写入时则只写入 dirty
- 读取 read 并不需要加锁，而读或写 dirty 则需要加锁
- 另外有 misses 字段来统计 read 被穿透的次数（被穿透指需要读 dirty 的情况），超过一定次数则将 dirty 数据更新到 read 中（触发条件：misses=len(dirty)）

## context的实现
- 用途：context主要实现goroutine之间的上下文传递和信号传递，以控制子goroutine运行
- 构成：本质是一个接口，四个方法`Deadline() (deadline time.Time, ok bool); Done() <-chan struct{}; Err() error; Value(key any) any`
- UML:
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/4cf4ef80-5c88-4120-979a-ed94ac340c5c)
- cancelCtx:关闭 c.done;取消 c 的所有孩子 Context;如果 removeFromParent 为 true，会将 c 从其父 Context 的 children 属性中移除
- timerCtx(带有定时器的cancelCtx)

## channel相关问题
- **对已经关闭的channel读写会怎样？** 读完chan中剩余的值之后，会读到0值；写会panic
- **for select时，如果通道已经关闭会怎么样？如果select中只有一个case呢？** 会一直读到已经关闭的chan，如果只有一个case则会deadlock
- **读写未初始化的channel会怎么样？** 均会阻塞

## golang一些web框架对比

对比 | GoFrame | Beego | Iris | Gin
-- | -- | -- | -- | --
突出优点 | goframe主要以工程化和企业级方向为主，特别是模块化设计和工程化设计思想非常棒。针对业务项目而言，提供了开发规范、项目规范、命名规范、设计模式、开发工具链、丰富的模块、高质量代码和文档，社区活跃。作者也是资深的PHP开发者，PHP转Go的小伙伴会倍感亲切。 | beego开源的比较早，最早的一款功能比较全面的Golang开发框架，一直在Golang领域有着比较大的影响力，作者谢大多年组织着国内影响力比较大GopherCN活动。beego有着比较丰富的开发模块、开箱即用，提供了基于MVC设计模式的项目结构、开发工具链，主要定位为Web开发，当然也可以用于非Web项目开发。 | iris主要侧重于Web开发，提供了Web开发的一系列功能组件，基于MVC开发模式。iris这一年发展比较快，从一个Web Server的组件，也慢慢朝着beego的设计方向努力。 | gin专注于轻量级的Web Server，比较简单，易于理解，路由和中间件设计不错，可以看做替代标准库net/http.Server的路由加强版web server。献给爱造轮子的朋友们。
突出缺点 | 开源时间较晚，推广过于佛系，目前主要面向国内用户，未推广海外。 | 起步较早，自谢大创业后，近几年发展较慢。非模块化设计，对第三方重量级模块依赖较多。 | 号称性能最强，结果平平。非模块化设计。最近两年开始朝beego方向发展，但整体框架能力还不完备，需要加油。 | 功能简单易用，既是优点，也是缺点。

