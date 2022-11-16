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


# 自动启动
增加 /etc/systemd/system/postgresql.service ，内容如下
```
`[Unit]`

`# 简短描述`
`Description=postgresql.service`
```
`# 在network.target服务之后运行，这里可以不要`
`#After=network.target`

`[Service]`

`Type=forking`

`# 服务的类型，常用的有 simple（默认类型） 和 forking。默认的 simple 类型可以适应于绝大多数的场景，因此一般可以忽略这个参数的配置。而如果`

`#服务程序启动后会通过 fork 系统调用创建子进程，然后关闭应用程序本身进程的情况，则应该将 Type 的值设置为 forking，否则 systemd 将不会跟踪>子进程的行为，而认为服务已经退出。 系统调用pg后会创建子进程，然后关闭本身进程，所以这里选择forKing进行子进程跟踪`

`#运行程序的用户和群组`

`User=postgres`

`Group=postgres`

`# 工作目录`

`WorkingDirectory=/var/lib/postgres`

`# 启动命令`

`ExecStart=/usr/bin/pg_ctl start -D /var/lib/postgres/data`

`# 重新加载`

`ExecReload=/usr/bin/pg_ctl restart -D /var/lib/postgres/data`

`# 停止程序`

`ExecStop=/usr/bin/pg_ctl stop -D /var/lib/postgres/data`

`# 是否给服务分配独立的临时空间，需要`

`PrivateTmp=true`

`[Install]`

`#WantedBy=multi-user.target`

`#和前面的 Wants 作用相似，只是后面列出的不是服务所依赖的模块，而是依赖当前服务的模块。`


然后就可以使用systemctl来管理

`systemctl start postgresql.service`
