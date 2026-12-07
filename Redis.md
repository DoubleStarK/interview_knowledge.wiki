## Redis基本数据类型
- Hash：缓存，分布式锁
- List：文章列表
- Set：点赞数统计、人脉统计
- Sorted Set：排行榜、热度榜
> 基本数据结构与底层结构对应
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/dd75bafa-dad8-4cd4-9099-013b0d9f50d2)

> SDS与C语言的字符串区别

维度 | C 字符串 | SDS
-- | -- | --
取长度 | strlen O(n) | 读 len，O(1)
二进制安全 | 遇 \0 截断 | 按 len 访问，可存任意字节
缓冲区溢出 | strcat 可能越界 | 自动扩容 + 边界检查
频繁追加 | 每次可能 realloc | 预分配 + 惰性释放
兼容性 | — | 末尾仍补 \0，可复用 C 字符串函数



> SkipList
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/8faa2cd6-aad1-46e4-97c5-466ef1e3216b)


## Redis持久化
1）AOF 日志（Append Only File，文件追加方式）：记录所有的操作命令，并以文本的形式追加到文件中（写后日志）。
2）RDB 快照（Redis DataBase）：将某一个时刻的内存数据，以二进制的方式写入磁盘。
3）混合持久化方式：Redis 4.0 新增了混合持久化的方式，集成了 RDB 和 AOF 的优点。

## RDB快照会阻塞线程吗？
* save 命令在主线程中执行，会导致阻塞。
* 而 bgsave 命令则会创建一个子进程，用于写入 RDB 文件的操作，避免了对主线程的阻塞，这也是 Redis RDB 的默认配置。
> redis4.0之前是单线程，4.0之后增加了多线程，主要是体现在大数据的异步删除功能上，例如 unlink key、flushdb async、flushall async 等。


## Redis如何实现高可用
Redis 实现高可用主要有三种方式：主从复制、哨兵模式，以及 Redis 集群。
- 主从复制：将从前的一台 Redis 服务器，同步数据到多台从 Redis 服务器上，即一主多从的模式，这个跟 MySQL 主从复制的原理一样。
- 哨兵模式：哨兵节点监控主从节点，如果主节点故障则重新选举主节点。
- Redis集群：主从模式下我们可以通过增加 salve 节点来扩展读并发能力，但是没办法扩展写能力和存储能力。而集群模式则中所有节点都是主节点，使用一致性哈希算法进行节点选择。（16384个slot）

## redis一致性哈希的原理（[csdn](https://blog.csdn.net/crazymakercircle/article/details/136142399)）
* 第一步：key映射为2^32个slot
* 第二步：slot映射到redis node，关键在此步，用到了hash槽位环

## 缓存击穿，缓存穿透，缓存雪崩
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/bcc6489b-b79c-4ccf-a205-23a74fc0c206)
**解决方案**

击穿：
* 互斥锁方案，保证同一时间只有一个业务线程更新缓存，未能获取互斥锁的请求，要么等待锁释放后重新读取缓存，要么就返回空值或者默认值。
* 不给热点数据设置过期时间，由后台异步更新缓存，或者在热点数据准备要过期前，提前通知后台线程更新缓存以及重新设置过期时间；

穿透：
* 第一种方案，非法请求的限制；
* 第二种方案，缓存空值或者默认值；
* 第三种方案，使用布隆过滤器快速判断数据是否存在，避免通过查询数据库来判断数据是否存在；

雪崩：
* 均匀设置过期时间；
* 互斥锁；
* 后台更新缓存；
