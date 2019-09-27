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
## 切片
从第3到末尾的slice
```scala
items.slice(3,items.length).mkString("\t")
```
### break语句
```scala
import scala.util.control._
... ...
val loop = new Breaks;
      loop.breakable {
         for( a <- numList){
            println( "Value of a: " + a );
            if( a == 4 ){
               loop.break;
            }
         }
      }
```