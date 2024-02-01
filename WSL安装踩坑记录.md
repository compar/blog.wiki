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