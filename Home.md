# **MySQL 从入门到精通**

_作者：Lan Gilfillan_

## 第一章  认识MySQL

### 理解MySQL基础
1. MySQL是一个关系数据库管理系统（RDBMS), MySQL使用结构化查询语言（SQL, Stuctured Query Language）, 所有的关系数据库都使用该语言。

### 数据库术语
1. 每个表由多个行和列组成
2. 每一行包括一个单独的实体的数据，这叫做记录。行和记录是可互换的两个概念。
3. 每一列包括与该记录相关的一项数据，叫做属性。属性和字段是可互换的两个概念。

### 连接到MySQL Server
1. 运行MySQL并存储数据的机器叫做mysql Server.
2. 连接MySQL服务器命令：
   Linux： mysql -h hostname -u username -ppassword databasename

   windows:mysql -h hostname -u username -ppassword databasename

   -h, -u :后面可以有一个空格，也可以没有空格
　　-p : 后面没有空格
   注意：输入命令比较安全的方法，在多用户环境中，只输入-p, 后面省略密码。当MySQL启动时，会提示你输入密码，此时输入密码，它不会出现在屏幕上，这就避免了有人看到你以纯文本输入的密码。
3. 断开连接
   mysql> QUIT
   也可以输入EXIT 或者按Ctrl+D
   注意：MySQL不区分大小写。

### 创建一个表
`mysql> CRATE TABLE sales_rep(`  
   &emsp;`emplyee_number INT,`  
   &emsp;`surname VARCHAR(40),`  
   &emsp;`first_name VARCHAR(30),`  
   &emsp;`commission TINYINT`  
`);`

&emsp; 注意：不要忘记行末尾的分号，所有的mysql 命令必须以分号结束。如果忘记了分号，又按了回车，只需要再按一次回车键之前添加分号。MySQL可以接受多行命令。

### 常用myql命令
1. >show tables;  
列出数据库中现有的表

2. > describe table_name  
检查表的结构
![](C:\Users\yangaifang\Pictures\1.png)

3. > insert info sales_rep(employee_number, surname, first_name, commission ) values(1, 'Rive', 'Sol', 10);  
向表中添加新记录
注意：字符串字段（VARCHAR）的值要用单引号括起来。

在一个insert语句中添加记录
可以使用一个便捷的方法，就是在一个insert语句中输入所欲的数据，每一条记录用逗号分隔
mysql> insert info sales_rep (employee_number, surname, first_name, commission ) values  
(1, 'Rive', 'Sol', 10) ,  
(2, 'Gord', 'Charlene', 15) ,  
(3, 'Serote', 'Mike', 10) ,  

4. 用load data从文本文件插入大量数据
mysql> load data local infile "sales_rep.sql" into table sales_rep;




