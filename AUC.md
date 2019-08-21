## [AUC的计算方法](https://blog.csdn.net/qq_22238533/article/details/78666436)  

## [AUC计算方法总结](https://blog.csdn.net/pzy20062141/article/details/48711355)  

计算AUC时，推荐2个方法。

方法一：

在有M个正样本,N个负样本的数据集里。一共有M*N对样本（一对样本即，一个正样本与一个负样本）。统计这M*N对样本里，正样本的预测概率大于负样本的预测概率的个数。

![img](https://img-blog.csdn.net/20171129170159366)，其中，![img](https://img-blog.csdn.net/20171129170442743)  

方法二：  
![img](https://img-blog.csdn.net/20171129172101196)



这个公式看起来有点吓人，首先解释一下每一个符号的意思：

公式的含义见：[公式解释](http://blog.csdn.net/pzy20062141/article/details/48711355)



![img](https://img-blog.csdn.net/20171129172304986)，代表第i条样本的序号。（概率得分从小到大排，排在第rank个位置）

![img](https://img-blog.csdn.net/20171129172437080)分别是正样本的个数和负样本的个数

![img](https://img-blog.csdn.net/20171129172536996)只把正样本的序号加起来。