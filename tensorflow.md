### 指定GPU
持续监控GPU使用情况命令：`watch -n 10 nvidia-smi`
```python
import os
os.environ["CUDA_DEVICE_ORDER"] = "PCI_BUS_ID"
os.environ["CUDA_VISIBLE_DEVICES"] = "1"       # 使用第二块GPU（从0开始）

import os
os.environ["CUDA_DEVICE_ORDER"] = "PCI_BUS_ID"
os.environ["CUDA_VISIBLE_DEVICES"] = "0, 2"    # 使用第一, 三块GPU
```
禁用GPU
```python
import os
os.environ["CUDA_VISIBLE_DEVICES"] = "-1"
```
[TensorFlow指定使用GPU](https://blog.csdn.net/u014106566/article/details/83821669)
## tf.estimator
### tf.estimator.DNNClassifier [API](https://tensorflow.google.cn/api_docs/python/tf/estimator/DNNClassifier?hl=en)
```python
estimator = DNNClassifier(
    feature_columns=[categorical_feature_a_emb, categorical_feature_b_emb],
    hidden_units=[1024, 512, 256],
    optimizer=lambda: tf.AdamOptimizer(
        learning_rate=tf.exponential_decay(
            learning_rate=0.1,
            global_step=tf.get_global_step(),
            decay_steps=10000,
            decay_rate=0.96))
```
### tf.estimator.LinearClassifier
```python
estimator = LinearClassifier(
    feature_columns=[categorical_column_a,
                     categorical_feature_a_x_categorical_feature_b],
    optimizer=tf.train.FtrlOptimizer(
      learning_rate=0.1,
      l1_regularization_strength=0.001
    ))
```
### tf.estimator.DNNLinearCombinedClassifier     wide&deep
```python
estimator = DNNLinearCombinedClassifier(
    # wide settings
    linear_feature_columns=[categorical_feature_a_x_categorical_feature_b],
    linear_optimizer=tf.train.FtrlOptimizer(...),
    # deep settings
    dnn_feature_columns=[
        categorical_feature_a_emb, categorical_feature_b_emb,
        numeric_feature],
    dnn_hidden_units=[1000, 500, 100],
    dnn_optimizer=tf.train.ProximalAdagradOptimizer(...),
    # warm-start settings
    warm_start_from="/path/to/checkpoint/dir")
```
## 优化器
### tf.contrib.opt.AdamWOptimizer 带正则的Adam [API](https://tensorflow.google.cn/api_docs/python/tf/contrib/opt/AdamWOptimizer#methods)
```python
__init__(
    weight_decay,
    learning_rate=0.001,
    beta1=0.9,
    beta2=0.999,
    epsilon=1e-08,
    use_locking=False,
    name='AdamW'
)
```
## ckpt

```shell
python3 /home/homework/anaconda3/lib/python3.6/site-packages/tensorboard/main.py --logdir=/home/homework/qinyaqiong/ad_imp_rank/data/wnd_v7_08121100_push/tmp/log
输出：TensorBoard 1.12.2 at http://rdqa-rd-test178.bjcq.zybang.com:6006
挂代理访问tensorboard
```
载入ckpt，生成Log供tensorboard使用
```python
import tensorflow as tf
saver = tf.train.import_meta_graph("model.ckpt-5256.meta")
with tf.Session() as sess:
    saver.restore(sess, "model.ckpt-5256")
    #print (sess.run("dnn/hiddenlayer_0/bias/Adam"))
    #writer = tf.train.SummaryWriter("log",tf.get_default_graph())
    writer = tf.summary.FileWriter("log",tf.get_default_graph())
    writer.close()
```
```python
summaryWriter = tf.summary.FileWriter('log/', graph)
```
[Tensorflow中的图（tf.Graph）和会话（tf.Session）](http://looop.cn/?p=3365)  