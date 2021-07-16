# 安装远程桌面

先安装xrdp  ,  xorgxrdp
可能要重启
启动服务systemctl start xrdp

windows下用mstsc远程链接， 登录后发现无法启动桌面，一直是绿屏。
这是因为没有权限启动X Server， 需要配置一下

添加
 allowed_users=anybody 
到文件 /etc/X11/Xwrapper.config 
允许任何用户启动 X

然后重启 systemctl restart xrdp
就可以了