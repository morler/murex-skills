# Murex 内建命令参考

来源：`docs/commands/*.md`（v7.4）。全部 122 个命令可用 `builtins` 列出，任一命令手册用 `murex-docs <命令>`（别名 `help`）查看。未列出的外部命令按 `exec` 处理。

## 语言与控制流

| 命令 | 用法 | 说明 |
| --- | --- | --- |
| `if` | `if { cond } then { } else { }` | `then`/`else` 可省略；支持方法形式 `cmd -> if { }`、否定 `!if` |
| `switch` | `switch [value] { case x { } default { } }` | 按值匹配用 `case`，按布尔用 `if`；`case` 与后续片段之间必须换行或写 `then` |
| `foreach` | `<stdin> -> foreach var { }` | 数组迭代；`--jmap`、`--step n`、`--parallel n` |
| `formap` | `<stdin> -> formap key value { }` | 映射迭代；`--jmap` 生成 JSON map |
| `while` | `while { cond } { }` / `!while` | 也可省略条件块，用块内命令的退出码 |
| `for` | `for {$i=1; $i<6; $i++} { }` | C 风格三段式 |
| `function` | `function name (a: int) { }` | 公共函数；`!function name` 删除 |
| `private` | `private name { }` | 模块内私有函数 |
| `alias` | `alias ll=ls -l` | 参数按裸命令拆分；`!alias ll` 删除 |
| `set` / `global` / `export` | `set int age=30` | 局部/全局/环境变量；`!set name` 删除 |
| `and` / `or` | `if { and { ... } { ... } } then { }` | 多代码块逻辑；不设置退出码 |
| `break` / `continue` / `return` | `break foreach` | `break`/`continue` 必须带块名 |
| `true` / `false` / `null` | `true` | 返回布尔/空值 |
| `expr` | `expr 2+2`、`expr 1+1==2` | 强制以表达式求值 |
| `exit` | `exit 1` | 退出整个 shell（不是只退出函数） |
| `exitnum` | `exitnum` | 上一条命令的退出码 |
| `cast` | `<stdin> -> cast json` | 改类型注解 |
| `get-type` | `get-type \$var`、`get-type stdin` | 查类型 |
| `is-null` | `is-null foo bar` | 判断变量是否未定义/null |
| `args` | `args var_name { json }` | 脚本/函数参数解析 |
| `murex-parser` | `murex-parser <file>` | 只解析不执行，调试语法 |
| `source` | `source file.mx`、`. file.mx` | 载入代码 |

```murex
if { g app.json } then { out exists } else { out missing }
switch $USER {
case "root" { out admin }
default    { out user }
}
%[1..3] -> foreach i { out $i }
%{a: 1, b: 2} -> formap k v { out "$k=$v" }
for {$i=1; $i<4; $i++} { out $i }
```

## 错误处理

| 命令 | 用法 |
| --- | --- |
| `try` | `try { ... } catch { ... }`；只检查管道最后一条命令 |
| `trypipe` | `trypipe { ... }`；检查管道每条命令（串行） |
| `tryerr` | 同 `try`，但 stderr 字节多于 stdout 也算失败 |
| `trypipeerr` | 同 `trypipe`，并检查 stderr |
| `catch` | 配合 `try`；`!catch` 在无错误时执行 |
| `unsafe` | `unsafe { ... }`；块内错误一律返回 0 |
| `runmode` | `runmode trypipe function`；必须是块内第一条命令 |

```murex
try {
    exec false
}
catch {
    out "caught failure"
}
unsafe { exec false }
out "still running"
```

## 输入输出

| 命令 | 用法 |
| --- | --- |
| `out` / `echo` | `out "text"`；带换行，输出 str |
| `err` | `err "text"`；写 stderr |
| `tout` | `tout json %{a: 1}`；指定类型，不带换行 |
| `read` | `read "Prompt: " name`；脚本用 `read --prompt --variable --default --mask` |
| `pt` | `... -> pt`；管道遥测 |
| `debug` | `... -> debug`；输出进程与类型元数据 |
| `pretty` | `... -> pretty`；格式化 JSON 等文档 |
| `open` | `open file.json`；按类型打开文件/URL |
| `tmp` | `... -> tmp [ext]`；写入临时文件并返回路径 |
| `get` / `post` / `getfile` | HTTP 请求；`get` 返回 `{Status, Headers, Body}` |
| `pipe` | `pipe name` / `!pipe name`；命名管道 |
| `fanout` | 实验性，多路复制 stdin |
| `format` | `... -> format yaml` | 重新编码为另一数据类型（与 `cast` 不同） |
| `null`（文件名 devnull） | `... -> null` | 丢弃 stdin；更惯用写法是 `out <null> ...` |
| `!`（not-func） | `... -> !` | 作为管道方法把上一条的退出码/布尔值取反；不能写成 `!true` |

## 数组与映射

