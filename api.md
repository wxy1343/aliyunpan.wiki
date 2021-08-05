# 示例  
## 1.打印根目录
```python3
from aliyunpan.cli import Commander
c = Commander()
for path in c.get_path_list('root'):
    print(path.name)
```
## 2.refresh_token 
```python3
print(c.disk.refresh_token)
c.disk.refresh_token = 'xxx'  # 修改
```