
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
### 按条件读取与存储
```shell
sql="
    set mapreduce.job.queuename=ad;
    set hive.auto.convert.join=false;
    set hive.exec.mode.local.auto=false;
    set hive.map.aggr=true;
    set hive.groupby.skewindata=true; 
    set mapred.reduce.tasks=100;
    insert overwrite directory 'bos://zyb-offline/user/ad_algo/dw/ad_bap_ps/tmp'
    
    select clk,ord,ctr,cvr 
    from ad_algo_new.zyb_ad_imp_action_daily where dt=20190807 and split(rank_info,'\\;')[0]='tf_cvr2_wnd' and clk=1
"
hive -e "${sql}"
```
`insert overwrite directory`为写入的hdfs地址。写入的内容为`clk,ord,ctr,cvr`四列  
`split(rank_info,'\\;')[0]='tf_cvr2_wnd'`表示以`;`对rank_info进行分割。注意要先加`\\`  
```shell
hadoop fs -cat "bos://zyb-offline/user/ad_algo/dw/ad_bap_ps/tmp/*" > ${output_file}
```
