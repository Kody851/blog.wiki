# 正样本扩增
### 变分推断
$$
log\ P(X)=log\ (X,Z)-log\ P(Z|X) =log\left ( \frac{P(X,Z)}{q(Z)} \right )-log\left ( \frac{P(Z|X)}{q(Z)} \right ) =log \ P(X,Z)-log\ q(Z)-log\left ( \frac{P(Z|X)}{q(Z)} \right )
$$  
$$
=\left ( \int_{Z}^{ }log P(X,Z)\cdot q(Z)dZ-\int_{Z}^{ }log\ q(Z)\cdot q(Z)dZ \right )+ \left (  - \int_{Z}^{ }log\left ( \frac{P(Z|X)}{q(Z)} \right )\cdot q(Z)dZ\right )
$$   
$$
=ELBO+D_{KL}(q(Z)||P(Z|X)) \ \geq ELBO(Evidence\ Lower\ Bound)
$$  
为了简便，取$q(Z)=\prod_{i=1}^{M}q_{i}(Z_{i})$，得到$log\ q_{j}^{\ast }(Z_{j})=E_{i\neq j}[log\ P(X,Z)]$
# 输出结果作为特征，输入给模型