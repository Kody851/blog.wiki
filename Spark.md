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
### collectAsMap()
```scala
scala> val data = sc.parallelize(List((1, "www"), (1, "iteblog"), (1, "com"), 
　　　　(2, "bbs"), (2, "iteblog"), (2, "com"), (3, "good")))
data: org.apache.spark.rdd.RDD[(Int, String)] =
　　　　ParallelCollectionRDD[26] at parallelize at <console>:12
 
scala> data.collectAsMap
res28: scala.collection.Map[Int,String] = Map(2 -> com, 1 -> com, 3 -> good)
```
如果RDD中同一个Key中存在多个Value，那么后面的Value将会把前面的Value覆盖，最终得到的结果就是Key唯一，而且对应一个Value。