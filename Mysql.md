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

* 读未提交（Read Uncommitted）允许脏读，就是在该隔离级别下，可能读到其他会话未提交事务修改的数据，存在脏读、不可重读读、幻读的问题。
* 读已提交（Read Committed）只能查询到已提交的数据。这是 Oracle 数据库默认的事务隔离级别。存在不可重读读、幻读的问题。
* 可重复读（Repeatable Read）就是在一个事务里相同条件下，无论何时查到的数据都和第一次查到的数据一致。这是 MySQL 数据库 InnoDB 引擎默认的事务隔离级别。在范围查询时存在幻读的问题。
* 串行化（Serializable）是最高的事务隔离级别，它严格服从 ACID 特性的隔离级别。所有的事务依次逐个执行，事务之间互不干扰，该级别可以防止脏读、不可重复读以及幻读。但每个事务读数据时都需要获取表级的共享锁，导致读和写都会阻塞，性能极低。

## MVCC多版本并发控制
> MVCC只在 READ COMMITTED 和 REPEATABLE READ 两个隔离级别下工作。
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/f94baa6d-a171-41a9-bcff-16d3b8977ae0)
* MVCC对于每条记录都会有一个隐藏字段trx_id，对于这条记录的每次操作，这条记录都会链接到一个更新的记录trx_id+1.
* MVCC通过控制ReadView生成策略从而控制Read Committed和Repeatable Read。
![image](https://github.com/1130646208/interview_knowledge/assets/20124029/69d1b930-8b9f-48fa-bfdf-b8b15b9c6688)

