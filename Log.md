
https://blog.csdn.net/Post_Yuan/article/details/128735936
# BINLOG： Server层的日志

BINLOG日志作为MySQL操作记录归档的日志。
- [DML, DDL]记录了所有对数据库有变更的操作(数据、表结构、索引等变更)
- BINLOG以事件形式记录
- BINLOG还记录了语句执行的耗时。
BINLOG有三种记录格式
- ROW: 记录变更的数据行
  - 如果一个UPDATE语句修改一百行数据，就会记录100行对应的记录日志。
- STATEMENT: 基于SQL语句级别的记录日志
  - 只会记录这个update语句。此模式非常节省日志空间，避免大量的IO操作。
- MIXED: 一般语句修改使用STATEMENT格式保存，如一些函数或语句无法完成主从复制的操作则采用ROW格式保存。

BINLOG写入有以下几种事务日志策略：
- `sync_binlog=0`: 每次提交事务binlog不会马上写入磁盘，而是先写到page cache，有丢失日志的风险。
- `sync_binlog=1`: 每次提交都会执行fsync将binlog写入到磁盘。
- `sync_binlog>1`: 每次提交事务先写到page cache，只有等到积累了N个事务之后才fsync写入到磁盘，有丢失N个事务日志的风险。
# REDO Log
REDO日志属于InnoDB层的日志，用来支持InnoDB的事务特性。

# UNDO Log
UNDO日志属于InnoDB层的日志

MVCC实现：由于 InnoDB具有记录UNDO日志的能力，因此MySQL的MVCC是通过UNDO来实现的，不过与Oracle不同的是，MySQL的MVCC是基于记录级的，它通过UNDO来形成行的版本链。
                        

