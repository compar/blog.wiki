* 快速启动一个集群 ，同一份安装如果想启动多个实例，那么端口和存储数据的目录要不一样
bin/elasticSearch 
bin/elasticSearch -Ehttp.port=8200 -Epath.data=node2
bin/elasticSearch -Ehttp.port=7200 -Epath.data=node3
