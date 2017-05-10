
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

* Example
```SQL
-- 创建一个用户
CREATE USER caoxiangqian
IDENTIFIED BY cxqpwd
DEFAULT TABLESPACE NBA_DATA_TBSP
TEMPORARY TABLESPACE TMP_TBSP
QUOTA UNLIMITED ON NBA_DATA_TBSP;

-- 给用操作数据库的权限
grant resource, connect to caoxiangqian;

-- 测试
create table test (id number(11), name varchar2(16 char));
insert into test values (11111, 'caoxiangqian');
select * from test;

```