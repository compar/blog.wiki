### 用公司的代理下载经常断的问题。

修改/etc/pacman.conf， mirror设置为公司代理后，下载大一点的包经常断。
以前没有办法，只能删除 /var/cache/pacman/pkg/*.part, 然后重新下。

查了一下百度， 发现有一个断点续传功能的软件可以用

1、安装 aria2

pacman -S aria2

2、修改vim /etc/pacman.conf 文件，添加如下参数：
XferCommand = /usr/bin/aria2c -s 2 %u

注：这个就是调用aria2c来下载文件，-s就是设置有多少链接，设置为1-5之间，%u就是url，就是下载地址。
公司服务器不要设置太多链接，我用了2个