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


------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.14.3，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------