
### Oracle 创建用户

* 官方文档
[http://docs.oracle.com/database/122/SQLRF/CREATE-USER.htm#SQLRF01503](http://docs.oracle.com/database/122/SQLRF/CREATE-USER.htm#SQLRF01503)

* 语法如下,完整语法，请查看文档
```sql
CREATE USER user
   IDENTIFIED BY password
   DEFAULT TABLESPACE tablespace
   TEMPORARY TABLESPACE  tablespace
   QUOTA { size_clause | UNLIMITED } ON tablespace;
```