refer:[Oracle listener 详解](http://blog.csdn.net/luke_wang/article/details/43493289)

一个DB可以有不止一个listener, 一个listener上可以有多个service, 一个listener可以有多个DB注册;

listener.ora、 tnsnames.ora和sqlnet.ora这3个文件是关系oracle网络配置的3个主要文件，其中listener.ora是和数据库服务器端相关，而tnsnames.ora和sqlnet.ora这2个文件不仅仅关系到服务器端，主要的还是和客户端关系紧密。

1. sqlnet.ora(客户及服务器端) --作用类似于linux或者其他unix的nsswitch.conf文件，通过这个文件来决定怎么样找一个连接中出现的连接字符串;

2. Tnsnames.ora(客户及服务器端) --这个文件类似于unix 的hosts文件，提供的tnsname到主机名或者ip的对应，只有当sqlnet.ora中类似 NAMES.DIRECTORY_PATH= (TNSNAMES) 这样，也就是客户端解析连接字符串的顺序中有TNSNAMES是，才会尝试使用这个文件。

3. listener.ora(服务器端) --listener监听器进程的配置文件。接受远程对数据库的接入申请并转交给oracle的服务器进程。所以如果不是使用的远程的连接，listener进程就不是必需的，同样的如果关闭listener进程并不会影响已经存在的数据库连接。

常用工具: dbca, netca, netmgr, lsnrctl, svrctl, tnsping, sqlplus
lsnrctl  status查看服务器端listener进程的状态
tnsping 查看客户端sqlnet.ora和tnsname.ora文件的配置正确与否，及对应的服务器的listener进程的状态。
SQL>;show sga 查看instance是否已经启动
SQL>; select open_mode from v$database; 查看数据库是打开还是mount状态。

listener.ora、 tnsnames.ora和sqlnet.ora默认放在$ORACLE_HOME/network/admin/；如果放在其它位置，需要设置环境变量TNS_ADMIN。
