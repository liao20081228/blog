---
title: 第0章 pyhton基础
tags: pyhton
---

------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.14.3，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------

[TOC]


# 两种编程方式
* 交互式编程
```
$python [option]
>>>comd1
>>>comd2
...
```

* 脚本编程
	* 脚本后缀为 .py
	* 脚本第一行用`#!python路径`指明python解释器所在路径，如果使用默认路径也可省略。
	* 脚本第二行用` # -*- coding: 编码方式 -*-` 或者 `#coding=编码方式`指明编码方式。python2.x使用ascii编码，python3.x使用utf-8编码。当脚本中有默认编码方式不支持的字符时，就要设置，否则可省略。

```python
 #!/usr/bin/python
 # -*- coding: utf-8 -*-
 ...
 ...
```
# 标识符
* 在 Python2.x里，标识符由字母、数字、下划线组成，但不能以数字开头。在 Python3.x里标识符可以是非ascii字符。
* 标识符不能是保留关键字。
* Python 中的标识符是区分大小写的。
* 以下划线开头的标识符有特殊意义
	* 以单下划线开头表示仅限内部使用。
		* 对于类成员，不影响访问。
		* 对于模块，将导致不能用`from xxx import * `导入该标识符。
	* 以双下划线开头代表类的私有成员，导致解释器重写该标识符，外部不可以访问;
	* 以双下划线开头和结尾的 \_\_foo__ 代表 Python 里特殊方法或特殊属性，如 \_\_init__() 代表类的构造函数。
* 命名规范
	* 模块名和包名：小写字母，单词之间用下划线分割
	* 类名：每个单词首字母大写
	* 全局变量名：大写字母，单词之间用下划线分割
	* 普通变量、函数、方法：小写字母，单词之间用下划线分割
	* 内部变量、函数、方法、类：以`_`开头供内部使用，不会被import导入
	* 类的私有变量、函数、方法（外部访问会报错）：以`__`开头（2个下划线），其他和普通变量一样
	* 专有变量、函数、方法：`__`开头，`__`结尾，一般为python的自带标识符，不要以这种方式命名

```python
class Test:
	def __init__(self):
		self.a=1
		self._a=2
		self.__a=3
		self.__a__=4
	def getval(self):
		return self.__a
	def _getval(self):
		return self.__a
	def __getval(self):
		return self.__a
	def __getval__(self):
		return self.__a
	
print Test().a    # 正常
print Test()._a   #正常,但不应该，表示内部使用
print Test().__a   # 错误
print Test().__a__ # 正常，但不应该，表示语言专用
print Test().getval() #正常
print Test()._getval() #正常
print Test().__getval() #错误
print Test().__getval__() #正常，但不应该，表示语言专用
```


# 常量与变量
## 常量
* 数值常量：整数，浮点数，复数。如：123、0.12、a + bj
* 字符串常量：用单引号，双引号，三引号表示。‘str’、"str"、‘’‘str’‘’。其中三引号可以换行、较少使用。


## 变量

在Python中，变量无需事先声明，也不需要指定变量类型，当向变量赋值时，Python会自动发出声明。 
`del` 用来删除变量或者从某些数据结构中删除成员。

```python
#赋值、定义
var = value 
 
#连续赋值
var1=var2=var3=value 

#分别赋值 
var1，var2，var3=value1，value2，value3 

#删除变量
del var1[，var2...] 
```
# 模块引入
* 内建函数、类、对象、常量可以直接调用。

* 非内建的需要从模块导入
  * 导入指定对象，可以是私有对象（\_\_var）和内部对象（\_var）：
	  *   `from  module import xxx1[,xxx2...]` 使用方法`xxx1`。
	  *   `from  module import xxx as alias]` 使用方法`alias`。
  * 导入整个模块，含私有对象和内部对象
	  * `import module1[,module2...]`，使用方法`模块.xxx`.
	  *  `import module as alias`，使用方法`alias.xxx`.
  * 导入模块中的所有对象，但不包含私有对象（双下划线开头）和内部对象（下划线开头）
	  * `from module import *`，使用方法`xxx`.

