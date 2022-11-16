# docker安装pgAdmin4
```docker pull dpage/pgadmin4```

# 运行pgAdmin4
```docker run -p 8432:80 \
        -e "PGADMIN_DEFAULT_EMAIL=xxxx@qq.com" \
        -e "PGADMIN_DEFAULT_PASSWORD=yyyy" \
        -d dpage/pgadmin4```
其中 -p 前面是映射出来的端口， 后面是容器内访问端口;
PGADMIN_DEFAULT_EMAIL 是访问的用户名
PGADMIN_DEFAULT_PASSWORD 是密码
-d 是给出运行的id

# 链接宿主机的postgres
用127.0.0.1无法链接
```docker inspect 8a1c425e43d3 |grep Gateway```
获得docker网卡地址，比如我是172.17.0.1
然后链接   172.17.0.1:5432才能链接上数据库。
postgres数据库启动要记得开放对应的ip和访问信任