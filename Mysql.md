## InnoDB的优势
- InnoDB的主键索引的叶子节点存储着行数据，因此主键索引非常高效。
- InnoDB非主键索引的叶子节点存储的是主键和其他带索引的列数据，因此查询时做到覆盖索引会非常高效。

## MySQL 中 InnoDB 支持的四种事务隔离级别名称，以及逐级之间的区别?
[讲的最清楚的一集](https://juejin.cn/post/7136112451959848991)
隔离级别 | 脏读 | 不可重复读 | 幻读
-- | -- | -- | --
Read Uncommitted | √ | √ | √
Read Committed | × | √ | √
Repeatable Read | × | × | √
Serializable | × | × | ×

## Mysql RR 没有解决幻读的实例
> 事务A如果有更新操作，则会更新快照（ReadView）
<img width="733" alt="image" src="https://github.com/1130646208/interview_knowledge/assets/20124029/30eb55ad-a3d7-4410-a27d-4cd58f1efcbf">

* 读未提交（Read Uncommitted）允许脏读，就是在该隔离级别下，可能读到其他会话未提交事务修改的数据，存在脏读、不可重读读、幻读的问题。
* 读已提交（Read Committed）只能查询到已提交的数据。这是 Oracle 数据库默认的事务隔离级别。存在不可重读读、幻读的问题。
* 可重复读（Repeatable Read）就是在一个事务里相同条件下，无论何时查到的数据都和第一次查到的数据一致。这是 MySQL 数据库 InnoDB 引擎默认的事务隔离级别。在范围查询时存在幻读的问题。
* 串行化（Serializable）是最高的事务隔离级别，它严格服从 ACID 特性的隔离级别。所有的事务依次逐个执行，事务之间互不干扰，该级别可以防止脏读、不可重复读以及幻读。但每个事务读数据时都需要获取表级的共享锁，导致读和写都会阻塞，性能极低。

## MVCC多版本并发控制
> MVCC只在 READ COMMITTED 和 REPEATABLE READ 两个隔离级别下工作。

![image](https://github.com/1130646208/interview_knowledge/assets/20124029/6b41644b-b216-40ef-94db-fcc1970c15ff)
* MVCC对于每条记录都会有一个隐藏字段trx_id，对于这条记录的每次操作，这条记录都会链接到一个更新的记录trx_id+1（版本链）.
* read-committed、repeatable-read 这两个隔离级别的一个很大不同就是：生成ReadView的时机不同
* ReadView生成区别：**read-committed** —— 每次查询数据前都生成一个 ReadView，trx_ids 将更新为[ 4 ]，版本链通过 trx_id 对比查找到的结果就是源宝3；**repeatable-read** —— 在第一次查询数据时生成一个 ReadView，之后的读都复用之前的。不会有重建的 ReadView , trx_ids 还是 [ 3 ]，MySQL 认为事务3未完成，所以 select 的结果是源宝2。第2次 select 结果和第1次一样，所以叫可重复读。

## Mysql锁最全的一集
https://juejin.cn/post/6931752749545553933
- 共享锁S（select...where xx=yy lock in share mode）：当事务A对数据加上读锁后，其他事务只能对该数据加读锁，不能做任何修改操作，也就是不能添加写锁。
- 排它锁X(select...where xx=yy for update): 其他事务既不能对该数据添加读锁，也不能对该数据添加写锁，写锁与其他锁都是互斥的。
- 乐观锁: 假设数据一般情况下不会造成冲突，所以在数据进行提交更新的时候，才会正式对数据的冲突与否进行检测，如果发现冲突了，则返回给用户错误的信息，让用户决定如何去做。
- 悲观锁: 正如其名，具有强烈的独占和排他特性，每次去拿数据的时候都认为别人会修改，对数据被外界（包括本系统当前的其他事务，以及来自外部系统的事务处理）修改持保守态度，因此，在整个数据处理过程中，将数据处于锁定状态。