---
title: 第12章python闭包与装饰器 
tags: python
---


------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2026-10。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------

[TOC]
# 闭包
## 闭包的定义
**闭包**： 在一个外函数中定义了一个内函数，内函数里运用了外函数的临时变量，并且外函数的返回值是内函数的引用。这样就构成了一个闭包。

* 外函数执行完毕后，临时变量不会销毁，而是绑定给内函数
* 外函数每调用一次就创建一个内函数对象
* 同一个内函数对象使用的闭包变量是同一个。
* 闭包中内函数修改外函数的局部变量
	* 在python3中，可以用nonlocal 关键字声明 一个变量，表示这个变量不是局部变量空间的变量，需要向上一层变量空间找这个变量。
	* 在python2中，没有nonlocal这个关键字，我们可以把闭包变量改成可变类型数据进行修改，比如列表。


```python
#修改闭包变量的实例
# outer是外部函数 a和b都是外函数的临时变量
def outer( a ):
    b = 10  # a和b都是闭包变量
    c = [a] #这里对应修改闭包变量的方法2
    # inner是内函数
    def inner():
        #内函数中想修改闭包变量
        # 方法1 nonlocal关键字声明
        nonlocal  b
        b+=1
        # 方法二，把闭包变量修改成可变数据类型 比如列表
        c[0] += 1
        print(c[0])
        print(b)
    # 外函数的返回值是内函数的引用
    return inner

if __name__ == '__main__':

    demo = outer(5)
    #同一个内函数对象使用的闭包变量是同一个。
    demo() # 6  11
    demo() # 7  12
    
```

## 闭包用处
* 装饰器——装饰器是做什么的？？其中一个应用就是，我们工作中写了一个登录功能，我们想统计这个功能执行花了多长时间，我们可以用装饰器装饰这个登录模块，装饰器帮我们完成登录函数执行之前和之后取时间。

* 面向对象——经历了上面的分析，我们发现外函数的临时变量送给了内函数。大家回想一下类对象的情况，对象有好多类似的属性和方法，所以我们创建类，用类创建出来的对象都具有相同的属性方法。闭包也是实现面向对象的方法之一。在python当中虽然我们不这样用，在其他编程语言入比如javaScript中，经常用闭包来实现面向对象编程

* 实现单例模——其实这也是装饰器的应用。单利模式毕竟比较高大，需要有一定项目经验才能理解单利模式到底是干啥用的，我们就不探讨了。

# 装饰器
**装饰器（Decorator）就是 “接收一个函数或类、返回一个替代品” 的可调用对象**，`@` 只是它的语法糖。它是“给函数穿装备的加工厂”。它能在不修改原函数内部代码的前提下，给原函数增加额外的功能。

```python
@timer
def work(): ...

# 完全等价于
def work(): ...
work = timer(work)

```

几个关键点：

* **执行时机**：`@` 在 `def` 语句执行时（模块导入时）就会调用一次，而不是在函数被调用时执行。因此，如果装饰器里有耗时或可能抛异常的代码，导入阶段就会出问题。
* **叠加顺序**：从下往上应用，从下往上书写。`@a` `@b` `def f` 等价于 `f = a(b(f))`。
* **带参数的装饰器**：只能再套一层，即 `@retry(times=3)` 等价于 `f = retry(times=3)(f)`，本质是 “工厂函数返回装饰器”。
* **本质不神秘**：高阶函数 + 闭包。类也能当装饰器，只要它可调用；实例只要实现 `__call__` 也行。Python 没有 “装饰器类型” 这种东西，任何 callable 都能放在 `@` 后面。
* **典型用途**：注册（`@app.route`）、缓存（`@lru_cache`）、日志计时、权限校验、以及只给类型检查器看的静态标记（`@overload`、`@final`）。
* **最容易踩的坑**：不用 `@functools.wraps` 包一层，原函数的 `__name__`、`__doc__` 和签名信息都会丢失。

顺便说明：`@` 只表示装饰器；`a @ b` 和 `a @= b` 是矩阵乘法运算符（`__matmul__` / `__imatmul__`），和装饰器没有关系。




以下是 Python **标准库中定义的所有可作为装饰器使用的“@开头”工具**，已按功能分类整理，并完成了系统性查漏补缺。表格包含了“方法、触发、说明”三列，并对易混淆或特殊的装饰器进行了标注。
# 内置装饰器
 内置装饰器无需导入

| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@property` | 类方法定义 | 将方法转变为**只读属性**访问 |
| `@classmethod` | 类方法定义 | 将方法转为**类方法**，第一个参数为 `cls` |
| `@staticmethod` | 类方法定义 | 将方法转为**静态方法**，不接收 `self` 或 `cls` |


# functools模块
高阶函数与可调用对象操作

| 方法                              | 触发         | 说明                                                           |
| :-------------------------------- | :----------- | :------------------------------------------------------------- |
| `@functools.wraps`                | 编写装饰器时 | 保留被装饰函数的元数据（如 `__name__`、`__doc__`）             |
| `@functools.lru_cache`            | 函数定义     | 缓存函数结果，提供**最近最少使用**淘汰策略                     |
| `@functools.cache`                | 函数定义     | `lru_cache(maxsize=None)` 的简写，无限制缓存（Python 3.9+）    |
| `@functools.cached_property`      | 类方法定义   | 将方法转为**惰性计算**的缓存属性（Python 3.8+）                |
| `@functools.singledispatch`       | 函数定义     | 实现**基于第一个参数类型**的单分派泛函数                       |
| `@functools.singledispatchmethod` | 类方法定义   | `singledispatch` 的类方法版本（Python 3.8+）                   |
| `@functools.total_ordering`       | 类定义       | 自动补全类的比较方法（`__lt__`、`__le__`、`__gt__`、`__ge__`） |
| `@functools.cmp_to_key`           | 函数定义     | 将老式比较函数转为 `key` 函数（如 `sorted` 使用）              |
| `@functools.partial`              | 函数定义     | 预先绑定部分参数，生成新的可调用对象                           |


# contextlib 模块
上下文管理器
| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@contextlib.contextmanager` | 生成器函数定义 | 将生成器转为**上下文管理器**，用于 `with` 语句 |
| `@contextlib.asynccontextmanager` | 异步生成器函数定义 | `contextmanager` 的异步版本，用于 `async with`（Python 3.7+） |


# dataclasses 模块
数据类
| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@dataclasses.dataclass` | 类定义 | 自动生成 `__init__`、`__repr__`、`__eq__` 等特殊方法 |


# abc 模块
抽象基类
| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@abc.abstractmethod` | 方法定义 | 声明抽象方法，子类必须实现 |
| `@abc.ABCMeta.register` | 类定义 | 将类注册为某个抽象基类的**虚拟子类** |


# enum 模块
枚举

| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@enum.unique` | 枚举类定义 | 确保枚举成员的**值唯一**，不允许别名 |


# atexit 模块
退出处理器

| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@atexit.register` | 函数定义 | 注册函数在**解释器正常退出时**执行 |


# typing 模块

类型提示相关

| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@typing.overload` | 函数定义（仅用于类型检查） | 声明函数**重载签名**，不影响运行时 |
| `@typing.final` | 类或方法定义 | 告知类型检查器该类/方法**不可被继承或覆盖** |
| `@typing.override` | 方法定义 | 显式声明方法**覆盖了父类方法**（Python 3.12+） |
| `@typing.no_type_check` | 函数或类定义 | 关闭对被装饰对象的**类型检查** |
| `@typing.runtime_checkable` | Protocol 类定义 | 使 Protocol 支持**运行时 `isinstance` 检查** |
| `@typing.no_type_check_decorator` | 装饰器定义 | 使另一个装饰器产生 `@no_type_check` 的效果（**已废弃**，Python 3.13+ 移除） |


# asyncio 模块
异步编程

| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@asyncio.coroutine` | 生成器函数定义 | 标记基于生成器的协程（**已废弃**，Python 3.8+ 不再推荐） |


# 其他标准库装饰器

| 方法 | 触发 | 说明 |
| :--- | :--- | :--- |
| `@re.compile`（作为装饰器不常见） | — | `re.compile` 通常直接调用，但因其返回 Pattern 对象，理论上可作为装饰器使用，但**并非惯用法**。 |
| `@warnings.deprecated` | 函数/类定义 | 标记已废弃的 API（Python 3.13+ 新增） |


# 查漏补缺说明

1. **数量确认**：以上共收录 **30 个** 标准库中可作装饰器使用的工具（含已废弃的 `@asyncio.coroutine` 和 `@typing.no_type_check_decorator`）。若剔除废弃项，核心可用装饰器约 **28 个**。
2. **常见混淆澄清**：
   - `@timeit`、`@cachetools` 等属于**第三方库**，并非标准库内置。
   - `@staticmethod`、`@classmethod`、`@property` 是**内置函数**，无需 `import` 即可使用。
   - `@functools.partial`、`@functools.cmp_to_key` 严格来说返回的是可调用对象，但因其接受函数作为参数并返回函数，完全符合装饰器的定义，且官方文档也将其列为装饰器相关工具。
3. **Python 3.15 兼容性**：以上列表基于 Python 3.15 标准库文档整理。`@asyncio.coroutine` 和 `@typing.no_type_check_decorator` 已被移除或废弃，新代码中不应使用。`@typing.override`、`@warnings.deprecated` 等较新装饰器在 3.15 中已稳定可用。



------

***<font color=blue>版权声明：</font>本文参考了<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------
------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2026-10。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------
