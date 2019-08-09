谷歌2016 [Wide & Deep Learning for Recommender Systems](https://arxiv.org/pdf/1606.07792.pdf)  
# 1、背景

本文提出Wide & Deep模型，旨在使得训练得到的模型能够同时获得记忆（memorization）和泛化（generalization）能力：


**记忆（memorization）**即从历史数据中发现item或者特征之间的相关性。
**泛化（generalization）**即相关性的传递，发现在历史数据中很少或者没有出现的新的特征组合。

在推荐系统中，记忆体现的准确性，而泛化体现的是新颖性。


在本文中，利用Wide & Deep模型，使得训练出来的模型能够同时拥有上述的两种特性。

# 2、Wide & Deep模型

## 2.1、Wide & Deep模型结构

Wide & Deep模型的结构如下图所示：

![img](https://upload-images.jianshu.io/upload_images/1500965-e5896703dd49b541.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)

在Wide & Deep模型中包括两个部分，分别为Wide部分和Deep部分，Wide部分如上图中的左图所示，Deep部分如上图中的右图所示。

### 2.2、Wide模型

Wide模型如上图中的左侧的图所示，实际上，Wide模型就是一个广义线性模型：

Wide模型如上图中的左侧的图所示，实际上，Wide模型就是一个广义线性模型：
$$
y=w^Tx+b
$$
### 2.4、Wide & Deep模型的联合训练（joint training）

联合训练是指同时训练Wide模型和Deep模型，并将两个模型的结果的加权和作为最终的预测结果：
$$
P(Y=1∣x)=σ(wTwide[x,ϕ(x)]+wTdeepa(lf)+b)
$$
![1565339736748](C:\Users\Administrator\AppData\Roaming\Typora\typora-user-images\1565339736748.png)

训练的方法：

- Wide模型：FTRL
- Deep模型：AdaGrad
