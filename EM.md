### 问题：  
对于含有隐变量的概率模型，似然函数
$$L(\theta)=log\ P(Y|\theta)=log\sum_{Z}^{ }P(Y,Z|\theta)=log[\sum_{Z}^{ }P(Y|Z,\theta)P(Z|\theta)]$$  
含有未观测数据以及积分（或和）的对数，极大化较困难。
### 解决
通过极大化似然函数的下界，来逼近似然函数的极大值。  
$L(\theta)-L(\theta^{(i)})=log[\sum_{Z}^{ }P(Y|Z,\theta)P(Z|\theta)]-log\ P(Y|\theta^{(i)})\geq \sum_{Z}^{ }P(Z|Y,\theta^{(i)})log\frac{P(Y|Z,\theta)P(Z|\theta)} {P(Z|Y,\theta^{(i)})}-log\ P(Y|\theta^{(i)})$
### EM步骤
（1）给定初值$\theta ^{(0)}$, 以及$P(Y,Z|\theta),P(Z|Y,\theta)$  
（2）第i+1次E步，求$Q(\theta,\theta^{(i)})$
$$Q(\theta,\theta^{(i)})=E_{Z}[log\ P(Y,Z|\theta)|Y,\theta^{(i)}]=\sum_{Z}^{ }log\ P(Y,Z|\theta)P(Z|Y,\theta^{(i)})$$  
（3）M步，$\theta^{(i+1)}=\underset{\theta}{arg\ max}\ Q(\theta,\theta^{(i)})$  
（4）重复（2）、（3）直至收敛  
