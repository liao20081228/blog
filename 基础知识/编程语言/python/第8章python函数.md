---
title: 第8章python函数 
tags: python
---


------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2026-10。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------
[TOC]
# 函数定义和调用
* 函数定义
	* 函数代码块以 `def `关键词开头，后接函数名和圆括号()。
	* 参数必须放在圆括号中，用逗号隔开
	* 函数内容以冒号起始，并且缩进。
	* 函数内容的第一行语句可以使用文档字符串来存放函数说明。可以通过`fun.:__doc__`来访问。
	* `return [表达式] `结束函数，返回一个值给调用方。不带表达式的return相当于 `return  None`，可省略。
* 函数调用
	* 按顺序调用：`函数名(实参1，实参2...) `，要求实参与形参的数目、类型、顺序，完全一一对应。默认情况下，参数值和参数名称是按函数声明中定义的顺序匹配起来的。
	* 按关键字调用：`函数名(形参1=实参1，形参2=实参2...)`，要求实参与形参数量、类型一致，但顺序不需要一致，python会自动匹配。
 
```python
#函数定义
def fun_name(x,y):
"加法"
    return x+y
    
#函数调用    
a=10
b=20
add(a,b)
add(y=b,x=a)
```

# 参数传递
在 python 中，类型属于对象，**变量是没有类型**的：她仅仅是一个对象的引用（一个指针），可以是 List 类型对象，也可以指向 String 类型对象。

* **可更改与不可更改对象**
	* 不可更改类型（字符串、数字、元组）：变量赋值` a=5 `后再赋值 `a=10`，这里实际是新生成一个 int 值对象 10，再让 a 指向它，而 5 被丢弃，不是改变a的值，相当于新生成了a。strings, tuples, 和 numbers 是不可更改的对象。
	* 可更改类型（列表、字典、集合）：变量赋值 `la=[1,2,3,4]` 后再赋值 `la[2]=5` 则是将 list la的第三个元素值更改，本身la没有动，只是其内部的一部分值被修改了。list，dict 等则是可以修改的对象。

* **python 函数的参数传递**：
	* 不可更改类型：类似 c++ 的值传递，如数值、字符串、元组，集合。如fun（a），传递的只是a的值，没有影响a对象本身。比如在 fun（a）内部修改 a 的值，只是修改另一个复制的对象，不会影响 a 本身。
	* 可更改类型：类似 c++ 的引用传递，如 列表，字典。如 fun（la），则是将 la 真正的传过去，修改后fun外部的la也会受影响
 

# 参数分类
* **必需参数**
	* 函数定义时，不指定默认值。
	* 调用函数时，必须给出。
	* 必需参数须以正确的顺序传入函数。调用时的数量必须和声明时的一样。
- **关键字参数** ： 
	- 关键字参数和函数调用关系紧密，函数调用使用关键字参数来确定传入的参数值。
	- 使用关键字参数允许函数调用时参数的顺序与声明时不一致，因为 Python 解释器能够用参数名匹配参数值。
* **默认参数**
	* 函数定义时，设置默认值，
	* 函数调用时
		 * 可以不给出值，此时使用默认值。
		 * 如果要给出多个默认参数中的非第一个参数，则要用关键字参数来调用。
* **可变长参数**
	 * **可变长位置参数**
		 * 可变位置参数允许你传入0个或任意个参数，这些可变参数在函数调用时自动组装为一个tuple。 
		 * 函数定义时，在参数前加星号表示，如`*parameters`。
		 * 函数调用时，python将传入的不定长参数收集为**元组**，并赋值给包裹位置参数`parameters`。
		 * 当实参是元组或列表时`*`也可用于元组或列表前，让每一个元素与形参一一对应,此时实参应只有该元组或列表，也就是解包
	 * **可变长关键字参数(关键字参数)**
		 * 可变长关键字参数允许你传入0个或任意个键值对参数，这些关键字参数在函数内部自动组装为一个dict。
		 * 函数定义时，在参数前加双星号表示，如`**kw`。
		 * 函数调用时，python将传入的`参数名=值`收集为**字典**，并赋值给可变长关键字参数`kw`
		 * 当实参是词典时，`**`也可用于字典前,让词典的每个元素按键与形参匹配，此时实参应只有该字典，也就是解包
