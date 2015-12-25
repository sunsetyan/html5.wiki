使用命令行
========
# 1. 说明: 
本部分给出在数据库Prod环境和Staging环境通过命令后进行数据库操作时的基础规范。请各位补充或指出更好的替代方案。

# 2. 新手模式: 
mysql -uroot -p --i-am-a-dummy # 我是个新手,这样执行全表删除或者修改的时候，会提示如下信息，建议操作生产环境时开启  
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column

# 3. 导入导出数据时的字符集设置
执行SQL文件时必须指定字符集,导出字符集的时候默认是-default-character-set=utf-8  
mysql -u root -p -default-character-set=latin1 name < backup.sql  

# 4. 多使用数据库库间复制，可以使用临时表或者临时库来进行过渡
INSERT INTO new_db.new_table_name SELECT field1, field2 .. filedn FROM old_db.old_table_name;

# 5. 查看权限: 
SHOW GRANTS FOR user@'%' ,指导原则就是，每个账户只有需要解决所有业务的最小权限，本地和远程时可以配置不同权限。  

# 6. 无法登陆
无法登陆数据库时查看MySQL服务器的工作状态(比如当连接数本身已经满了的情况),另外自动化监控脚本当中也可以多多应用mysqladmin  
mysqladmin -uroot -p -i 5 ping # printout 'mysql is alive' per 5 seconds  
mysqladmin -uroot -p status # Uptime: 394 Threads: 1 Questions: 7 slow queries: 0 Opens: 15 Flush tables : 1 ...  
mysqladmin -uroot -p processlist  
+----+------+-----------+----+---------+------+-------+------------------+
| Id | User | Host      | db | Command | Time | State | Info             |
+----+------+-----------+----+---------+------+-------+------------------+
| 8  | root | localhost |    | Query   | 0    |       | show processlist |
+----+------+-----------+----+---------+------+-------+------------------+

# 7. 大量数据的INSERT:  
--------------------------------------------------------------------------
7.1 INSERT INTO ... VALUES (),(),()..
7.2 LOAD DATA ..
7.3 写入临时表 INSERT INTO .. SELECT ..
--------------------------------------------------------------------------

# 8. 大量数据UPDATE
--------------------------------------------------------------------------
(导入csv文件到临时表)
SELECT 唯一字段,变更字段
查询结果写入临时表
给临时表创建组合索引
循环临时表每条记录
根据临时表的唯一字段值，更新目标表的相关字段值
--------------------------------------------------------------------------

# 9. 大量数据DELETE
--------------------------------------------------------------------------
先查询出要删除数据的唯一标识写入临时表，然后游标循环删除,可以统计数目
--------------------------------------------------------------------------

# 10. 变更的注意事项
10.1 增加字段必须要有默认值
例如:
ALTER TABLE tmp_test ADD COLUMN gmt_CreateDate TIMESTAMP NOT NULL DEFAULT ‘0000-00-00 00:00:00’;
10.2 增加的字段不能指定字段顺序，必须默认尾部增加模式,避免生产环境因为浪费太多时间用于数据重整
10.3 建议表设计都设置为NOT NULL 且默认值:非NULL且有默认值的字段属性，有利于提高数据比对检索的性能，更加有利于索引结构的优化
10.4 同一表增加多个字段，不分多条语句，而应只用一条变更语句
10.5 数据库字段约束的确定是另外一个问题。

# 11. 事务控制
--------------------------------------------------------------------------
mysql> start transaction; # 开启事务
mysql> begin # 同上
mysql> rollback # 回滚事务
mysql> savepoint point1 # 建立一个名为point1的保存点
mysql> rollback to point1 # 回滚到保存点point1;
mysql> commit # 提交事务,不然无法开始下一次事务
--------------------------------------------------------------------------

==使用MySQL客户端工具==