谷歌2016 [Wide & Deep Learning for Recommender Systems](https://arxiv.org/pdf/1606.07792.pdf)  
# 1、背景

本文提出Wide & Deep模型，旨在使得训练得到的模型能够同时获得记忆（memorization）和泛化（generalization）能力：

```
记忆（memorization）即从历史数据中发现item或者特征之间的相关性。
泛化（generalization）即相关性的传递，发现在历史数据中很少或者没有出现的新的特征组合。

在推荐系统中，记忆体现的准确性，而泛化体现的是新颖性。
```

在本文中，利用Wide & Deep模型，使得训练出来的模型能够同时拥有上述的两种特性。

# 2、Wide & Deep模型

## 2.1、Wide & Deep模型结构

Wide & Deep模型的结构如下图所示：

![img](https://upload-images.jianshu.io/upload_images/1500965-e5896703dd49b541.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)

在Wide & Deep模型中包括两个部分，分别为Wide部分和Deep部分，Wide部分如上图中的左图所示，Deep部分如上图中的右图所示。

### 2.2、Wide模型

Wide模型如上图中的左侧的图所示，实际上，Wide模型就是一个广义线性模型：
$$
y=w^Tx+b
$$
其中，特征

$$
x=[x_1,x_2,...,x_d]
$$
是一个*d*维的向量，
$$
w=[w_1,w_2,...,w_d]
$$
为模型的参数。最终在*y*的基础上增加Sigmoid函数作为最终的输出。  
wide部分就是LR，LR的输入特征包括了原始特征和交叉特征；
 交叉特征的定义：

![img](https://upload-images.jianshu.io/upload_images/1500965-d30ec9dbe4829fbe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/586)
## 2.3、Deep模型

Deep模型如上图中的右侧的图所示，实际上，Deep模型是一个前馈神经网络。深度神经网络模型通常需要的输入是连续的稠密特征，对于稀疏，高维的类别特征，通常首先将其转换为低维的向量，这个过程也成为embedding。


在训练的时候，首先随机初始化embedding向量，并在模型的训练过程中逐渐修改该向量的值，即将向量作为参数参与模型的训练。


隐含层的计算方法为：a^(l+1)^=f(W^(l)^a^(l)^+b^(l)^)。其中，f称为激活函数，如ReLU。

### 2.4、Wide & Deep模型的联合训练（joint training）

联合训练是指同时训练Wide模型和Deep模型，并将两个模型的结果的加权和作为最终的预测结果：

![img](https://upload-images.jianshu.io/upload_images/1500965-fb5866cf220fe233.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)

训练的方法：

- Wide模型：FTRL

- Deep模型：AdaGrad

  ![img](https://upload-images.jianshu.io/upload_images/1500965-13fa11d119bb20b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)

**总之，Wide&Deep是带交叉特征的LR与带Embedding的DNN联合训练的模型，以期望权衡两者的“记忆”与“泛化”能力。**  

参考资料：  
[简单易学的深度学习算法——Wide & Deep Learning](https://blog.csdn.net/google19890102/article/details/78171283)  
[Wide & Deep](https://www.jianshu.com/p/dbaf2d9d8c94)  
[《Wide & Deep Learning for Recommender Systems》论文笔记](https://blog.csdn.net/guozhenqiang19921021/article/details/80871641)