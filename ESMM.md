阿里论文: [Entire Space Multi-Task Model: An Effective Approach forEstimating Post-Click Conversion Rate](https://arxiv.org/pdf/1804.07931.pdf)
对于cvr预测建模时遇到的两个主要问题给出了相应的解决方案。两个问题分别是：

- sample selection bias（SSB）

​      传统的cvr模型训练的时候用的是被点击的曝光数据（clicked  impressions），而预测的时候却是针对曝光的数据，训练使用的数据只是预测数据的一部分，如图1。这种数据分布不一致会影响模型的泛化能力。

![img](https://pic4.zhimg.com/80/v2-ca1dd27a4d26be707673bb3d6d220b67_hd.jpg)

参考资料：[Entire Space Multi-Task Model解读](https://zhuanlan.zhihu.com/p/54173091)  
[精读&解析 Entire Space Multi-Task Model（ESMM） 阿里2018年CVR预测](https://blog.csdn.net/sinat_15443203/article/details/83713802)