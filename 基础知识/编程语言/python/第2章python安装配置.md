---
title: 第2章python安装配置
tags: python
---

------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.14.3，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------

# 1 python相关网站
* Python官网：<https://www.python.org/>
* Python文档下载地址：<https://www.python.org/doc/>
* Python安装包下载地址:<https://www.python.org/downloads/>
* Python源码下载地址：<https://www.python.org/downloads/source/>

# 2 安装python
python支持很多平台，包括
* Unix (Solaris, Linux, FreeBSD, AIX, HP/UX, SunOS, IRIX, 等等。)
* Win 9x/NT/2000
* Macintosh (Intel, PPC, 68K)
* OS/2
* DOS (多个DOS版本)
* PalmOS
* Nokia 移动手机
* Windows CE
* Acorn/RISC OS
* BeOS
* Amiga
* VMS/OpenVMS
* QNX
* VxWorks
* Psion
* Python 同样可以移植到 Java 和 .NET 虚拟机上。

Python已经被移植在许多平台上（经过改动使它能够工作在不同平台上）。您需要下载适用于您使用平台的二进制代码，然后安装Python。

如果您平台的二进制代码是不可用的，你需要使用C编译器手动编译源代码。手编译的源代码，功能上有更多的选择性， 为python安装提供了更多的灵活性。

## 2.1 windows平台

