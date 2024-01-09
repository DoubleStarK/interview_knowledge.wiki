## InnoDB的优势
- InnoDB的主键索引的叶子节点存储着行数据，因此主键索引非常高效。
- InnoDB非主键索引的叶子节点存储的是主键和其他带索引的列数据，因此查询时做到覆盖索引会非常高效。

## MySQL 中 InnoDB 支持的四种事务隔离级别名称，以及逐级之间的区别?


隔离级别 | 脏读 | 不可重复读 | 幻读
-- | -- | -- | --
Read Uncommitted | √ | √ | √
Read Committed | × | √ | √
Repeatable Read | × | × | √
Serializable | × | × | ×

