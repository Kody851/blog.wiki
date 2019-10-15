（1）给定初值$\theta ^{(0)}$, 以及$P(Y,Z|\theta),P(Z|Y,\theta)$  
（2）第i+1次E步，求$Q(\theta,\theta^{(i)})$
$$Q(\theta,\theta^{(i)})=E_{Z}[log\ P(Y,Z|\theta)|Y,\theta^{(i)}]=\sum_{Z}^{ }log\ P(Y,Z|\theta)P(Z|Y,\theta^{(i)})$$  
（3）M步，$\theta^{(i+1)}=\underset{\theta}{arg\ max}\ Q(\theta,\theta^{(i)})$  
（4）重复（2）、（3）直至收敛