*  下载python安装包，[Windows x86-64 executable installer](https://www.python.org/downloads/windows/)
*  双击 python-版本号-amd64.exe 可执行文件。
*  勾选“install launcher for all users”
*  勾选“add python to PATH”，否则安装完成后要设置环境变量。
*  选择“Cusomize installation”。
*  勾选要安装的功能，建议全选。
*  点击“next”，勾选需要的高级选项，设置安装路径。建议不要装在系统目录下。
*  点击“install”，开始安装安装完毕后，点击“close”。
*  在cmd窗口中输入python，测试是否安装成功。

## 2.2 Linux平台（Ubuntu）
### 2.2.1 从在线仓库安装
```
$sudo apt update
$sudo apt install python
$sudo apt install python3 
```
### 2.2.2 从源码安装
```sh
#安装依赖项
$sudo apt install build-essential checkinstall
$sudo apt install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev

#下载源码，也可使用浏览器下载
$wget http://www.python.org/ftp/python/3.6.0/Python-3.6.0.tar.xz

#解压缩
$tar xvf Python-3.6.0.tar.xz

#现在cd进入源目录
$cd Python-3.6.0/

#设置编译选项
$./configure

#编译，安装。有两种方式：
#第一种，不覆盖系统自带python
$sudo make altinstall  #altinstall选项跳过创建符号链接，所以/usr/bin/python仍然指向旧版本的Python，保证Ubuntu系统将不会中断。
#第二种，覆盖原来的python
$make
$make install

```
## 2.3 MAC平台
最近的Macs系统都自带有Python环境，你也可以在 <https://www.python.org/downloads/mac-osx/>下载最新版安装。


# 3 设置环境变量

环境变量中是由操作系统维护的一个命名的字符串。这些变量包含可用的命令行解释器和其他程序的信息。Unix或Windows中路径变量为PATH（UNIX区分大小写，Windows不区分大小写）。当可执行程序不在PATH中时，就需要设置环境变量PATH。

## 3.1.1 Unix/Linux平台
```sh
#在 csh shell
setenv PATH "$PATH:/usr/local/bin/python" 

#在 bash shell (Linux):
export PATH="$PATH:/usr/local/bin/python" 

#在 sh 或者 ksh shell: 
PATH="$PATH:/usr/local/bin/python" 

#注意: /usr/local/bin/python 是 Python 的安装目录。
```
## 3.1.2 windows平台

* 第一种方式：在命令行输入`path=%path%;python安装路径`
* 第二种方式：在GUI中设置
 * 右键点击"计算机"，然后点击"属性"
 * 然后点击"高级系统设置"
 * 选择"系统变量"窗口下面的"Path",双击即可！
 * 然后在"Path"行，添加python安装路径，路径直接用分号";"隔开
 



# 4 运行python

## 4.1 交互命令或脚本
```sh
$ python  [opntion]      #Unix/Linux 
>>>command

#或者 

$ python [opntion]  script.py   #Unix/Linux 

#或者
./script.py

#注意：在直接执行脚本时，请检查脚本是否有可执行权限。
```
## 4.2 集成开发环境
* PyCharm——PyCharm 是由 JetBrains 打造的一款 Python IDE，支持 macOS、 Windows、 Linux 系统。PyCharm 功能 : 调试、语法高亮、Project管理、代码跳转、智能提示、自动完成、单元测试、版本控制……PyCharm 下载地址 : <https://www.jetbrains.com/pycharm/download/>


* IDLE——IDLE是第一个用于Python的Unix IDE。

* PythonWin——PythonWin是Python的第一个Windows图形用户界面，是具有GUI的IDE。

* Macintosh——PythonWin是Mac版本的Python的IDLE。

# 5 man手册
## 名字
python  一种解释型、交互式、面向对象的编程语言

## 概览 
```
 python [ -B ] [ -b ] [ -d ] [ -E ] [ -h ] [ -i ] [ -I ]
        [ -m module-name ] [ -q ] [ -R ] [ -O ] [ -OO ] [ -P ] [ -s ] [ -S ] [ -u ]
        [ -v ] [ -V ] [ -W argument ] [ -x ] [ -X option ] [ -?  ]
        [ --check-hash-based-pycs default | always | never ]
        [ --help ] [ --help-env ] [ --help-xoptions ] [ --help-all ]
        [ -c command | script | - ] [ arguments ]

```
## 描述

Python 是一门解释型、交互式、面向对象的编程语言，兼具强大的能力与简洁清晰的语法。若想要学习使用 Python 编程，可参阅 Python 教程。Python 库参考手册记录了内置或标准的类型、常量、函数以及模块。最后，Python 参考手册会（可能过于详尽地）描述这门核心语言的语法与语义。

（这些文档可通过下文的[互联网资源](#internet_resources)获取；它们也可能已经安装在你的系统中。）

你可以使用 C 或 C++ 编写自定义模块，以此扩展 Python 的基础能力。在大多数系统上，这类模块支持动态加载。Python 也可以作为扩展语言，嵌入到已有应用程序中使用。相关提示请查阅内部文档。

你可以运行 `pydoc` 程序，查看已安装的 Python 模块和软件包的文档。

## 命令行选项
- <font color=darkcyan>-B</font >
    导入模块时不写入 <u>.pyc</u> 文件。另见 <u>PYTHONDONTWRITEBYTECODE</u>。

- <font color=darkcyan>-b</font >
    对 <u>str(bytes_instance)</u>、<u>str(bytearray_instance)</u> 调用，以及 <u>bytes</u>／<u>bytearray</u> 与 <u>str</u> 的比较发出警告。（<u>-bb</u>：发出错误）

- <font color=darkcyan>-c</font > command
    指定要执行的命令（见下一节）。该选项会终止选项列表，其后的选项都作为参数传给该命令。

- <font color=darkcyan>--check-hash-based-pycs</font > mode
    配置 Python 如何判定基于哈希的 <u>.pyc</u> 文件是否仍为最新。

- <font color=darkcyan>-d</font >
    打开解析器调试输出（仅供专家使用，是否可用取决于编译选项）。

- <font color=darkcyan>-E</font >
    忽略 <u>PYTHONPATH</u>、<u>PYTHONHOME</u> 等会改变解释器行为的环境变量。

- <font color=darkcyan>-h</font >, <font color=darkcyan>-?</font >, <font color=darkcyan>--help</font >
    打印解释器可执行文件的用法说明并退出。

- <font color=darkcyan>--help-env</font >
    打印 Python 专有环境变量的帮助信息并退出。

- <font color=darkcyan>--help-xoptions</font >
    打印与实现相关的 <u>-X</u> 选项帮助信息并退出。

- <font color=darkcyan>--help-all</font >
    打印完整的用法信息并退出。

- <font color=darkcyan>-i</font >
    当以脚本作为第一个参数、或使用了 <u>-c</u> 选项时，在执行完脚本或命令后进入交互模式。此模式不读取 <u>\$PYTHONSTARTUP</u> 文件。当脚本抛出异常时，可用它检查全局变量或堆栈回溯。

- <font color=darkcyan>-I</font >
    以隔离模式运行 Python。该模式同时隐含启用 <u>-E</u>、<u>-P</u> 和 <u>-s</u>。隔离模式下，<u>sys.path</u> 既不包含脚本所在目录，也不包含用户的 <u>site-packages</u> 目录；所有 <u>PYTHON\*</u> 环境变量同样被忽略。还可能施加更多限制，以防用户注入恶意代码。

- <font color=darkcyan>-m</font > module-name
    在 <u>sys.path</u> 中查找指定名称的模块，并把对应的 <u>.py</u> 文件当作脚本运行。该选项会终止选项列表，其后的选项都作为参数传给该模块。

- <font color=darkcyan>-O</font >
    删除 <u>assert</u> 语句以及所有以 <u>__debug__</u> 取值为条件的代码；编译（字节码）文件的文件名会在 <u>.pyc</u> 扩展名前加上 <u>.opt-1</u> 标记。

- <font color=darkcyan>-OO</font >
    在 <u>-O</u> 的基础上进一步丢弃文档字符串；编译（字节码）文件的文件名会在 <u>.pyc</u> 扩展名前加上 <u>.opt-2</u> 标记。

- <font color=darkcyan>-P</font >
    不自动把可能存在风险的路径（如当前目录、脚本所在目录或空字符串）前置到 <u>sys.path</u>。另见 <u>PYTHONSAFEPATH</u> 环境变量。

- <font color=darkcyan>-q</font >
    不打印版本号与版权信息。这类信息在非交互模式下本就会被抑制。

- <font color=darkcyan>-R</font >
    启用哈希随机化。由于哈希随机化默认已开启，该选项仅在 <u>PYTHONHASHSEED</u> 环境变量被设为 <u>0</u> 时才有效。

- <font color=darkcyan>-s</font >
    不把用户 site 目录加入 <u>sys.path</u>。

- <font color=darkcyan>-S</font >
    禁止导入 <u>site</u> 模块，并禁用由此产生的、针对 <u>sys.path</u> 的 site 相关操作。即使稍后显式导入 <u>site</u>，这些操作同样被禁用。

- <font color=darkcyan>-u</font >
    强制 <u>stdout</u> 与 <u>stderr</u> 流不使用缓冲。该选项对 <u>stdin</u> 流无效。

- <font color=darkcyan>-v</font >
    每初始化一个模块就打印一条信息，显示其加载来源（文件名或内置模块）。指定两次时，会为查找模块过程中检查的每个文件打印信息。退出时还会输出模块清理的相关信息。

- <font color=darkcyan>-V</font >, <font color=darkcyan>--version</font >
    打印该可执行文件的 Python 版本号并退出。指定两次时，会打印更详细的构建信息。

- <font color=darkcyan>-W</font > argument
    警告控制。Python 的警告机制默认把警告消息输出到 <u>sys.stderr</u>。

    最简单的用法是把某个动作无条件作用于进程发出的全部警告（包括默认本会被忽略的那些）：

    ```
    -Wdefault  # 每个调用位置警告一次
    -Werror    # 转换为异常
    -Walways   # 每次出现都警告
    -Wall      # 等同于 -Walways
    -Wmodule   # 每个调用模块警告一次
    -Wonce     # 每个 Python 进程警告一次
    -Wignore   # 从不警告
    ```

    动作名称可按需缩写，解释器会将其解析为对应的完整动作名。例如 <u>-Wi</u> 与 <u>-Wignore</u> 等价。

    argument 的完整形式为：<u>action:message:category:module:lineno</u>

    各字段为空表示匹配任意值；末尾的空字段可以省略。例如 `-W ignore::DeprecationWarning` 会忽略所有 <u>DeprecationWarning</u> 警告。

    其中 action 字段的含义同前，但它只作用于与其余字段匹配上的警告。

    message 字段必须与打印出来的完整警告消息匹配；该匹配不区分大小写。

    category 字段匹配警告类别（如 <u>DeprecationWarning</u>）。该字段必须是类名；匹配时会判断消息的实际警告类别是否为所指定类别的子类。

    module 字段匹配（完全限定的）模块名；该匹配区分大小写。

    lineno 字段匹配行号，其中 <u>0</u> 可匹配任意行号，因此等同于省略该字段。

    可同时给出多个 <u>-W</u> 选项；若一条警告同时匹配多个选项，则以最后一个匹配选项对应的动作为准。无效的 <u>-W</u> 选项会被忽略（不过在第一次发出警告时，会顺带打印一条提示该选项无效的警告消息）。

    此外，警告也可通过 <u>PYTHONWARNINGS</u> 环境变量控制，或在 Python 程序内部借助 <u>warnings</u> 模块控制。例如可用 `warnings.filterwarnings()` 函数对警告消息施加正则表达式匹配。

- <font color=darkcyan>-X</font > option
    设置与实现相关的选项。可用选项如下：

    - <font color=darkcyan>-X</font > cpu_count=N
        覆盖 `os.cpu_count()` 的返回值。<u>-X cpu_count=default</u> 可取消覆盖。另见 <u>PYTHON_CPU_COUNT</u>。

    - <font color=darkcyan>-X</font > dev
        启用 CPython 的“开发模式”，引入额外的运行时检查——这些检查开销太大，不宜默认启用。若代码本身正确，其输出并不会比默认模式更冗长：只有在检测到问题时才会产生新的警告。开发模式的效果包括：

        - 添加默认警告过滤器，相当于 <u>-W default</u>。
        - 在内存分配器上安装调试钩子：参见 `PyMem_SetupDebugHooks()` C 函数。
        - 启用 <u>faulthandler</u> 模块，以便在崩溃时转储 Python 回溯。
        - 启用 <u>asyncio</u> 调试模式。
        - 将 <u>sys.flags</u> 的 <u>dev_mode</u> 属性设为 <u>True</u>。
        - <u>io.IOBase</u> 析构函数会记录 <u>close()</u> 抛出的异常。

    - <font color=darkcyan>-X</font > importtime
        显示每次导入的耗时，包括模块名、累计时间（含嵌套导入）和自身耗时（不含嵌套导入）。注意：在多线程应用中其输出可能错乱。典型用法为 `python3 -X importtime -c 'import asyncio'`。

        <u>-X importtime=2</u> 会输出额外信息，标出某个被导入的模块此前是否已加载。这类情况下，<u>cached</u> 字样会同时出现在两个时间列中。

    - <font color=darkcyan>-X</font > faulthandler
        启用 <u>faulthandler</u>。

    - <font color=darkcyan>-X</font > frozen_modules=\[on\|off\]
        指定是否使用冻结模块。默认值为 <u>"on"</u>（若运行的是本地构建版本，则为 <u>"off"</u>）。

    - <font color=darkcyan>-X</font > gil=\[0\|1\]
        启用（<u>1</u>）或禁用（<u>0</u>）GIL。另见 <u>PYTHON_GIL</u>。仅在以 <u>--disable-gil</u> 配置的构建中可用。

    - <font color=darkcyan>-X</font > int_max_str_digits=number
        限制 <u>int</u> 与 <u>str</u> 相互转换的位数（<u>int\<->str</u> 转换）。这有助于在解析不可信数据时避免拒绝服务攻击。默认值为 <u>sys.int_info.default_max_str_digits</u>，设为 <u>0</u> 表示禁用。

    - <font color=darkcyan>-X</font > no_debug_ranges
        禁止在代码对象的每条指令中附带额外的位置信息映射表（结束行号、起始列偏移与结束列偏移）。当希望得到更小的代码对象和 <u>pyc</u> 文件，或在解释器显示回溯时抑制额外的可视化位置提示，该选项很有用。

    - <font color=darkcyan>-X</font > perf
        支持 Linux 的 <u>perf</u> 性能剖析器。另见 <u>PYTHONPERFSUPPORT=1</u>。

    - <font color=darkcyan>-X</font > perf_jit
        支持带 DWARF 信息的 Linux <u>perf</u> 性能剖析器。另见 <u>PYTHON_PERF_JIT_SUPPORT=1</u>。

    - <font color=darkcyan>-X</font > presite=MOD
        在 <u>site</u> 之前先导入此模块。另见 <u>PYTHON_PRESITE</u>。此选项仅在调试构建中可用。

    - <font color=darkcyan>-X</font > pycache_prefix=PATH
        允许把 <u>.pyc</u> 文件写入以指定目录为根的另一个并行目录树，而不是写入代码所在目录树。

    - <font color=darkcyan>-X</font > showrefcount
        在程序结束或交互式解释器每执行完一条语句时，输出总引用计数和已使用的内存块数。此功能仅在调试构建中可用。

    - <font color=darkcyan>-X</font > tracemalloc
        使用 <u>tracemalloc</u> 模块开始跟踪 Python 的内存分配。默认情况下，每条跟踪记录的回溯中只保存最近一帧。使用 <u>-X tracemalloc=NFRAME</u> 可按 <u>NFRAME</u> 帧的回溯上限开始跟踪。

    - <font color=darkcyan>-X</font > utf8
        为操作系统接口启用 UTF-8 模式，覆盖默认的随区域设置变化的模式。<u>-X utf8=0</u> 会显式禁用 UTF-8 模式（即使它本会自动启用）。更多细节参见 <u>PYTHONUTF8</u>。

    - <font color=darkcyan>-X</font > warn_default_encoding
        针对 <u>'encoding=None'</u> 启用按需开启的 <u>EncodingWarning</u>。

- <font color=darkcyan>-x</font >
    跳过源代码的第一行。此选项仅用于兼容某个 DOS 特有的 hack。警告：错误信息中的行号会出现一位偏差！








------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.14.3，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------