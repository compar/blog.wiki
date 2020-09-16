### 安装
使用manjaro的软件仓库直接安装了postgreSQL和  pgAdmin4

### 启动

* 首先需要一个数据目录， 用root创建pg的存储目录。 

`` 
sudo mkdir /usr/local/pgsql
`` 

* 初始化数据库，  使用 postgres账户去执行

``
   initdb -D /usr/local/pgsql/data 
``

* 启动命令， 使用 postgres账户去执行

``
    pg_ctl start -D /usr/local/pgsql/data    
`` 
* 这里出错了， 说  /run/postgresql 没权限，  好吧，这个目录是root的， 不懂咋回事，反正去创建一个目录改改权限吧

`` 
sudo mkdir /run/postgresql
`` 

`` 
sudo chown postgre:postgre /run/postgresql
`` 

* 再次启动，应该可以了。

经过研究，可能是因为/run目录在不同发行包的磁盘不一样，我的系统这是一个内存虚拟盘，所以应编辑文件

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


