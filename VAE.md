# 正样本扩增
logP(x)=logP(x,z)-logP(z|x)
       =log\left ( \frac{P(x,z)}{q(z)} \right )-log\left ( \frac{P(z|x)}{q(z)} \right )
# 输出结果作为特征，输入给模型