---
title: 第16章python正则模块
tags: python
---

------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------

[TOC]

# 正则表达式语法
## 字符匹配
| 符号                                 | 含义                                                                                                                  |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `.`                                  | 任意单个字符（默认不匹配换行 `\n`；`re.DOTALL` 才匹配换行）                                                           |
| `\d`                                 | 数字 `[0-9]`                                                                                                          |
| `\D`                                 | 非数字                                                                                                                |
| `\w`                                 | 单词字符：字母、数字、下划线 `[a-zA-Z0-9_]`                                                                           |
| `\W`                                 | 非单词字符                                                                                                            |
| `\s`                                 | 空白：空格、tab、换行、回车、换页                                                                                     |
| `\S`                                 | 非空白                                                                                                                |
| `\`                                  | 转义符，把特殊符号还原字面量：`\.` `\*` `\(`                                                                          |
| `[...]`                              | 匹配其中任意一个；`[a-z]` 范围；集合内部很多元字符失去特殊含义                                                        |
| `[^...]`                             | 匹配不在其中的任意一个；`[a-z]` 范围；除了`\d \D \ s \S \w \W  \n \r \t \v \f \\ \] \-`集合内部很多元字符失去特殊含义 |
| `\a` `[\b]` `\n` `\t` `\r` `\f` `\v` | 控制字符：响铃、退格、换行、水平制表、回车、换页、垂直制表、                                                          |
| `\xhh` / `\ooo`                      | 两位十六进制 / 八进制                                                                                                 |
| `\uXXXX` / `\UXXXXXXXX`              | Unicode 码位                                                                                                          |
| `\N{NAME}`                           | 按 Unicode 名称                                                                                                       |
| `\\`                                 | 字面反斜杠                                                                                                            |
| `\1` `\2`                            | 反向引用第 n 组                                                                                                       |
| `\-` `\.` 等                         | 标点转义，等价字面                                                                                                    |


## 锚点

| 符号      | 含义                                      |
| --------- | ----------------------------------------- |
| `^`       | 行开头；`re.MULTILINE` 下每一行开头都生效 |
| `$`       | 行结尾；`re.MULTILINE` 每一行结尾生效     |
| `\A`      | 整个字符串开头，不受 MULTILINE 影响       |
| `\Z` `\z` | 整个字符串末尾，不受 MULTILINE 影响       |
| `\b`      | 单词边界（`\w` 和 `\W` 之间）             |
| `\B`      | 非单词边界                                |
## 数量
| 写法                    | 含义                                     |
| ----------------------- | ---------------------------------------- |
| `*`                     | 0 次或多次（贪婪）                       |
| `+`                     | 1 次或多次（贪婪）                       |
| `?`                     | 0 次或 1 次（贪婪）                      |
| `{m}`                   | 恰好 m 次                                |
| `{m,n}` `{m,}` `{,n}`   | m～n 次/至少m次/至多n次                  |
| `*?` `+?` `??` `{m,n}?` | 惰性（非贪婪），尽可能少匹配             |
| `*+` `++` `?+` `{m,n}+` | 占有型量词，匹配后不回溯（Python 3.11+） |
## 分组与捕获

| 写法            | 含义                                          |
| --------------- | --------------------------------------------- |
| `(...)`         | 捕获分组，后续 `group(1)` 获取；反向引用 `\1` |
| `(?:...)`       | 非捕获分组，只分组不保存结果                  |
| `(?P<name>...)` | 命名捕获分组，可以 `group("name")`            |
| `(?P=name)`     | 命名分组反向引用                              |
| `\1,\2...`      | 数字反向引用                                  |
| `(?#...)`       | 注释，里面内容不参与匹配                      |
| `(?>...)`       | 原子组，匹配后不回溯（3.11+）                 |
## 环式

| 写法       | 含义                                                         |
| ---------- | ------------------------------------------------------------ |
| `(?=...)`  | 正向先行：后面必须是这个内容                                 |
| `(?!...)`  | 负向先行：后面不能是这个内容                                 |
| `(?<=...)` | 正向后发：前面必须是这个内容（长度固定，部分版本支持不定长） |
| `(?<!...)` | 负向后发：前面不能是这个内容                                 |
## 选择、分支、选项
| 写法                  | 含义                                                 |
| --------------------- | ---------------------------------------------------- |
| `|`                   | 或，二选一，左边优先                                 |
| `(?(id/name)yes|no)`  | 条件匹配：如果对应分组匹配成功，走 yes 分支，否则 no |
| `(?aiLmsux)`          | 内嵌 flag                                            |
| `(?aiLmsux-imsx:...)` | 只对括号内生效的 flag                                |
# 标志
| flag | 简写 | 作用 |
| --- | --- | --- |
| `re.IGNORECASE` | `re.I` | 大小写不敏感 |
| `re.MULTILINE` | `re.M` | `^` `$` 匹配每行起止 |
| `re.DOTALL` | `re.S` | `.` 匹配换行符 |
| `re.VERBOSE` | `re.X` | 允许正则内换行、注释，空白忽略 |
| `re.ASCII` | `re.A` | `\w \d \s` 只匹配 ASCII |

# 正则表达式模块

## 模块方法

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `compile(pattern, flags=0)` | `Pattern` | 编译并缓存，缓存上限 512 条，`purge()` 可清 |
| `prefixmatch(pattern, string, flags=0)` | `Match` / `None` | **3.15 新增**，从字符串开头匹配，`match()` 的新名字 |
| `match(pattern, string, flags=0)` | `Match` / `None` | 与 `prefixmatch` 完全等价，3.15 起软废弃 |
| `fullmatch(pattern, string, flags=0)` | `Match` / `None` | 整个字符串必须全部匹配 |
| `search(pattern, string, flags=0)` | `Match` / `None` | 任意位置找第一个匹配 |
| `split(pattern, string, maxsplit=0, flags=0)` | `list` | 按模式切分，`maxsplit=0` 表示不限次数 |
| `findall(pattern, string, flags=0)` | `list` | 无组返回字符串列表；1 个组返回该组列表；多个组返回元组列表 |
| `finditer(pattern, string, flags=0)` | 迭代器 | 逐个产出 `Match`，大文本首选 |
| `sub(pattern, repl, string, count=0, flags=0)` | `str` | 替换，`count=0` 表示全换；`repl` 可为字符串或 callable |
| `subn(pattern, repl, string, count=0, flags=0)` | `(str, int)` | 同 `sub`，额外返回替换次数 |
| `escape(pattern)` | `str` | 转义元字符，3.7 起只转义真正特殊的字符 |
| `purge()` | `None` | 清空编译缓存 |

## Pattern对象

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `pattern` | 属性 | 编译时的原始模式字符串 |
| `flags` | 属性 | 编译标志，含隐式 `UNICODE` |
| `groups` | 属性 | 捕获组数量 |
| `groupindex` | 属性 | 命名组到组号的字典 |
| `search(string[, pos[, endpos]])` | 方法 | 在 `pos..endpos` 范围内搜第一个匹配 |
| `prefixmatch(string[, pos[, endpos]])` | 方法 | **3.15 新增**，从 `pos` 处开始匹配 |
| `match(string[, pos[, endpos]])` | 方法 | 与 `prefixmatch` 等价，软废弃 |
| `fullmatch(string[, pos[, endpos]])` | 方法 | 整个区间必须匹配 |
| `split(string, maxsplit=0)` | 方法 | 切分，捕获组会保留在结果里 |
| `findall(string)` | 方法 | 返回列表 |
| `finditer(string)` | 方法 | 返回 `Match` 迭代器 |
| `sub(repl, string, count=0)` | 方法 | 替换 |
| `subn(repl, string, count=0)` | 方法 | 替换并计数 |
| `scanner(string)` | 方法 | 未文档化的底层扫描器，不建议依赖 |
## Match对象

| 成员 | 类型 | 说明 |
| --- | --- | --- |
| `re` | 属性 | 产生该匹配的 `Pattern` |
| `string` | 属性 | 被匹配的原字符串 |
| `pos` / `endpos` | 属性 | 本次搜索的起止位置 |
| `lastindex` | 属性 | 最后一个匹配的捕获组号 |
| `lastgroup` | 属性 | 最后一个匹配的命名组名 |
| `regs` | 属性 | 所有组的 `(start, end)` 元组，`regs[0]` 是整体 |
| `group([n, ...])` | 方法 | 取组，`0` 为整体；传多个参数返回元组 |
| `groups(default=None)` | 方法 | 所有捕获组的元组，未参与匹配的填 `default` |
| `groupdict(default=None)` | 方法 | 命名组字典 |
| `start([n])` / `end([n])` / `span([n])` | 方法 | 组的位置、结束位置、区间 |
| `expand(template)` | 方法 | 用匹配结果展开替换模板 |
| `__getitem__(n)` | 方法 | `m[1]` 等价 `m.group(1)` |
# 标志

| 标志 | 简写 | 说明 |
| --- | --- | --- |
| `re.IGNORECASE` | `re.I` | 忽略大小写，受 Unicode 大小写规则影响 |
| `re.MULTILINE` | `re.M` | `^` / `$` 匹配每行首尾，而非整串首尾 |
| `re.DOTALL` | `re.S` | `.` 也匹配换行符 |
| `re.VERBOSE` | `re.X` | 忽略空白和 `#` 注释，可写多行正则 |
| `re.ASCII` | `re.A` | `\w` `\d` `\s` `\b` 只按 ASCII 判定 |
| `re.UNICODE` | `re.U` | str 模式默认开启，不能关闭 |
| `re.LOCALE` | `re.L` | 仅 bytes 模式，按当前 locale 判定 |
| `re.DEBUG` | — | 打印编译后的字节码，调试用 |
| `re.NOFLAG` | — | 值为 0，3.11+，显式表示 “无标志” |
| `re.RegexFlag` | — | `IntFlag` 枚举类型，可用位或组合 |
| `re.PatternError` | `re.error` | 3.13 改名，`error` 保留为别名 |


------

***<font color=blue>版权声明：</font>本文翻译自<font color=blue>《[python doc](https://docs.python.org/3/)》。</font>版本为V3.15，手册更新时间为2025-06。<font color=red>本文与原始文档采用相同的版权许可。</font><font color=blue>转载请注明出处！！！</font>***

------