* **命名关键字参数（仅限关键字参数）**——python2.x不支持
	* 限制要传入的参数的名字，只能传已命名的关键字参数。
	* 定义时需要一个特殊分隔符`*`，而后面的参数被视为命名关键字参数。
	 * 如果函数定义中已经有了一个可变位置参数，后面跟着的命名关键字参数就不再需要一个特殊分隔符`*`了
	 * 函数调用时必须以`参数名=值`的形式传入命名关键字参数
	 * 命名关键字参数是必须参数，不可少,可带有默认值，此时可省略
- **强制位置参数（仅限位置参数）**
	- Python3.8 新增了一个函数形参语法 `/` 用来指明函数形参位于其前的参数必须使用指定位置参数，不能使用关键字参数的形式。

* 定义和调用基本规则：(必选参数,默认参数,可变长参数,命名关键字参数，关键字参数)
```python
#函数定义                                                     def func(a, b=10, /, c, d=20, *args, e, f=30, **kwargs):
	pass
#函数调用

```




# 匿名函数——lambda表达式
```python
#语法
lambda [arg1 [,arg2,.....argn]]:expression
```
* 匿名函数使用lambda关键字创建小型匿名函数。

* Lambda表达式可以接受任意数量的参数，但只能以表达式的形式返回一个值 ，不能包含命令或多个表达式。
* 匿名函数不能直接调用打印，因为lambda需要一个表达式。
* Lambda函数有自己的局部命名空间，不能访问其参数列表和全局命名空间中的变量。
* 虽然lambdas是一个单行版本的函数，但它们并不等同于C或C++中的内联语句

# 递归
函数定义中可以调用自己
 * 可以通过递归调用来缩小问题规模，且新问题与原问题有着相同的形式。 
 * 存在一种简单情境，可以使递归在简单情境下退出。
```python
def fun(x):
    if x==0:
        return 1
    else:
        return x*fun(x-1)
```

# 嵌套定义

函数定义中可以嵌套定义并调用一个函数，但只限于函数内部可调用

# 内置函数