# 基本语法
# 行和缩进
Python 的代码块（类，函数，循环，判断）不使用大括号 {}， 而是使用缩进。

缩进的空白数量是可变的，可以是空格或者制表符，但是所有代码块缩进必须包含相同的空白数量。

>* IndentationError: unindent does not match any outer indentation level错误表明缩进方式不一致，有的是 tab 键缩进，有的是空格缩进，改为一致即可。
>* IndentationError: unexpected indent 错误, 则 可能是tab和空格没对齐的问题"，所有 python 对格式要求非常严格。


缩进相同的一组语句构成一个代码块，我们称之代码组。

像if、while、def和class这样的复合语句，首行以关键字开始，以冒号结束，该行之后的一行或多行代码构成代码组。我们将首行及后面的代码组称为一个子句(clause)。

## 一行多句与多行一句 
* Python可以在一行中写多个语句，语句之间使用分号隔开。
* Python可以将一个语句分为多行。
	* 使用斜杠`\`将一行分为多行。
	* 语句中包含` []，{} ，() ，或三引号（'''或"""）`，且需要续行时，无需使用续行符`\`。
	 
## 注释
* 单行注释采用#开头，#可以在行首或者行末。

* 多行注释
	* 每行分开注释。
	* 采用三个引号'''...'''或者"""..."""，只能位于行首。(不推荐)


## 空行
* 函数之间或类的方法之间用空行分隔，表示一段新的代码的开始。
* 类和函数入口之间也用一行空行分隔，以突出函数入口的开始。

* 空行与代码缩进不同，**空行并不是Python语法的一部分**。书写时不插入空行，Python解释器运行也不会出错。但是空行的作用在于分隔两段不同功能或含义的代码，便于日后代码的维护或重构。

* 空行是程序代码的一部分。

# 标准输入与输出
* 输入
  * raw_input("提示") 
      * 将输入作为原始数据放入字符串中
  * input("提示")
      * 默认用户输入是合法的python表达式
      * input()=eval(raw_input())
* 输出
  * python2.x中print是内建，
      * 默认输出是换行的，如果要不换行需要在语句末尾加上逗号 （python3不支持）。
      * 输出内不需要加括号
      * 格式化输出 
          * print "C风格格式控制字符串" % (var1,var2...)
          * print "format风格格式控制字符串".format(var1,var2...)
  * python3.x中print是函数
      * 输出是换行的
      * 遇到`,`输出一个空格
      * 需要加括号
      * 格式化输出
          * print("C风格格式控制字符串" % (var1,var2...))
          * print("format风格格式控制字符串".format(var1,var2...))

# 基础类型

**不可变类型**：变量赋值 a=5 后再赋值 a=10，这里实际是新生成一个 int 值对象 10，再让 a 指向它，而 5 被丢弃，不是改变 a 的值，相当于新生成了 a。在 python 中，bool、strings, tuples, 和 numbers 是不可更改的对象，

**可变类型**：变量赋值 la=\[1,2,3,4] 后再赋值 la\[2]=5 则是将 list la 的第三个元素值更改，本身la没有动，只是其内部的一部分值被修改了。 list,dict、set 等则是可以修改的对象。


这是 Python 中极其重要的概念，直接决定了数据在内存中的行为。

Python 的数据类型非常丰富，但核心的**内置基础数据类型**可以按照**数据结构**和**可变性**分为几大类。

## 核心内置数据类型
在 Python 中，“可索引”意味着这个对象支持使用中括号加下标 `obj[i]` 来访问其中的元素（例如 `data[0]` 或 `data[-1]`）。如果还支持切片（如 `data[1:3]`），通常意味着它完整实现了**序列协议**。


| 大类       | 具体类型   | 英文名      | 是否可变 | 可迭代 | **可索引**            | 示例                  | 核心特点/用途                        |
| :--------- | :--------- | :---------- | :------- | :----- | :-------------------- | :-------------------- | :----------------------------------- |
| **数字型** | 整数       | `int`       | 不可变   | ❌     | ❌ **否**             | `10`, `-5`            | 任意大小的整数，无溢出限制           |
|            | 浮点数     | `float`     | 不可变   | ❌     | ❌ **否**             | `3.14`, `-0.001`      | 带小数点的数字，存在精度问题         |
|            | 复数       | `complex`   | 不可变   | ❌     | ❌ **否**             | `1+2j`, `3-4j`        | 科学计算用，包含实部和虚部           |
|            | 布尔值     | `bool`      | 不可变   | ❌     | ❌ **否**             | `True`, `False`       | 逻辑判断，本质是 `int` 的子类        |
| **序列型** | 字符串     | `str`       | 不可变   | ✅     | ✅ **是 (整数/切片)** | `"hello"`             | 文本数据，支持切片和丰富的方法       |
|            | 列表       | `list`      | **可变** | ✅     | ✅ **(整数/切片)**    | `[1, "a", [2, 3]]`    | 最常用的有序集合，可任意增删改查     |
|            | 元组       | `tuple`     | 不可变   | ✅     | ✅ **(整数/切片)**    | `(1, 2, "a")`         | 有序集合，常用于函数返回多值或字典键 |
|            | 字节串     | `bytes`     | 不可变   | ✅     | ✅ **(整数/切片)**    | `b"hello"`            | 二进制数据，迭代出整数（0-255）      |
|            | 字节数组   | `bytearray` | **可变** | ✅     | ✅ **(整数/切片)**    | `bytearray(b"hello")` | 需要修改的二进制数据                 |
|            | 范围       | `range`     | 不可变   | ✅     | ✅ **(整数/切片)**    | `range(1, 10)`        | 惰性计算的数字序列，常用于 for 循环  |
| **集合型** | 集合       | `set`       | **可变** | ✅     | ❌ **否**             | `{1, 2, 3}`           | 无序、元素不重复，支持交并差运算     |
|            | 不可变集合 | `frozenset` | 不可变   | ✅     | ❌ **否**             | `frozenset({1, 2})`   | 可作为字典的键                       |
| **映射型** | 字典       | `dict`      | **可变** | ✅     | ✅ **(按 Key)**       | `{"name": "张三"}`    | 键值对集合，**迭代出的是 Key**       |
|            | 不可变字典 | frozendict  | 不可变   | ✅     | ❌ **否**             | `{"name": "张三"}`    | 键值对集合，**迭代出的是 Key**       |
| **空值**   | 空对象     | `NoneType`  | 不可变   | ❌ 否  | ❌ **否**             | `None`                | 表示“没有值”或“空”，唯一的单例   |


## 进阶/扩展数据类型（标准库提供）

除了内置的基础类型，Python 标准库中还提供了一些针对特定场景优化的“加强版”数据类型（主要在 `collections` 模块中）：

| 类型 | 所属模块 | 特点与用途 |
| :--- | :--- | :--- |
| `deque` | `collections` | 双端队列，头尾插入/删除极快，适合做队列和栈。 |
| `Counter` | `collections` | 计数器，专门用来统计元素出现的次数（如词频统计）。 |
| `defaultdict` | `collections` | 带默认值的字典，防止 KeyError。 |
| `OrderedDict` | `collections` | 记住键插入顺序的字典（Python 3.7+ 普通 dict 已支持，但仍有用）。 |
| `namedtuple` | `collections` | 带有字段名的元组，可以用 `obj.name` 访问。 |
| `array` | `array` | 紧凑的数值数组，比 list 更省内存。 |
| `Decimal` | `decimal` | 高精度的十进制浮点数（解决 `0.1 + 0.2 != 0.3` 的精度问题）。 |
| `datetime` | `datetime` | 日期和时间类型。 |

**如何查看一个变量的数据类型？**

在代码调试时，最常用的是 `type()` 和 `isinstance()`：

```python
x = 10
print(type(x))              # <class 'int'>
print(type(x) is int)       # True

# 推荐使用 isinstance（支持继承关系）
print(isinstance(x, int))   # True
print(isinstance(True, int)) # True (因为 bool 是 int 的子类)
```
# 关键字
|类别|关键字|
|--|--|
|值|`True`、`False`、`None`|
|运算符|`and`、`or`、`not`、`in`、`is` |
|条件语句|`if`、`else`、`elif` |
|循环语句|`for`、`while`|
|执行控制|`pass`、`break` 、`continue`、`return`|
|作用域|`global`、`nonlocal`| 
|异常| `try`、 `except`、`finally` 、`raise`|
|异步|`async`、`await`|
|模块|`import`、`from`|
|别名|`as`|
|类|（自行约定的关键词：`self`、`this` ）|
|定义|`class`、`def`、`lambda`|
|其它|`with`、`yield`、 `del` 、`assert`|


# 内置函数
| 类别     | 函数                                                                                                                                                                                                                                                             |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 数学     | `abs()` 、`min()` 、`max()` 、`sum()` 、`pow()` 、`divmod()` 、`round()`                                                                                                                                                                                         |
| 迭代相关 | `iter()`、 `next()` 、`sorted()` 、`all()`、 `any()`、`reversed()`、`filter()`、`map()`、`aiter()`、`anext()` 、`zip()`                                                                                                                                          |
| 属性操作 | `hasattr()`、 `getattr()`、 `setattr()`、`delattr()`                                                                                                                                                                                                             |
| I/O      | `input()`、`print()`、`format()`、`open()`                                                                                                                                                                                                                       |
| 类       | `object()`、`super()` 、`issubclass()`、 `isinstance()` 、`staticmethod()`、 `classmethod()`、`property()`                                                                                                                                                       |
| 类型转换 | `bool()` 、`ord()` 、`chr()` 、`ascii()` 、`bin()` 、`oct()` 、`hex()` 、`int()` 、`float()`、 `complex()` 、`str()` 、`list()`、 `tuple()`、 `dict()`、 `set()`、 `bytearray()`、 `bytes()`、 `frozenset()`、 `range()`、 `enumerate()`、 `compile()`、`repr()` |
| 属性查询 | `dir()` 、`vars()` 、`locals()` 、`callable()` 、`type()`、 `id()`、 `globals()`                                                                                                                                                                                 |
| 执行语句 | `eval()`、`exec()`                                                                                                                                                                                                                                               |
|          | `hash()`、`len()`                                                                                                                                                                                                                                                |
| 模块     | `__import__()`、`reload()`                                                                                                                                                                                                                                       |
| 其他     | `help()`、`breakpoint()`、 `memoryview()`                                                                                                                                                                                                                        |


# 字符串格式化
## C风格的%
```python
name = "张三"
age = 30
print("你好 %s, 你今年 %d 岁。" % (name, age))
```
## format
format函数提供了一种更现代的格式化字符串的方式。它使用花括号{}作为占位符，并可以通过索引或关键字来指定要插入的变量。
```python
name = "李四"
age = 25
print("你好 {}, 你今年 {} 岁。".format(name, age))
```
## f-string
f-string是Python 3.6及更高版本中引入的一种新的格式化字符串方法。它允许直接在字符串字面量中嵌入表达式，使得格式化更加简洁和直观。
```python
name = "王五"
age = 28
print(f"你好 {name}, 你今年 {age} 岁。")
```
# 下划线

| 维度 | `_` 单下划线 | `__` 双下划线 | `__var__` 双前后缀 |
| --- | --- | --- | --- |
| **规范名称** | Protected (受保护) | Private (私有) | Dunder / Magic (魔法) |
| **底层机制** | 无（原样保留） | 名称修饰 (Name Mangling) | 由 Python 内部调用 |
| **外部能否访问** | 能（但会警告） | 不能（强访问会报错） | 一般不该手动访问 |
| **子类能否覆盖** | 能 | 不能（会变成不同名字） | 视具体方法而定 |
| **核心目的** | 防君子不防小人 | 防止子类误覆盖 | 定义系统级别行为 |
| **示例** | `_conn`, `_parse()` | `__token`, `__run()` | `__init__`, `__str__` |



------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.14.3，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------


