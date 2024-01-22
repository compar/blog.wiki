# docker安装pgAdmin4
```sh
docker pull dpage/pgadmin4
```

# 运行pgAdmin4
```sh
docker run -p 8432:80 \
        -e "PGADMIN_DEFAULT_EMAIL=xxxx@qq.com" \
        -e "PGADMIN_DEFAULT_PASSWORD=yyyy" \
        -v /home/xxx/docker/pgadmin/data:/var/lib/pgadmin \
        -v /home/xxx/docker/pgadmin/logs:/var/log/pgadmin \
        --name pgadmin4 \
        -d dpage/pgadmin4
```
挂载的目录  pgadmin 需要先创建文件夹,并授权

```sh
mkdir pgadmin
mkdir pgadmin/{data,logs}
sudo chown -R 5050:5050 pgadmin
```
为啥是 5050:5050用户/组, 还没研究

其中 -p 前面是映射出来的端口， 后面是容器内访问端口;
PGADMIN_DEFAULT_EMAIL 是访问的用户名
PGADMIN_DEFAULT_PASSWORD 是密码
-d 是给出运行的id

# 连接宿主机的postgres
用127.0.0.1无法链接

```sh
docker inspect pgadmin4 |grep Gateway
```

获得docker网卡地址，比如我是172.17.0.1
然后链接   172.17.0.1:5432才能链接上数据库。
postgres数据库启动要记得开放对应的ip和访问信任

# 输错密码帐号被锁怎么办

pgAdmin4本身用的是 sqlite数据库， 装好sqlite， 打开pgAdmin4的数据库,修改USER表解除锁定
```
cd  /home/xxx/docker/pgadmin/data
sqlite3 pgadmin4.db "UPDATE USER SET LOCKED = false, LOGIN_ATTEMPTS = 0 WHERE USERNAME = 'user.name@domain.com';" ".exit"
```