| 名称                                                                                        | 作用                               | 示例或要点                                                                                   |
| :------------------------------------------------------------------------------------------- | :---------------------------------- | :-------------------------------------------------------------------------------------------- |
| **【数值运算】**                                                                            |                                    |                                                                                              |
| `abs(x)`                                                                                    | 绝对值                             | `abs(-3)` → `3`；复数返回模                                                                 |
| `divmod(a, b)`                                                                              | 求商和余数                         | `divmod(7, 3)` → `(2, 1)`                                                                   |
| `pow(base, exp, mod=None)`                                                                  | 幂 / 模幂                          | `pow(2, 10, 1000)` → `24`；`pow(38, -1, 97)` → `23`                                        |
| `round(x, ndigits=None)`                                                                    | 舍入（银行家舍入）                 | `round(2.5)` → `2`                                                                          |
| `sum(iterable, start=0)`                                                                    | 求和                               | 字符串拼接用 `''.join()`                                                                     |
| `min(iterable, *[, key, default])`                                                          | 最小值                             | `min(xs, key=len, default=None)`                                                             |
| `max(...)`                                                                                  | 最大值                             | 参数形式同 `min`                                                                             |
| **【进制、字符与格式化】**                                                                  |                                    |                                                                                              |
| `bin(x)`                                                                                    | 转二进制字符串                     | `bin(10)` → `'0b1010'`                                                                      |
| `oct(x)`                                                                                    | 转八进制字符串                     | `oct(8)` → `'0o10'`                                                                         |
| `hex(x)`                                                                                    | 转十六进制字符串                   | `hex(255)` → `'0xff'`                                                                       |
| `chr(i)`                                                                                    | 码点转字符                         | `chr(65)` → `'A'`                                                                           |
| `ord(c)`                                                                                    | 单字符转码点                       | `ord('A')` → `65`                                                                           |
| `ascii(obj)`                                                                                | 类似 `repr`，非 ASCII 转义         | `ascii('中文')` → `"'\\u4e2d\\u6587'"`                                                      |
| `repr(obj)`                                                                                 | 规范可读字符串                     | 用于调试、日志、容器显示                                                                     |
| `format(value, spec)`                                                                       | 按格式说明符格式化                 | `format(3.14159, '.2f')` → `'3.14'`                                                         |
| **【迭代与序列】**                                                                          |                                    |                                                                                              |
| `iter(obj[, sentinel])`                                                                     | 取迭代器                           | 双参数形式反复调用 `callable`，直到返回 `sentinel`                                           |
| `next(it[, default])`                                                                       | 取下一项                           | 无 `default` 且耗尽时触发 `StopIteration`                                                    |
| `aiter(obj)`                                                                                | 取异步迭代器                       | 无二参形式                                                                                   |
| `anext(it[, default])`                                                                      | 取异步下一项                       | 返回 awaitable                                                                               |
| `len(obj)`                                                                                  | 元素个数                           | 调用 `__len__`                                                                               |
| `all(iterable)`                                                                             | 全真返回 `True`                    | 空迭代为 `True`                                                                              |
| `any(iterable)`                                                                             | 任一为真返回 `True`                | 空迭代为 `False`                                                                             |
| `sorted(iterable, *, key=None, reverse=False)`                                              | 返回新列表，稳定排序               | `sorted(d, key=lambda x: x[1])`                                                              |
| `zip(*iterables, strict=False)`                                                             | 并行拉链                           | `strict=True` 长度不等时触发 `ValueError`                                                    |
| `range(stop)` / `range(start, stop, step)`                                                  | 不可变整数序列（类型）             | 惰性、省内存；支持切片与 `in`                                                                |
| `slice(stop)` / `slice(start, stop, step)`                                                  | 切片对象（类型）                   | 3.12+ 可哈希（三要素可哈希时）                                                               |
| `enumerate(iterable, start=0)`                                                              | 返回 `(序号, 元素)` 迭代器（类型） | `list(enumerate(xs, 1))`                                                                     |
| `reversed(object)`                                                                          | 反向迭代器（类型）                 | 需 `__reversed__` 或序列协议                                                                 |
| `map(func, *iterables)`                                                                     | 逐元素映射，惰性（类型）           | 可用生成器表达式替代                                                                         |
| `filter(func, iterable)`                                                                    | 过滤，惰性（类型）                 | `filter(None, xs)` 过滤掉假值                                                                |
| **【对象与属性】**                                                                          |                                    |                                                                                              |
| `isinstance(obj, classinfo)`                                                                | 是否为某类或其子类实例             | 支持元组；考虑 `__instancecheck__`                                                           |
| `issubclass(cls, classinfo)`                                                                | 是否为某类子类                     | 仅接受类                                                                                     |
| `callable(obj)`                                                                             | 是否可调用                         | 类可调用；实例看 `__call__`                                                                  |
| `id(obj)`                                                                                   | 对象身份标识                       | CPython 中为内存地址，生命周期内唯一                                                         |
| `hash(obj)`                                                                                 | 哈希值                             | 不可变对象才有                                                                               |
| `getattr(obj, name[, default])`                                                             | 取属性                             | `getattr(x, 'y', None)`                                                                      |
| `setattr(obj, name, value)`                                                                 | 设属性                             | 等价 `obj.name = value`                                                                      |
| `delattr(obj, name)`                                                                        | 删属性                             | 等价 `del obj.name`                                                                          |
| `hasattr(obj, name)`                                                                        | 是否有属性                         | 内部捕获 `AttributeError`                                                                    |
| `dir([obj])`                                                                                | 列属性名                           | 无参列当前作用域名                                                                           |
| **【作用域】**                                                                              |                                    |                                                                                              |
| `vars([obj])`                                                                               | 返回 `__dict__`                    | 无参等同 `locals()`                                                                          |
| `globals()`                                                                                 | 全局命名空间字典                   | 模块级即 `vars(module)`                                                                      |
| `locals()`                                                                                  | 局部命名空间映射                   | 3.13+ 优化作用域语义按 PEP 667                                                               |
| **【输入输出】**                                                                            |                                    |                                                                                              |
| `print(*objects, sep=' ', end='\n', file=None, flush=False)`                                | 输出                               | `file` 默认 `sys.stdout`                                                                     |
| `input(prompt='')`                                                                          | 读一行输入，返回 `str`             | 去掉末尾换行                                                                                 |
| `open(file, mode='r', buffering=-1, encoding=None, ...)`                                    | 打开文件返回文件对象               | 3.15 起文本模式默认编码为 UTF-8                                                              |
| **【编译与执行】**                                                                          |                                    |                                                                                              |
| `compile(source, filename, mode, flags=0, dont_inherit=False, optimize=-1, *, module=None)` | 编译为代码对象或 AST               | `mode` 取 `'exec'`/`'eval'`/`'single'`；`module` 为 3.15 新增                                |
| `eval(source, /, globals=None, locals=None)`                                                | 求值表达式                         | `globals` 3.15 起可为 `frozendict`；勿用于不可信输入                                         |
| `exec(source, /, globals=None, locals=None, *, closure=None)`                               | 执行语句，返回 `None`              | `globals` 3.15 起可为 `frozendict`；勿用于不可信输入                                         |
| `__import__(name, globals=None, locals=None, fromlist=(), level=0)`                         | `import` 语句底层入口              | 日常用 `importlib.import_module`                                                             |
| `breakpoint(*args, **kws)`                                                                  | 进入调试器                         | 调用 `sys.breakpointhook()`，受 `PYTHONBREAKPOINT` 控制                                      |
| `help([obj])`                                                                               | 交互式帮助                         | 由 `site` 注入，`python -S` 下不存在                                                         |
| 【**类型构造与转换**】                                                                      |                                    |                                                                                              |
| `bool(object=False)`                                                                        | 布尔值（类型）                     | `int` 子类，不可再继承                                                                       |
| `int(number=0)` / `int(string, base)`                                                       | 整数构造（类型）                   | 支持进制解析                                                                                 |
| `float(number=0.0)` / `float(string)`                                                       | 浮点数构造（类型）                 | 双精度                                                                                       |
| `complex(real=0, imag=0)`                                                                   | 复数构造（类型）                   | `complex('1+2j')`                                                                            |
| `str(object)` / `str(bytes, encoding, errors)`                                              | 字符串构造（类型）                 | 3.15 起默认编码 UTF-8                                                                        |
| `bytes(source=b'')` / `bytes(source, encoding, errors)`                                     | 不可变字节序列（类型）             | 元素为 0–255 整数                                                                           |
| `bytearray(source=b'')` / `bytearray(source, encoding, errors)`                             | 可变字节序列（类型）               | 可按索引修改                                                                                 |
| `memoryview(object)`                                                                        | 缓冲区视图（类型）                 | 零拷贝访问底层内存                                                                           |
| `list(iterable=())`                                                                         | 可变有序序列（类型）               | —                                                                                           |
| `tuple(iterable=())`                                                                        | 不可变有序序列（类型）             | 元素可哈希时可哈希                                                                           |
| `dict(**kwargs)` / `dict(mapping)` / `dict(iterable)`                                       | 可变映射（类型）                   | —                                                                                           |
| `frozendict(**kwargs)/ frozendict(mapping)/frozendict (iterable)`                           | 不可变字典（类型，3.15 新增）      | 键值均可哈希时可哈希，可作字典键或集合元素                                                   |
| `set(iterable=())`                                                                          | 可变无序集合（类型）               | —                                                                                           |
| `frozenset(iterable=())`                                                                    | 不可变集合（类型）                 | 可哈希                                                                                       |
| `object()`                                                                                  | 所有类的最终基类（类型）           | 无 `__dict__`                                                                                |
| `type(object)` / `type(name, bases, dict)`                                                  | 查类型或动态建类（类型）           | 3.15 起 `dict` 可为 `frozendict`                                                             |
| `super()` / `super(type, object_or_type)`                                                   | 按 MRO 调用父类方法（类型）        | 3.14+ 可 pickle /copy                                                                        |
| `property(fget=None, fset=None, fdel=None, doc=None)`                                       | 属性描述符 / `@property`（类型）   | —                                                                                           |
| `classmethod(function)`                                                                     | 类方法装饰器（类型）               | 首参为 `cls`                                                                                 |
| `staticmethod(function)`                                                                    | 静态方法装饰器（类型）             | 无隐式首参                                                                                   |
| `sentinel(name, /, *, repr=None)`                                                           | 唯一哨兵对象（类型，3.15 新增）    | `MISSING = sentinel("MISSING")`；真值、仅等于自身、用 `is` 比较；支持 `|` 类型标注；不可继承 |






------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2026-10。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------
