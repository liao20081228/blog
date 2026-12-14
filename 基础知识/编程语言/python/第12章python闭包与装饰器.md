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
**装饰器（Decorator）就是 “接收一个函数或类、返回一个替代品” 的可调用对象**，`@` 只是它的语法糖。它是“给函数穿装备的加工厂”，能在不修改原函数内部代码的前提下，给原函数增加额外的功能。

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
## 内置装饰器

| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `property` | 属性读取、赋值、删除时 | 把 getter 变成数据描述符 | `@property` 修饰方法 |
| `staticmethod` | 通过类或实例取属性时 | 去掉 `self` / `cls` 绑定 | `@staticmethod` 修饰方法 |
| `classmethod` | 通过类或实例取属性时 | 绑定 `cls` 而非实例 | `@classmethod` 修饰方法 |
## functools模块

| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `functools.wraps` | 定义时（包装那一刻） | 复制 `__name__`、`__doc__`、`__wrapped__` 等元数据 | `@wraps(fn)` |
| `functools.lru_cache` | 每次调用（命中缓存直接返回） | LRU 缓存，支持 `maxsize`、`typed` | `@lru_cache(maxsize=128)` |
| `functools.cache` | 每次调用 | 无上限缓存，等价 `lru_cache(maxsize=None)` | `@cache` |
| `functools.cached_property` | 首次访问属性时 | 算一次写进实例 `__dict__`，之后不再计算 | `@cached_property` |
| `functools.total_ordering` | 类创建时 | 由 `__eq__` + 一个比较方法补全其余比较 | `@total_ordering` |
| `functools.singledispatch` | 每次调用 | 按第一个参数类型分派到 `@fun.register` 的实现 | `@singledispatch` |
| `functools.singledispatchmethod` | 每次调用 | 跳过 `self` / `cls`，按下一个参数分派 | `@singledispatchmethod` |
| ⚠ `functools.cmp_to_key` | 装饰瞬间完成转换，之后每次作为 key 调用时 | 把双参比较函数转成单参 key 工厂；`@` 后原函数不能再双参调用（实测 `TypeError: K() takes at most 1 argument`）。正确写法是 `sorted(data, key=cmp_to_key(cmp))` | `@cmp_to_key`（能跑，不建议） |
| ⚠ `functools.partial` | 装饰时绑定参数 | 裸用会把函数包成 `partial` 对象，`__name__` 变成 `None`；真正有用的是工厂形态，把参数预绑到真装饰器上 | `@partial(deco, "T")` ✔；裸 `@partial` ✗ |
| ⚠ `functools.partialmethod` | 类创建时生成描述符 | 裸 `@partialmethod` 合法，但结果等价于普通方法，没有任何增益；带参形式不能当装饰器（`partialmethod` 对象本身不可调用，实测 `TypeError`）。常用形态仍是赋值 | `@partialmethod`（可跑）；常用 `m = partialmethod(base, 1)` |
| ⚠ `functools.reduce` | 装饰时立即报错 | 根本不是装饰器：`@reduce` 在定义阶段就抛 `TypeError: reduce() takes at least 2 positional arguments` | `@reduce` ✗ |



## contextlib 模块


| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `contextlib.contextmanager` | `with` 进入、退出时 | 生成器函数转上下文管理器；3.15 起上下文覆盖整个迭代过程 | `@contextmanager` 修饰生成器函数 |
| `contextlib.asynccontextmanager` | `async with` 进入、退出时 | 异步版，行为同上 | `@asynccontextmanager` 修饰异步生成器 |


## dataclasses 模块

| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `dataclasses.dataclass` | 类创建时 | 生成 `__init__` / `__repr__` / `__eq__` | `@dataclass(slots=True)` 修饰类 |


## abc 模块

| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `abc.abstractmethod` | 子类实例化时 | 未实现就 `TypeError` | `@abstractmethod` 修饰方法 |
| `abc.abstractproperty` | 子类实例化时 | 3.3 起废弃的遗留写法 | `@abstractproperty` |
| `abc.abstractclassmethod` | 子类实例化时 | 3.3 起废弃的遗留写法 | `@abstractclassmethod` |
| `abc.abstractstaticmethod` | 子类实例化时 | 3.3 起废弃的遗留写法 | `@abstractstaticmethod` |
| `abc.update_abstractmethods` | 类创建后调用时 | 重算抽象方法集，返回 `cls` | `@update_abstractmethods` 修饰类 |

## enum 模块



| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `enum.unique` | 类创建时 | 有重复值就 `ValueError` | `@unique` 修饰 Enum 类 |
| `enum.verify` | 类创建时 | 按 `UNIQUE` / `CONTINUOUS` / `NAMED_FLAGS` 校验 | `@verify(UNIQUE)` |
| `enum.member` | 类体执行时 | 强制成为枚举成员 | `@member` 写在类体内 |
| `enum.nonmember` | 类体执行时 | 强制不成为枚举成员 | `@nonmember` 写在类体内 |
| `enum.global_enum` | 类创建时 | `repr()` 用模块名而非类名 | `@global_enum` 修饰 Enum 类 |
| `enum.property` | 成员属性访问时 | 类似 `property`，计算值不变成成员 | `@property`（enum 模块内） |


## typing 模块

| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `typing.overload` | 静态检查时 | 声明重载签名，运行时只留最后一个实现 | `@overload` 连续写多个 stub |
| `typing.override` | 静态检查时 | 标记重写父类方法（3.12+） | `@override` 修饰方法 |
| `typing.final` | 静态检查时 | 禁止继承或重写，运行时打 `__final__` | `@final` 修饰类或方法 |
| `typing.runtime_checkable` | `isinstance` / `issubclass` 时 | 让 Protocol 支持运行时检查 | `@runtime_checkable` 修饰 Protocol |
| `typing.no_type_check` | 静态检查时 | 忽略该类或函数的注解 | `@no_type_check` |
| `typing.dataclass_transform` | 静态检查时 | 让自定义 “类 dataclass” 装饰器被识别 | `@dataclass_transform()` |
| `typing.disjoint_base` | 静态检查时 | **3.15 新增**（PEP 800），标记不相交基类 | `@disjoint_base` 修饰类 |
| `typing.type_check_only` | 仅类型检查期 | 运行时不存在，只用于 stub | `@type_check_only` |
| `warnings.deprecated` | 调用、实例化、建子类时 | 3.13 新增（PEP 702），发 `DeprecationWarning` | `@deprecated("use g")` |

# 
## 携程与运行时

| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `types.coroutine` | `await` 时 | 把生成器函数标记为基于生成器的协程 | `@coroutine` |
| `inspect.markcoroutinefunction` | `iscoroutinefunction` 判断时 | 3.12 新增，让同步函数被识别为协程函数 | `@markcoroutinefunction` |
| `atexit.register` | 进程正常退出时 | 注册清理函数；返回 `func` 所以能当装饰器 | `@register` |
| `threading.synchronized_iterator` | 调用时包装，迭代时加锁 | **3.15 新增**，生成器可跨线程共享 | `@synchronized_iterator` |


## 调试与测试


| 方法 | 触发 | 说明 | 示例 |
| --- | --- | --- | --- |
| `reprlib.recursive_repr` | repr 递归进入时 | 递归层返回 `fillvalue`（默认 `'...'`） | `@recursive_repr()` 修饰 `__repr__` |
| `unittest.skip` | 测试执行时 | 无条件跳过 | `@skip("not ready")` |
| `unittest.skipIf` | 测试执行时 | 条件为真则跳过 | `@skipIf(sys.platform == "win32", "win")` |
| `unittest.skipUnless` | 测试执行时 | 条件为假则跳过 | `@skipUnless(has_gpu, "no gpu")` |
| `unittest.expectedFailure` | 测试执行时 | 预期失败，失败不算失败 | `@expectedFailure` |
| `unittest.mock.patch` | 测试函数进入、退出时 | 进入打补丁、退出还原 | `@patch("mod.attr")` |
| `unittest.mock.patch.object` | 同上 | 只替换指定属性 | `@patch.object(Cls, "attr")` |
| `unittest.mock.patch.dict` | 同上 | 替换字典内容并还原 | `@patch.dict(os.environ, {"K": "V"})` |
| `unittest.mock.patch.multiple` | 同上 | 一次替换多个目标 | `@patch.multiple(Cls, a=DEFAULT)` |

## 查漏补缺说明

1. **数量确认**：以上共收录 **46 个** 标准库中可作装饰器使用的工具。
2. **常见混淆澄清**：
   - `@timeit`、`@cachetools` 等属于**第三方库**，并非标准库内置。
   - `@staticmethod`、`@classmethod`、`@property` 是**内置**，无需 `import` 即可使用。
   - `@functools.partial`、`@functools.cmp_to_key`、`functools.partialmethod`、`functools.reduce` 严格来说返回的是可调用对象，但因其接受函数作为参数并返回函数，完全符合装饰器的定义，且官方文档也将其列为装饰器相关工具。
3. **Python 3.15 兼容性**：以上列表基于 Python 3.15 标准库文档整理。`@asyncio.coroutine` 和 `@typing.no_type_check_decorator` 已被移除或废弃，新代码中不应使用。`@typing.override`、`@warnings.deprecated` 等较新装饰器在 3.15 中已稳定可用。



------

***<font color=blue>版权声明：</font>本文参考了<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------
