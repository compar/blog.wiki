### 安装
使用manjaro的软件仓库直接安装了postgreSQL和  pgAdmin4

### 启动

* 首先需要一个数据目录， 用root创建pg的存储目录。 

``
   sudo mkdir /usr/local/pgsql                   
   sudo chown postgres /usr/local/pgsql  
``

* 初始化数据库

    使用 postgres账户去执行
``
   initdb -D /usr/local/pgsql/data 
``

* 启动命令

``
    pg_ctl start -D /usr/local/pgsql/data    
`` 