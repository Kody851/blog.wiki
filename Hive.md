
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
## show tables
展示有哪些表
```shell
hive -e "show tables"
```
## desc
```shell
hive -e "desc zyb_ad_imp_imp"
```
显示字段信息：
```
logtype                 string                  日志类型                
pvid                    string                  曝光id                
cuid                    string                  设备id                
ip                      string                  用户ip                
t                       bigint                  时间戳                 
ext                     map<string,string>      扩展字段  
```
查看扩展字段
```shell
hive -e "select ext from zyb_ad_imp_imp where dt=20190826 limit 2"
```
```
{"mobile_conn":"1011050001","yike_week_month":"2,2","user_province":"102107220000","app_version":"11.14.6","req_skuid":"0","creative_id":"6347","adpos_excluded_advertiser":"1453,1452","pvid":"32c2bf64-5fe5-40eb-a81b-0852f991f9c2","kpotid_is_matched":"0","mobile_os":"1011040001","alg_model":"tf_thompson_model","jump_link_ori":"","adpos_included_category":"","is_test":"0","adpos_platform":"1011020003","creative_campaign_id":"16","imp_handle_time":"8914","ctr":"0.0129559","user_adx_id":"a852866c38f63cd0669a618f29e9fd0029e01070","user_ip":"36.48.113.123","audience":"","landing_page_ori":"https://www.zuoyebang.com/static/hy/yike-sell-app-vue/mix-detail.html?spuId=6fdc18001a14a142ef9846756de62d99&skuId=6dbbe43dcc3bc3658b31af16cf25b63b&ZybHideTitle=1&hideNativeTitleBar=1&fillHomeIndicator=0&ZybBlockimage=1&openWKWebView=1&isShare=1&appid=homework&lastfrom=out_yike_coursedetail_share&sharePath=4&lastfrom=pttfjs&flowPond={\"psid\":\"__PSID__\",\"crtvid\":\"__CRTVID__\",\"cuid\":\"__CUID__\",\"pvid\":\"__PVID__\"}","creative_version":"9720","creative_max_price":"100","adpos_min_price":"0","version":"1.0.0","req_time":"2019-08-26 00:09:10","creative_element_type":"3","user_id":"a852866c38f63cd0669a618f29e9fd0029e01070","grade":"105115010","jump_link":"","floor_price":"1","creative_unit_id":"1563","role":"1051130001","user_agent_os":"1001009999","adpos_excluded_category":"","log_type":"1","req_course_subject":"4","creative_type":"1003","mobile_device_brand":"1011030001","adx_id":"100","rank_info":"tf_cvr2_wnd;score:0|0|0.0129558928(tf_thompson_model: 0|0|0.0129558928*1.000000);fix:0|0|0.0042175138(tf_cvr2_wnd_model: 0|0|0.0042175138*1.000000)","behavior":"","cvr":"0.00421751","rtb_random_rank":"0","req_course_id":"355cb5755fa6eca0ea8611e8398e4e98","req_course_grade":"50","mobile_device_model":"","creative_advertiser_id":"1395","course_id":"2076430","mobile_os_version":"11.2.2","CONTENT_NUMBER":"19","server_path":"192.168.144.117-192.168.144.93-192.168.144.117","sex":"1051120002","mobile_network":"1011069999","landing_page":"https://www.zuoyebang.com/static/hy/yike-sell-app-vue/mix-detail.html?spuId=6fdc18001a14a142ef9846756de62d99&skuId=6dbbe43dcc3bc3658b31af16cf25b63b&ZybHideTitle=1&hideNativeTitleBar=1&fillHomeIndicator=0&ZybBlockimage=1&openWKWebView=1&isShare=1&appid=homework&lastfrom=out_yike_coursedetail_share&sharePath=4&lastfrom=pttfjs&flowPond={\"psid\":\"278\",\"crtvid\":\"6347\",\"cuid\":\"a852866c38f63cd0669a618f29e9fd0029e01070\",\"pvid\":\"32c2bf64-5fe5-40eb-a81b-0852f991f9c2\"}","user_city":"102107220100","rtb_handle_time":"8296","app_vc":"292","filter":"0","adpos_templates":"10041,10042,10048,10049,10064,10065,10066,10067,10070,10071,10072,10073,10074,10094,10091,10092,10093,10120,10121","creative_agent_id":"0","adpos_included_advertiser":"","rtb_request_status":"200","creative_template":"10092","adpos_id":"278","user_agent_browser":"1001019999","creative_cost_mode":"1","adpos_is_bidding":"1","req_course_knowledge":"b9ed9e5be7ba9a437bbe3db6ce14f3d6,aaa5ee4a494cb070c9eb94782770848f"}
```
其中`"CONTENT_NUMBER":"19"`表示候选素材个数。
