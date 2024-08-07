# 概述

记录了mysql数据库更改的所有操作， 不记录select,show等不改变数据的SQL。

主要用途

- 数据恢复: 基于时间点恢复，通过binlog把数据恢复到某一个时间点
- 主从复制： 必须在主服务开启binlog
- 审计

# 格式

- statement模式： 记录原生sql， 日志小，性能高， 但是如果执行uuid(),now()等不确定的函数，会出现主从不一致
- row模式： 记录更改前，更改后的值， 详细，日志大。
- mixed模式： 前两种混合， 默认采用statment，某些情况采用row格式
  - 如执行了uuid(), found_rows(),user()等语句， 
  - 使用了insert delay语句，
  - 使用了用户自定义函数UDF，
  - 使用了临时表
- 如何查看  show variables like 'binlog_format';


# 开启日志

配置文件 my.cnf
```ini
[mysqld]
log_bin = dir/[filename]
```
实测 mysql 8.3是开启的, 目录在 /var/lib/mysql ，存在文件
- binlog.index  记录了有几个文件
- binlog.000001 - 00000x 若干个文件

# 查看日志
可查看
```sql
show variables like '%log_bin%';
```


- 查看是否启用  show variables like 'log_bin' 
- 查看所有日志文件列表  show binary logs;
- 查看正在写入的文件 show master status;
- 查看日志内容  mysqlbinlog /var/lib/mysql/binlog.000001 (实践未找到命令)
- 
# 删除日志 (未实践)
  - 全部清除： reset master;
  - 指定文件删除： purge binary logs to 'binlog.000001'; 
  - 指定时间删除： purge binary logs before '2021-06-01 00:00:00'; 
  - 自动： 设置  expire_logs_days 参数，
    - 表示超出此天数几天将被自动删除
    - 如果值为0表示不开启。 
    - 删除发生在Mysql启动，或者FLUSH日志时。
可查看
```sql
 show variables like '%expire%';
```