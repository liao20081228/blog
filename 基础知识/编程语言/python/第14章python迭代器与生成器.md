---
title: 第14章python迭代器与生成器
tags: python
---

------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------

# 推导式
格式：

```python
#列表推导式 
[表达式 for 变量 in 可迭代对象]
[表达式 for 变量 in 可迭代对象 if 条件]

#集合推导式
{表达式 for 变量 in 可迭代对象}
{表达式 for 变量 in 可迭代对象 if 条件}

#字典推导式
{key: val for 变量 in 可迭代对象}
{key: val for 变量 in 可迭代对象 if 条件}


```

* 推导式里面只能放表达式，不能放 `==print #12AA9C==`、`break` 这类语句；
* if 条件写在 `in` 后面是过滤；
* 复杂逻辑不要硬写推导式，可读性优先；
* `()` 是生成器，要得到元组：`tuple(生成器)`。
* 可以嵌套 for，顺序和普通 for 一致：

```
# 普通循环
res = []
for i in range(2):
    for j in range(3):
        res.append((i,j))

# 推导式
res = [(i,j) for i in range(2) for j in range(3)]

```

# 生成器
## 表达式
```
# 生成器表达式, 惰性
(表达式 for 变量 in 可迭代对象)
(表达式 for 变量 in 可迭代对象 if 条件)
(key: val for 变量 in 可迭代对象)
(key: val for 变量 in 可迭代对象 if 条件)
```
## 函数


```
def iter_log_files(spaces):
    for space in spaces:
        for file_ref in space.files:
            yield file_ref

for f in iter_log_files(spaces):
    print(f.path)

```

------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------