# 编程思维
## 设计模式


# Python
### fastapi和flask你都有用到吗？这里面的同步异步有什么区别？
- **Flask：同步阻塞 (WSGI)**
Flask / WSGI：一个请求占一个执行单元

```
请求1 → worker1 [==== 查库 100ms ====] → 返回
请求2 → worker2 [==== 调 API 100ms ====] → 返回
请求3 → 排队...

- 服务器调用 app，app 同步执行到`return` ；中间查库、调外部 API 时，这个进程/线程一直被占着。
- 并发度 = worker 数 × 线程数；想提高并发就加进程/线程，内存和上下文切换成本随之上升。
- 即使有 4 个 worker，第 5 个请求也得排队。
```

- **FastAPI：异步非阻塞 (ASGI)**
FastAPI / ASGI：一个事件循环调度多个协程
```
req1 --await DB--> 挂起 ┐
req2 --await API--> 挂起 ├─ 事件循环继续接新请求
req3 --await DB--> 挂起 ┘
DB/API 完成后 → 回调恢复对应协程

- uvicorn 跑一个事件循环；`async def` 在`await` 真异步 IO 时把控制权交回循环，循环去处理其他请求。
- 一个进程可以同时挂起成千上万个等待 IO 的请求，不需要一请求一线程。
- 关键前提：`await` 的必须是异步库。`requests.get` 、`time.sleep` 、同步 ORM 会 阻塞整个事件循环 ，不是挂起。
```

# C#
## C#和Java的异同点是什么？
一句话 ：C# 和 Java 是“同源不同路”的现代托管语言——OOP、GC、单继承 + 接口、JIT 这些思想高度相似，但 C# 在语言表达力上更激进，Java 更保守、生态更多元。

### 相同点
- 都是静态类型、面向对象、单继承 + 接口、泛型、lambda、反射、注解/特性。
- 都先编译成中间码（C# → IL，Java → bytecode），运行时 JIT，GC 管理内存。
- 都有异常机制、命名空间/包、跨平台运行时、成熟的构建与包管理。
- 企业后端、桌面、移动端都有覆盖；语法同属 C 家族，Java 背景转 C# 上手很快。

### 主要差异

维度 | C# | Java
-- | -- | --
属性/事件 | 语言级 property、event、delegate | getter/setter、Listener、函数式接口
泛型 | 运行时具体化，List<int> 无装箱 | 类型擦除，只能 List<Integer>，有装箱
值类型 | 可自定义 struct / record struct | 只有 8 种 primitive + wrapper，无自定义值类型
异步 | async/await + Task，编译器生成状态机 | CompletableFuture、虚拟线程、响应式框架
查询 | LINQ + 表达式树，可翻译成 SQL | Stream API，无查询语法、无表达式树
异常 | 只有非检查异常 | checked + unchecked 异常
语法糖 | 运算符重载、索引器、扩展方法、partial、unsafe | 无运算符重载；包级私有；模块系统
运行时 | CLR / IL / JIT / Native AOT | JVM / bytecode / JIT / GraalVM
生态 | ASP.NET Core、WPF/MAUI、Unity、NuGet | Spring、Android、Kafka、Maven/Gradle


几个值得展开的点：

- 泛型 ：C# 的`List<int>` 在运行时是真正的 int 列表；Java 擦除后`List<Integer>` 和`List<String>` 是同一个类，反射拿不到类型参数，基本类型要装箱。
- 异步 ：C# 是语言级`async/await` ，基于状态机；Java 过去靠线程池 +`CompletableFuture` ，JDK 21 后可以用虚拟线程，但模型不同。
- 值类型 ：C# 的`struct` 可以栈分配、内联、无 GC 压力，适合高性能和小对象；Java 没有用户自定义值类型。
- 属性/事件 ：C# 写`public string Name { get; set; }` ，Java 要写字段 + getter/setter；C# 的`event` 是语言级观察者，Java 通常用 Listener 接口。
- 异常 ：Java 的 checked exception 强制处理，C# 没有，异常设计更接近“运行时异常”。

### 有 Java 背景时的面试话术 
我有 Java 背景，两者在 OOP、GC、集合、并发这些概念上是相通的。转 C# 主要补三块：属性/委托/事件这类语言习惯，reified 泛型和 struct 的值类型语义，以及 async/await + Task 的异步模型。Java 的 Stream 对应 LINQ，CompletableFuture 对应 Task，理解映射关系后迁移很快。