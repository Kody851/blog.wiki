阿里论文: [Entire Space Multi-Task Model: An Effective Approach forEstimating Post-Click Conversion Rate](https://arxiv.org/pdf/1804.07931.pdf)  
## 1、cvr预测建模时面临两个主要问题：  

### - sample selection bias（SSB）
​      传统的cvr模型训练的时候用的是被点击的曝光数据（clicked  impressions），而预测的时候却是针对曝光的数据，训练使用的数据只是预测数据的一部分，如图1。这种数据分布不一致会影响模型的泛化能力。
![img](https://pic4.zhimg.com/80/v2-ca1dd27a4d26be707673bb3d6d220b67_hd.jpg)
### - data sparsity (DS)

​       相对于ctr用的数据，cvr则显的更少，也即购买的商品占曝光的，甚至点击的商品占曝光的比例都很小，这就导致cvr模型拟合的效果可能达不到预期，热门的先不说，中部尾部的肯定不行了。
## 2、问题的解决
### （1）SSB问题
​       首先我们假设观察到的数据形式是这样的： ![[公式]](https://www.zhihu.com/equation?tex=%5Cmathcal+%7B+S+%7D+%3D+%5Cleft.+%5Cleft%5C%7B+%5Cleft%28+%5Cboldsymbol+%7B+x+%7D+_+%7B+i+%7D+%2C+y+_+%7B+i+%7D+%5Crightarrow+z+_+%7B+i+%7D+%5Cright%29+%5Cright%5C%7D+%5Cright%7C+_+%7B+i+%3D+1+%7D+%5E+%7B+N+%7D) ， ![[公式]](https://www.zhihu.com/equation?tex=x) 代表商品曝光时的特征向量，比如用户的，商品的等等，通常用multi-field高维特征表示， ![[公式]](https://www.zhihu.com/equation?tex=y) 代表点击的label， ![[公式]](https://www.zhihu.com/equation?tex=z) 代表购买的label， ![[公式]](https://www.zhihu.com/equation?tex=z) 的发生都是伴随着 ![[公式]](https://www.zhihu.com/equation?tex=y) 的发生的。CVR的概率可以表示成 ![[公式]](https://www.zhihu.com/equation?tex=pCVR%3D+p%28z+%3D+1%7Cy+%3D+1%2C+x%29) ，CTR则可以表示成 ![[公式]](https://www.zhihu.com/equation?tex=p+C+T+R+%3D+p+%28+y+%3D+1+%7C+x+%29) 。最后我们再定义一个概念![[公式]](https://www.zhihu.com/equation?tex=p+C+T+C+V+R) ，表示在 ![[公式]](https://www.zhihu.com/equation?tex=x) 的情况下， ![[公式]](https://www.zhihu.com/equation?tex=y) ， ![[公式]](https://www.zhihu.com/equation?tex=z) 同时发生的概率。也可以表示成：

![[公式]](https://www.zhihu.com/equation?tex=%5Cunderbrace+%7B+p+%28+y+%3D+1+%2C+z+%3D+1+%7C+x+%29+%7D+_+%7B+p+C+T+C+V+R+%7D+%3D+%5Cunderbrace+%7B+p+%28+y+%3D+1+%7C+x+%29+%7D+_+%7B+p+C+T+R+%7D+%5Ctimes+%5Cunderbrace+%7B+p+%28+z+%3D+1+%7C+y+%3D+1+%2C+x+%29+%7D+_+%7B+p+C+V+R+%7D)                                                                （1）

针对SSB问题，ESMM建模是建立在整个曝光数据之上的，CVR可以转换成：

![[公式]](https://www.zhihu.com/equation?tex=p+%28+z+%3D+1+%7C+y+%3D+1+%2C+x+%29+%3D+%5Cfrac+%7B+p+%28+y+%3D+1+%2C+z+%3D+1+%7C+x+%29+%7D+%7B+p+%28+y+%3D+1+%7C+x+%29+%7D)                                                                                    （2）

由于 ![[公式]](https://www.zhihu.com/equation?tex=pCTR) 和 ![[公式]](https://www.zhihu.com/equation?tex=pCTCVR) 都是在整个曝光数据上建模的，这样我们可以通过计算 ![[公式]](https://www.zhihu.com/equation?tex=pCTR) , ![[公式]](https://www.zhihu.com/equation?tex=pCTCVR)得到 ![[公式]](https://www.zhihu.com/equation?tex=pCVR) ,也就是说 ![[公式]](https://www.zhihu.com/equation?tex=pCVR) 是在整个曝光数据上建模了，这样就解决了SSB问题。但是公式（2）有一个问题：实际应用中 ![[公式]](https://www.zhihu.com/equation?tex=pCTR) 的值可能会很小，除以该值的话可能导致数值上的不稳定（可能大于1）。ESMM为了避免这种情况使用了乘法的形式。在ESMM中， ![[公式]](https://www.zhihu.com/equation?tex=pCVR) 只是一个受公式（1）约束的中间变量， ![[公式]](https://www.zhihu.com/equation?tex=pCTR+) 和 ![[公式]](https://www.zhihu.com/equation?tex=pCTCVR) 才是ESMM在整个曝光数据空间上预测的主要因子。下面就是乘法形式的multi-task loss：

![[公式]](https://www.zhihu.com/equation?tex=L+%5Cleft%28+%5Ctheta+_+%7B+c+v+r+%7D+%2C+%5Ctheta+_+%7B+c+t+r+%7D+%5Cright%29+%3D+%5Csum+_+%7B+i+%3D+1+%7D+%5E+%7B+N+%7D+l+%5Cleft%28+y+_+%7B+i+%7D+%2C+f+%5Cleft%28+%5Cboldsymbol+%7B+x+%7D+_+%7B+i+%7D+%3B+%5Ctheta+_+%7B+c+t+r+%7D+%5Cright%29+%5Cright%29%2B+%5Csum+_+%7B+i+%3D+1+%7D+%5E+%7B+N+%7D+l+%5Cleft%28+y+_+%7B+i+%7D+%5C%26+z+_+%7B+i+%7D+%2C+f+%5Cleft%28+x+_+%7B+i+%7D+%3B+%5Ctheta+_+%7B+c+t+r+%7D+%5Cright%29+%5Ctimes+f+%5Cleft%28+x+_+%7B+i+%7D+%3B+%5Ctheta+_+%7B+c+v+r+%7D+%5Cright%29+%5Cright%29)                       （3）

![[公式]](https://www.zhihu.com/equation?tex=%5Ctheta+_+%7B+c+v+r+%7D) 和 ![[公式]](https://www.zhihu.com/equation?tex=%5Ctheta+_+%7B+c+t+r+%7D) 是CVR、CTR的网络参数， ![[公式]](https://www.zhihu.com/equation?tex=l) 是交叉熵损失函数， ![[公式]](https://www.zhihu.com/equation?tex=y) 是点击的label， ![[公式]](https://www.zhihu.com/equation?tex=z) 是购买的label， ![[公式]](https://www.zhihu.com/equation?tex=y%5C%26z) 就是点击购买同时发生的label， ![[公式]](https://www.zhihu.com/equation?tex=f) 是base model，它输出CTR，CVR的预测概率，输出范围在[0,1]（由激活函数限定）。这里用到了两个loss，一个是CTR loss，还有一个是CTCVR loss。这里我们说下CTCVR loss： 根据公式（1）![[公式]](https://www.zhihu.com/equation?tex=pCTCVR) 是 ![[公式]](https://www.zhihu.com/equation?tex=pCVR) 乘以 ![[公式]](https://www.zhihu.com/equation?tex=pCTR) 得到的，数值也就能控制在[0,1]。如果我们将CTCVR loss直接替换成CVR loss，根据公式（2）CVR loss就可能导致之前提起的数值不稳定问题了。

**训练时，优化的是pCTR和pCTCVR，而pCVR作为loss中的一个因子被隐含的优化，它的label并不参与监督。**

​      下面我们来看看ESMM的网络架构图：

![img](https://pic2.zhimg.com/80/v2-79e5b08db3584058177b9377893d5179_hd.jpg)

这是一个典型的multi-task架构的neural network，左边和右边用的是相同的base model。左边是主任务 ![[公式]](https://www.zhihu.com/equation?tex=pCVR) ，右边是两个辅助任务， ![[公式]](https://www.zhihu.com/equation?tex=pCTR) 和 ![[公式]](https://www.zhihu.com/equation?tex=pCTCVR) 。我们从下往上来看：

### （2）DS问题
### - Embedding  Layer

​        如上图，对于input的构造，CVR和CTR都使用了user跟item的feature，这些features是高纬度的，比如构造user id  feature时用的one-hot,用户量大的话维度也很大的。这种情况一般都是利用embedding把高维特征映射到低维特征上。其实CVR  task和CTR task可以共享这个embedding table，这种共享机制就可以让CVR  task在未点击的曝光的数据上进行学习了，这样也缓解了DS问题。

**这样一来，似乎pCVR也是在全空间建模的，这样似乎不满足公式（1）的条件概率定义了？？？**  
**可以这样理解：我们在全空间训练了pCTR和pCTCVR，那么中间变量从概率上就是pCVR，至于它是怎么训练出来的就不关注了。**
***


### 模型其他
### - Field-wise Pooling Layer 

​       user 域是有多种特征的，比如年龄，收入等等，这样就需要多个embedding  table，item也是如此。在user域中，根据input得到多个等长的embedding（假设user field、item  field的embedding长度为都为n），然后做element-wise  +操作，就是对应维度相加得到一个长度为n的embedding，item域也做同样操作，这样最终就得到了两个长度为n的embedding了。最后再concatenate操作把两个embedding做拼接，得到一个  n+n=2n的embedding。

### - MultiLayer Perception

​       这一层把上一层的输出作为input，然后经过多层感知机后通过sigmoid或者soft-max得到CVR、CTR的概率。最后就是构造loss，前面已经讲过了。论文中提到base  model也可以替换成其他的model，比如dien、youtube ranking network、Wide&Deep等等。

参考资料：
[Entire Space Multi-Task Model解读](https://zhuanlan.zhihu.com/p/54173091)  
[精读&解析 Entire Space Multi-Task Model（ESMM） 阿里2018年CVR预测](https://blog.csdn.net/sinat_15443203/article/details/83713802)