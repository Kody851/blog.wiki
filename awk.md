### 统计行数
```shell
awk 'END{print NR}'
```
统计个数
```shell
awk '{count++} END { print count}'
```
限制行数
```shell
awk 'NR < 101{print NR,$0}' file
```
END使得在最后操作，否则每行都会输出。
```shell
cat a.txt |awk -F ',' '{if($2<100)count++}END{print count}'
```
### 列出某列满足条件的部分
```shell
cat weight | awk -F '\t' '{if($2<1) print $1,$2}'
```
以`'\t'`分割出列，打印出第2列<1的第1列和第2列
* length($1)表示第一列字符串的长度
```shell
awk -F '\t' '{if(length($1)<16)print $1,$2}'
```
### sort排序
```shell
cat weight | sort -k2 -g | awk -F '\t' '{if($2<1) print $1,$2}'
```
对打印的内容排序，按第二列`-k2`的数值`-g`排序,从小到大； 若需倒序：`sort -k2 -g -r`
### grep
```shell
cat weight | grep "abc" | awk -F '\t' '{print $1}'
```
搜寻含有"abc"的行，输出这些行的第一列。
# 小数运算
```shell
a=0.123
b=0.456
c=`awk -v x=$a -v y=$b 'BEGIN{printf "%.7f\n",x*y}'`
echo $c
#0.0560880
```