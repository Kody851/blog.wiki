## 字典的遍历
```python
for key in a.keys():
    print(key,a[key])
```
## 文件读写
```python
with open(fname, 'rb') as f:  # 打开文件
    first_line = f.readline()  # 取第一行
    lines = f.readlines()  # 读取所有行
    first_line = lines[0]  # 取第一行
    last_line = lines[-1]  # 取最后一行
```