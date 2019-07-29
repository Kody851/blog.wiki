### 杀掉spark进程：
先kill -9 脚本  
再从http://data-hadoop-112-15.bjrs.zybang.com:8088/cluster/scheduler?openQueues=Queue:%20platform#Queue:%20platform#Queue:%20platform#Queue:%20platform  
查看进程号：application_1562328477718_193995
`yarn application -kill application_1562328477718_193995`
## RDD
### reduceByKey
对于a的形式（key,value）,value为数字时：
`reduceByKey((x,y) => x+y)  或reduceByKey(_+_)`  
value为List:
`reduceByKey((x, y) => x++y)`  
value为Set:
`reduceByKey(_|_) //或`  
[reduceByKey应用举例](https://www.jianshu.com/p/af175e66ce99)
