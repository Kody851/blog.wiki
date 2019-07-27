## 列表
```scala
val a = List(0,1,2)
```
* ### 列表的长度
```scala
a.length
```
* ### 可变列表
```scala
import scala.collection.mutable.ListBuffer
val b = ListBuffer(1,2) //执行后续更改操作
b.toList //再变回List
```
* ### 列表内元素之和
```scala
a.sum
