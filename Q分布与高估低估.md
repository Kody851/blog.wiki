[CTR预估[四]: Algorithm-LR Bias和Q分布](https://zhuanlan.zhihu.com/p/31529643)  
代码见：[绘制q分布图](https://github.com/Kody851/scripts/wiki/%E7%BB%98%E5%88%B6q%E5%88%86%E5%B8%83%E5%9B%BE)    
## 1.1.5.1 Q分布和理想Q分布下的LR

Q分布表明Predict CTR和Real CTR的关系。

> 制作Q分布图的方式为：用模型估计一批数据的预估CTR（pCTR），对结果等频分段，回到数据中统计每一段的实际CTR（rCTR）；然后以pCTR为横轴，rCTR为纵轴绘制在图上。

理想状态下的pCTR-rCTR为45°斜率的直线，满足**保序(直线)**+**保距(45°)**的要求。

> 保序与保距：假设牛100kg、狗20kg、猫5kg：
> 保序：即计算出  牛 > 狗 > 猫，只需排序正确，具体预测出的体重值不重要；
> 保距：不光要计算出牛 > 狗 > 猫，还要计算出牛100kg、狗20kg、猫5kg。

以LR为例，理想的Q分布如下图柱状图。需要注意pCTR是经过logit变换的，如没有经过变换的 ![[公式]](https://www.zhihu.com/equation?tex=%5Cphi%28x%29) 则如折线图表示。

![img](https://pic2.zhimg.com/80/v2-72566b1a5446f000cb75b73676e9d5ad_hd.jpg)

> **LR 的决策面是关于** ![[公式]](https://www.zhihu.com/equation?tex=x) **的线性函数**，即使sigmoid是一个非线性的变换。
> LR的决策面Margin为：
>  ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~%5Cphi%28x%29+%3D+w%5ETx+%2B+b) 
> 对于决策面上的点，![[公式]](https://www.zhihu.com/equation?tex=%5Cphi%28x%29%3D0)。即理想状态下， ![[公式]](https://www.zhihu.com/equation?tex=w%5ETx%2Bb) 项在分界面处为0。

![img](https://pic4.zhimg.com/80/v2-b324f0d46d3d0f2ec1c0c358ed9f7443_hd.jpg)

> 假设空间中任意点 ![[公式]](https://www.zhihu.com/equation?tex=x) 在决策面上的投影为 ![[公式]](https://www.zhihu.com/equation?tex=x_%5Cbot) ，我们有
>  ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~x+%3D+x_%5Cbot+%2B+r%5Cfrac%7Bw%7D%7B%7C%7Cw%7C%7C%7D) 
> 等式两边同时乘以 ![[公式]](https://www.zhihu.com/equation?tex=w) 且加上 ![[公式]](https://www.zhihu.com/equation?tex=b) ，则
>
>  ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~r+%3D+%5Cfrac%7B%5Cphi%28x%29%7D%7B%7C%7Cw%7C%7C%7D) 
> 极端情况下，原点到决策面的距离为
>  ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~r_0+%3D+-%5Cfrac%7Bb%7D%7B%7C%7Cw%7C%7C%7D) 
> 也就是说，**Bias b决定决策面的位置。**

这里的关键点是：w和bias均会影响pCTR，pCTR和rCTR的关系构成了Q分布：

- **bias的调整会影响Q分布**；
- 但不能认为Q分布的形状就是bias决定的。例如，所有w同时double也会得到bias增大的等价效果。

虽然Q分布的反向归因比较困难，但由于Bias很大程度上影响了Q分布，我们可以通过校准Bias来修饰Q分布：

- Bias过大，**wx+b==0点左移**，Q分布呈现**对数**形状，体现出预估CTR的普遍高估；
- Bias过小，**wx+b==0点右移**，Q分布呈现**指数**形状，体现出预估CTR的普遍低估。

![img](https://pic3.zhimg.com/80/v2-ec01c49b835d517b800eb3428845f8b6_hd.jpg)

## 1.1.5.2 Bias校准对Q分布影响

在CTR预估中，负样本采样是一种常见的特征工程方法。一般CTR预估的原始正负样本比可能达到1:1000~1:10000左右，而要获取好的效果，一般需要采样到1:5~1:15之间（VC维可推导）。

我们详细分析采样对于pCTR的影响。以负样本采样为例，采样后的校准CTR为：

![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~CTR_%7Bre-calibration%7D+%3D+%5Cfrac%7Bp%7D%7Bp+%2B+%5Cfrac%7B1-p%7D%7Bw%7D%7D) 

其中 ![[公式]](https://www.zhihu.com/equation?tex=p) 是CTR， ![[公式]](https://www.zhihu.com/equation?tex=w) 是负样本采样率。实际上，上式等价于LR在拟合  ![[公式]](https://www.zhihu.com/equation?tex=%5Cfrac%7B1%7D%7B1%2Be%5E%7B-w%5ETx%2Blog%28w%29%7D%7D) 的情况。可以看到，负采样之后的pCTR值会被高估。这对于一般的CTR排序影响不大，但对于DSP这类有强烈的保距需求的场景，需要将pCTR校准回对采样前的估计。

> 举例：假设一个广告对一个用户展示10次，有9次未点击、1次点击，则CTR为10%；假设模型训练中对负样本采样至1/3，则在训练数据中可能只有3次未点击曝光和1次点击，因此模型会将这组特征拟合为pCTR=25%。当模型提交并用来预测时，可知这组特征的pCTR被高估。
> 对排序系统而言，由于所有样本都会被“成比例地”高估（见下文推导），不会影响排序顺序；而对DSP等场景而言，付出的竞价成本与pCTR值本身正相关，此时则必须将预估CTR校准至未采样分布的情况。

在模型训练-预测的过程中，我们使用采样模型进行训练，但面对的预测数据为未采样数据，因此在预测时需要对bias进行校准。FM或者LR可以利用采样模型拟合出的bias项来推导预测时（未采样时）应当使用的校准bias：



![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~b%27+%3D+b+%2B+log%28w%29) 

其中 ![[公式]](https://www.zhihu.com/equation?tex=w+%3D+%5Cfrac%7B%E8%B4%9F%E6%A0%B7%E6%9C%AC%E9%87%87%E6%A0%B7%E7%8E%87%7D%7B%E6%AD%A3%E6%A0%B7%E6%9C%AC%E9%87%87%E6%A0%B7%E7%8E%87%7D) 。

详细推导：

> 设采样前CTR为 ![[公式]](https://www.zhihu.com/equation?tex=p) ,采样后CTR为 ![[公式]](https://www.zhihu.com/equation?tex=p%27) ,正样本数为 ![[公式]](https://www.zhihu.com/equation?tex=a) ,负样本数为 ![[公式]](https://www.zhihu.com/equation?tex=b) ,正样本采样概率为 ![[公式]](https://www.zhihu.com/equation?tex=l) ,负样本采样概率为 ![[公式]](https://www.zhihu.com/equation?tex=m) ,其中 ![[公式]](https://www.zhihu.com/equation?tex=n+%3D-%2F%2B+%3D+m%2Fl) ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~p%3D%5Cfrac%7Ba%7D%7Ba%2Bb%7D) ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~p%27%3D%5Cfrac%7Bla%7D%7Bla%2Bmb%7D%3D%5Cfrac%7Ba%7D%7Ba%2Bnb%7D) 
>
> 两者化简得到
>  ![[公式]](https://www.zhihu.com/equation?tex=~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~p+%3D+%5Cfrac%7Bp%27%7D%7Bp%27%2B+%5Cfrac%7B1-p%27%7D%7Bn%7D%7D) 
>
> 注意 ![[公式]](https://www.zhihu.com/equation?tex=p) 为我们希望得到的校准后概率；但由于我们用采样的数据进行训练，模型计算出的pCTR实际为校准前概率 ![[公式]](https://www.zhihu.com/equation?tex=p%27) 。
>
> 对于LR、FM等用logistics function做处理的模型，可以得到
>  ![[公式]](https://www.zhihu.com/equation?tex=+%5Cbegin%7Bsplit%7D+~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~p%27+%26%3D+%5Cfrac%7Bp%7D%7Bn%2Bp-np%7D+%5C%5C+%26%3D+%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%28w%5ETx%2Bb%29%7D%7D+%5Cend%7Bsplit%7D+) 
> 两者化简可得
>  ![[公式]](https://www.zhihu.com/equation?tex=+%5Cbegin%7Bsplit%7D+~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~+p+%26%3D+%5Cfrac%7B1%7D%7B1%2Be%5E%7B-%28w%5ETx%2Bb%2Blog%28n%29%29%7D%7D+%5Cend%7Bsplit%7D+) 
> 因此可以计算出校准后的bias ![[公式]](https://www.zhihu.com/equation?tex=b%E2%80%99+%3D+b%2Blog%28n%29) 。

假设有一被高估的模型：

![img](https://pic1.zhimg.com/80/v2-159a0e2eb05d2ddf6be60fe72eaa769c_hd.jpg)

![img](https://pic3.zhimg.com/80/v2-8822f62f0894698ef896c90e5fdce616_hd.jpg)

------