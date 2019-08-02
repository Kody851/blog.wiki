
服务器上 键`hive` 进入  
### 展示hive表ad_algo_new.zyb_ad_imp_action_daily的内容，限制dt=20190728且ord=1的2行数据：
```shell
select * from ad_algo_new.zyb_ad_imp_action_daily where dt=20190728 and ord=1 limit 2
```
### 搜索列名为“ord”的内容：
```shell
select ord from ad_algo_new.zyb_ad_imp_action_daily where dt=20190728 limit 2
```
[hive 表的常用操作](https://blog.51cto.com/flyfish225/2097253)
### 统计满足条件的数据行数
```shell
select count(*) from ad_algo_new.zyb_ad_imp_action_daily where dt=20190728 and clk=1 or dt=20190730 and clk=1;
```