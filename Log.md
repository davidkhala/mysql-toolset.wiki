REDO、UNDO和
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


