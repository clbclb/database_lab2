姓名：陈礼邦

学号：2023201805

实验环境：Ubuntu24.04

# 一、安装

安装的时候，没有注意到报告要求要有三张截图，不过我linux环境下几行命令就能够搞定了。

学长推荐的博客要使用yum命令，但是yum命令是Red Hat系列Linux（如CentOS、Fedora等）的包管理器。

我在[网上](https://blog.csdn.net/weixin_45626288/article/details/133220238)找了一下，只需要这几行命令就够了。

```
sudo apt search mysql-server
sudo apt install -y mysql-server-8.0
sudo systemctl start mysql
sudo systemctl enable mysql
```

就可以完成了。

然后用命令检测是否正确安装

```
sudo systemctl status mysql
```

![](./picture/1.png)

然后用

```
sudo mysql -uroot -p
```

启动数据库

因为博客里面的是安装是服务器，因此配置ip地址，密码什么的都可以不用。

# 二、创建表

如果去deepseek问一下“在 MYSQL中创建 TPC-H 的 schema”就能够得到和文档中差不多的语句，值是列名有一些不同，甚至参数都差不多。

首先用命令

```
SHOW DATABASES;
```

查询有哪些数据库，得到如下答案

```
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
```

不过我们需要自己新建一个数据库来完成这些操作

```
CREATE DATABASE IF NOT EXISTS tpch;
USE tpch;
```

可以用

```
SELECT DATABASE();
```

来判断当前使用的数据库名字
```
mysql> SELECT DATABASE();
+------------+
| DATABASE() |
+------------+
| tpch       |
+------------+
1 row in set (0.00 sec)
```
表示转换成功

然后用文档给的命令把表名插入

![](/picture/2.png)

```
mysql> SHOW TABLES;
+----------------+
| Tables_in_tpch |
+----------------+
| customer       |
| lineitem       |
| orders         |
| part           |
| partsupp       |
| region         |
| supplier       |
+----------------+
7 rows in set (0.00 sec)
```

# 三、修改定义

文档中给的命令也有些不正确，主要是创建的时候表都是小写字母，但是这些命令都是用大写字母。

![](./picture/3.png)

# 四、数据倒入

我直接使用命令复制会有如下的报错：
```
The MySQL server is running with the --secure-file-priv option so it cannot execute this statement
```

网上的说法是要将文件复制到相应的目录下就可以了。

```
SHOW VARIABLES LIKE 'secure_file_priv';
+------------------+-----------------------+
| Variable_name    | Value                 |
+------------------+-----------------------+
| secure_file_priv | /var/lib/mysql-files/ |
+------------------+-----------------------+
```

然后把文件复制到/var/lib/mysql-files/中就可以导入了。

注意是文件，不是文件夹，如果直接复制文件夹进去是导入不了的。

然后执行命令有一些顺序的问题

如果直接按照给的命令

```
LOAD DATA INFILE '/var/lib/mysql-files/region.tbl' INTO TABLE region FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/nation.tbl' INTO TABLE nation FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/partsupp.tbl' INTO TABLE partsupp FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/customer.tbl' INTO TABLE customer FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/lineitem.tbl' INTO TABLE lineitem FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/orders.tbl' INTO TABLE orders FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/part.tbl' INTO TABLE part FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
LOAD DATA INFILE '/var/lib/mysql-files/supplier.tbl' INTO TABLE supplier FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
```

其中有两条会报错

```
mysql> LOAD DATA INFILE '/var/lib/mysql-files/nation.tbl' INTO TABLE nation FIELDS TERMINATED BY '|' LINES TERMINATED BY '\n';
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`tpch`.`nation`, CONSTRAINT `nation_ibfk_1` FOREIGN KEY (`N_REGIONKEY`) REFERENCES `region` (`R_REGIONKEY`))
```

这是因为外键的约束导致的，其他的导入以后再执行一次就能成功了。

![](/picture/4.png)

# 五、SQL查询

1、数据验证

![](/picture/5.png)

符合文档里面要求的customer 约 1,500 行，orders 约 15,000 行，lineitem 约 60,000 行

2、简单的SELECT语句

![](/picture/6.png)

![](/picture/7.png)

![](/picture/8.png)

3. 带JOIN 的查询

查询供应商及其所在国家和地区信息:

![](./picture/9.png)

查询订单及其客户信息（包含国家）:

![](./picture/10.png)

# 六、总结

挺有意思的一个实验，总体时间还算比较短。

只用按照教程去按部就班的做就可以了。