| 命令 | 用法 | 示例结果 |
| --- | --- | --- |
| `a` | `a [1..5]`、`a 0[1..3]` | 流式列表 |
| `ja` | `ja [Mon..Wed]` | JSON 数组（元素为字符串） |
| `ta` | `ta yaml [1..3]` | 指定类型的数组 |
| `count` | `<stdin> -> count` | 元素数；`--unique`、`--sum`、`--bytes`、`--runes`、`--duplications` |
| `append` / `prepend` | `... -> append x` | 末尾/开头加元素 |
| `prefix` / `suffix` | `... -> prefix pre` | 每项加前后缀 |
| `msort` | `... -> msort` | 排序（类型感知） |
| `mtac` | `... -> mtac` | 反转 |
| `mjoin` | `... -> mjoin ,` | 用分隔符拼成字符串 |
| `match` | `... -> match b`、`!match b` | 精确匹配元素 |
| `regexp` | `... -> regexp m/pat/` | `m` 匹配、`!regexp` 排除、`f` 提取捕获、`s` 替换、`M` 保留表头；模式区分大小写 |
| `tabulate` | `... -> tabulate --map [--key-value] [--separator re]` | 把文本表格解析为 JSON 表/映射 |
| `addheading` | `... -> addheading col1 col2` | 给表格（jsonl 行数组）加表头 |
| `jsplit` | `out "a,b" -> jsplit ,` | 拆成 JSON 数组 |
| `map` | `map { keys } { values }` | 由两个块构造 map |
| `2darray` | `2darray { code-block } { code-block } ...` | 由多个代码块构造二维数组（常配合 `set json var` 保存的表格） |
| `struct-keys` | `... -> struct-keys [depth]` | 列出所有键路径（必须从管道读入） |
| `alter` | `... -> alter /path value` | 修改结构并输出新值；路径可进数组（`/0`、`/a/0`）；输入须是管道上的结构化数据；`<~` 为合并赋值 |

```murex
ja [monday..friday] -> regexp 'm/(mon|fri)/'   # 小写输入
ja [monday..friday] -> regexp 'f/^(mon|fri)/'
%[c a b] -> msort -> mjoin ,
%{a: 1, b: 2} -> [ a ]
%[1..10] -> count
```

## 字符串

| 命令 | 用法 |
| --- | --- |
| `left` / `right` | `... -> left 3`；负数从另一端计 |
| `list.case` | `... -> list.case upper` 等 |
| `escape` | `escape` / `!escape` 引号转义 |
| `esccli` | 生成可粘贴的命令行 |
| `eschtml` / `escurl` | HTML / URL 编解码 |
| `key-code` | 按键的 ASCII/ANSI 序列 |
| `datetime` | `datetime --in "{now}" --out "{unix}"` |
| `round` | `round 2` 按精度取整 |
| `rand` | 随机序列 |

## 文件系统

| 命令 | 用法 |
| --- | --- |
| `g` | `g '*.txt'`、`!g '*.tmp'`；glob |
| `rx` | `rx '\.md$'`；当前目录正则匹配 |
| `f` | `f +f`、`f +d`、`f +fd -s`；按类型过滤 |
| `cd` | `cd /path` |
| `lockfile` | `lockfile lock/unlock/wait/path name`；锁文件在 `$TMPDIR/murex*/name.lockfile` |
| `open-image` | 终端渲染图片（需终端支持） |
| `tmp` | 临时文件 |

```murex
rm @{g '*.tmp' | f +f}          # 注意：无匹配时 g 报错
if { g Makefile } then { out yes }
ls @{rx '\.(go|md)$'}
```

## 进程与作业

| 命令 | 用法 |
| --- | --- |
| `exec` / `command` | `exec git status`；未命中内建时自动使用 |
| `bg` / `fg` | `bg { sleep 5 }`、`fg <fid>` |
| `fid-list` / `jobs` | 列出会话内函数与进程 |
| `fid-kill` / `fid-killall` | 终止单个/全部 |
| `signal` | 发送信号 |
| `which` / `type` | 查命令来源/类型 |
| `fexec` | 绕过优先级直接运行函数/内建 |
| `time` | 计时执行 |
| `os` / `cpuarch` / `cpucount` | 系统信息 |
| `bexists` | 检查内建是否存在 |
| `murex-update-exe-list` | 重新扫描 `$PATH` |

## Shell 管理与帮助

| 命令 | 用法 |
| --- | --- |
| `config` | `config get/set/eval/default/define` |
| `runtime` | `runtime --functions`、`--aliases`、`--builtins`、`--marshallers` 等 |
| `builtins` | 列出内建（`runtime --builtins` 的别名） |
| `murex-docs` / `help` | `murex-docs foreach`；`--summary`、`--docs` |
| `event` | `event onSecondsElapsed name=60 { }`；`!event` 删除 |
| `autocomplete` | 定义补全 |
| `summary` | 命令摘要提示 |
| `man-summary` / `man-get-flags` | 解析 man 手册 |
| `history` | 命令历史 |
| `murex-package` | 模块/包管理 |
| `version` | 版本 |
| `test` | 单元测试框架（见 scripting.md） |
| `method` | 定义方法支持的类型 |
| `openagent` | 定义 `open` 处理器 |

## 已弃用 / 移除（不要把新代码写成这些）

| 命令 | 状态 |
| --- | --- |
| `die` | 弃用（用 `exit 1`） |
| `let` | 7.0 移除（用表达式赋值） |
| `tread` | 7.x 移除（用 `read --datatype`） |
| `?>` / `? ` 管道 | 8.0 移除 |
| `equ` | 弃用（用 `==`） |
| `brace quote (func)` | 弃用（用 `%` 或 `out`） |
