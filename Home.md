一级段落标题
=
二级段落标题
==



使用命令行
=
# 1. 说明: 本部分给出在数据库Prod环境和Staging环境通过命令后进行数据库操作时的基础规范。请各位补充或指出更好的替代方案。

# 2. 新手模式: mysql -uroot -p --i-am-a-dummy # 我是个新手,这样执行全表删除或者修改的时候，会提示如下信息，建议操作生产环境时开启
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column

# 3. 执行SQL文件时必须指定字符集,导出字符集的时候默认是-default-character-set=utf-8
mysql -u root -p -default-character-set=latin1 name < backup.sql

# 4. 多使用数据库库间复制，可以使用临时表或者临时库来进行过渡
INSERT INTO new_db.new_table_name SELECT field1, field2 .. filedn FROM old_db.old_table_name;

# 5. 查看权限: SHOW GRANTS FOR user@'%' ,指导原则就是，每个账户只有需要解决所有业务的最小权限，本地和远程时可以配置不同权限。