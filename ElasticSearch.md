## 安装部署
* 快速启动一个集群 ，同一份安装如果想启动多个实例，那么端口和存储数据的目录要不一样,可以通过命令行修改参数

   `bin/elasticSearch`

   `bin/elasticSearch -Ehttp.port=8200 -Epath.data=node2`

   `bin/elasticSearch -Ehttp.port=7200 -Epath.data=node3`
* 集群查看
http://127.0.0.1:8200/_cluster/stats
* 判断是否在一个集群
http://127.0.0.1:8200/_cat/nodes
* 带上 ?v 可以显示字段说明
http://127.0.0.1:8200/_cat/nodes?v
