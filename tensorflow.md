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