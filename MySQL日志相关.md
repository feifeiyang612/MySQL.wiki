### 查看MySQL系统日志变量属性命令：
show variables like "%log%";

***
### mysql 正确清理binlog日志
MySQL中的binlog日志记录了数据库中数据的变动，便于对数据的基于时间点和基于位置的恢复，但是binlog也会日渐增大，占用很大的磁盘空间，因此，要对binlog使用正确安全的方法清理掉一部分没用的日志。
#### 【方法一】手动清理binlog
清理前的准备\
1、查看主库和从库正在使用的binlog是哪个文件\
`show master status\G`\
`show slave status\G`\
2、在删除binlog日志之前，首先对binlog日志备份，以防万一\
开始动手删除binlog：\
`purge master logs before '2016-09-01 17:20:00';`  //删除指定日期以前的日志索引中binlog日志文件\
或\
`purge master logs to 'mysql-bin.000022'; ` //删除指定日志文件的日志索引中binlog日志文件
#### 【方法二】通过设置binlog过期的时间，使系统自动删除binlog文件
`show variables like 'expire_logs_days'; `\
+------------------+-------+ \
| Variable_name  | Value | \
+------------------+-------+ \
| expire_logs_days |   0  | \
+------------------+-------+ \
` set global expire_logs_days = 30; `   #设置binlog多少天过期\
` set global max_binlog_size=1073741824;`  #设置binlog文件最大多少，单位M
##### 注意：过期时间设置的要适当，对于主从复制，要看从库的延迟决定过期时间，避免主库binlog还未传到从库便因过期而删除，导致主从不一致！！！

***
