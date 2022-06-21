### 安装
使用manjaro的软件仓库直接安装了postgreSQL和  pgAdmin4

### 启动

* 首先登录为postgres用户

`` 
sudo -u postgres -i
`` 

* 初始化数据库，  使用 postgres账户去执行

``
  initdb --locale $LANG -E UTF8 -D '/var/lib/postgres/data/'

``

* 启动命令

``
  pg_ctl -D /var/lib/postgres/data/ -l /var/lib/postgres/pglog.log start
  
`` 
* 这里出错了， 说  /run/postgresql 没权限，  修改/postgresql.conf 

`` 
nano /var/lib/postgres/data/postgresql.conf 


把这行注解去掉，unix_socket_directories = '/run/postgresql'   改成/tmp   
unix_socket_directories = '/tmp'  
`` 


* 再次启动，应该可以了。

另外，经过研究，可能是因为/run目录在不同发行包的磁盘不一样，我的系统这是一个内存虚拟盘，所以应编辑文件

`` 
/etc/tmpfiles.d/postgresql.conf
`` 

添加一行，这样重启的时候会自动建立目录

`` 
d /run/postgres 777 postgres postgres
`` 

### 连接

* 启动pgAdmin，连接数据库，没问题

* 本机好像没问题， 但是远程就连接不了了

修改  /usr/local/pgsql/data   目录中的 postgresql.conf

``
listen_adresses =' 127.0.0.1' 改成 listen_adresses =' *'
``

* 还没完

修改  /usr/local/pgsql/data   目录中的 pg_hba.conf
最后加一行，  MOTHOD列的值trust是copy上面行的。

``
host  all  all 0.0.0.0/0  trust
``

这样就可以被其他机器访问了。

### 建表执行SQL

* pg的数据库表名字段名是大小写敏感的，  建表要用小写
* 和oracle的习惯不同，  关键字如 SELECT, FROM使用大写，  表名，字段名用小写


