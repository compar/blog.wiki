#  背景
我装的是 WSL2  , 更新到最新
```
WSL 版本： 2.0.14.0
内核版本： 5.15.133.1-1
WSLg 版本： 1.0.59
MSRDC 版本： 1.2.4677
Direct3D 版本： 1.611.1-81528511
DXCore 版本： 10.0.25131.1002-220531-1700.rs-onecore-base2-hyp
Windows 版本： 10.0.22631.3085
```

系统是从Microsoft  Store里下载的 ArchLinux


# 有些GUI程序无法在windows中直接打开

原因：   /tmp/.X11-unix 挂载错误， 没有链接到  /mnt/wslg/.X11-unix， 导致无法打开窗口
办法： 通过在 /etc/tmpfiles.d/ 创建一个配置文件，名字可以叫"wslg.conf"来修正这个链接。
       手工改的话， 因为 /tmp是内存，下次启动就恢复回去了

```
#  This file is part of the debianisation of systemd.
#
#  systemd is free software; you can redistribute it and/or modify it
#  under the terms of the GNU General Public License as published by
#  the Free Software Foundation; either version 2 of the License, or
#  (at your option) any later version.

# See tmpfiles.d(5) for details

# Type Path           Mode UID  GID  Age Argument
L+     /tmp/.X11-unix -    -    -    -   /mnt/wslg/.X11-unix

```

  [原文](https://github.com/microsoft/wslg/issues/43#issuecomment-826039096)


#  WSL2安装docker
## 宿主机无法访问docker运行的服务，例如nginx
原因： wsl2开启了网络镜像  .wslconfig
```ini
[experimental]
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=true
```
而 docker内部使用iptables转发端口， 禁用就好
/etc/docker/daemon.json
```json
{
    "iptables": false
}
```
最后，重启一下docker ,重新创建容器（不知道要不要）