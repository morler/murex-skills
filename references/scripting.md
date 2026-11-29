# Murex 脚本：控制流、函数、错误处理、测试与模块

来源：`docs/commands/{if,switch,foreach,formap,for,while,function,private,try,trypipe,catch,test,event,runmode}.md`、`docs/user-guide/{scoping,modules,schedulers}.md`，示例在 v7.4.2002 上验证。

## 控制流

### if

```murex
if { 条件 } then { ... } else { ... }
if { 条件 } { ... } { ... }          # then/else 可省略
!if { 条件 } then { ... }            # 取反
命令 -> if { ... } else { ... }      # 方法形式，按命令成功/失败判断
```

条件块的 stdout/stderr 不会流入外层管道，无需重定向到 null。

真值规则：退出码 >0 为 false，<0 为 true，等于 0 时看 stdout；stdout 为空或为 `0`、`false`、`no`、`off`、`null`、`fail`、`failed`、`disabled` 时为 false。

```murex
if { g somefile.txt } then { out "File exists" }
!if { g somefile.txt } then { out "File does not exist" }
if { 1 == 1 } then { out yes }
```

### switch

```murex
$value = "Tom"

switch $value {
case "Tom"   { out "Hi Tom" }
case "Dick"  then { out "Hi Dick" }
default      { out "unknown" }
}
```

- 按值匹配用 `case`；按布尔状态用 `if`。
- **每个 case 必须独占一行**：`switch foo { case foo { ... } default { ... } }` 会报 `too many parameters`；但单个 case 与其块可以同一行（`case foo { out yes }`）。`then` 可省略。
- 无值形式：

```murex
switch {
    if { which vi }   { out vi }
    if { which vim }  { out vim }
    default           { out none }
}
```

### foreach / formap / for / while

```murex
%[1..3] -> foreach i { out $i }
%[1 2 3] -> foreach { -> cat }                 # 从 stdin 读元素
%[1..10] -> foreach --step 3 v { out $v }      # 每次 3 个
%[1..10] -> foreach --parallel 4 i { out $i }  # 并发 4 个
%{a: 1, b: 2} -> formap k v { out "$k=$v" }
%{a: 1} -> formap --jmap k v { $k } { $v }     # 生成 JSON map

for {$i=1; $i<4; $i++} { out $i }

i = 0
while { $i < 3 } {
    $i += 1
    out $i
}
!while { $i >= 5 } { $i += 1; out $i }
```

- `foreach` 的变量名**不带** `$`，块内使用**带** `$`。
- `foreach` 输出类型继承输入类型；JSON 输入会变成 jsonl，除非用 `--jmap`。
- `break` / `continue` 必须带块名：`break foreach`、`continue foreach`、`break example`。

### 循环元值

迭代块内有 `$.`（JSON）：`i` 为迭代号。嵌套时先保存：`meta_parent = $.`。

## 函数

```murex
function greet {
    out "Hello, World!"
}

function greet (name: str) {
    out "Hello $name"
}

function add (a: int, b: int [0] "second number") {
    out ($a + $b)
}

function bad (a: int, b: str "描述") { ... }
```

- 参数声明：`name: type [default] "description"`；类型可省略（默认 `str`）。
- 参数变量在块内是局部变量，带 `$` 使用。
- 不声明参数时可用 `$PARAMS`、`$ARGV`、`$1` 等。
- 删除：`!function greet`。
- 函数名可含除 `$` 外的字符；推荐字母/数字/`_`/`-`。

### private

```murex
private helper { out internal }
```

仅在所属模块命名空间可见（REPL 里直接调用会找不到，需要经模块函数间接调用）。模块内可写单元测试：`test unit private helper { ... }`。

### 作用域

- 新作用域：`function`、`private`、事件、动态补全、`openagent`、`config` 代码块。
- 不新开作用域：`if`、`switch`、`foreach`、`source`、子 shell。
- 局部变量不会泄漏到调用者；需要共享用 `$GLOBAL.` 或 `export`。

## 别名

```murex
alias ll=ls -l
alias gs=git status
alias gco=git checkout
!alias gs
```

- 别名值按**裸命令**拆分，不要整体加引号（`alias hw="out Hello"` 会出错）。
- 需要管道/变量/多语句时改用 `function`。
- 绕过别名执行原命令用 `exec ls`。

## 错误处理

| 机制 | 语义 |
| --- | --- |
| `try { }` | 只检查管道**最后**一条命令；保持并行 |
| `trypipe { }` | 检查管道**每条**命令；串行 |
| `tryerr { }` | 同 `try`，stderr 多于 stdout 也算失败 |
| `trypipeerr { }` | 同 `trypipe` + stderr 检查 |
| `catch { }` / `!catch { }` | 失败 / 无失败时执行 |
| `unsafe { }` | 块内退出码一律视为 0 |
| `runmode trypipe function` | 为函数/模块设置默认 runmode，必须是块内第一条命令 |

```murex
try {
    exec false
}
catch {
    out "caught failure"
}

try {
    exec true
}
!catch {
    out "no error"
}
```

> `catch` 是独立命令，写在 `try` 块之后；它读取上一条 `try`/`trypipe` 的退出状态。失败时错误文本仍会打印到 stderr，但后续命令继续执行。

## 测试框架：`test`

```murex
# 内联测试：函数内部声明，test run 时校验
function hello {
    test define hello-test {
        "StdoutRegex": (^Hello World$)
    }
    out "Hello World"
}
test run { hello }
```

```murex
# 单元测试：绑定到已有函数
function hello { out "Hello World" }

test unit function hello {
    "StdoutRegex": "^Hello World\n$",
    "StdoutType": "str"
}
test run hello
```

常用属性：`StdoutRegex`、`StdoutType`、`PreBlock`、`PostBlock`。运行方式：

| 命令 | 作用 |
| --- | --- |
| `test run { code }` | 在测试模式下运行代码 |
| `test run name` / `test run *` | 运行单元测试 |
| `test report` | 手动输出报告（`auto-report` 关闭时） |
| `test config !verbose` / `test config !auto-report` | 关闭 verbose / auto-report（开启用不带 `!` 的形式） |
| `!test` | 关闭测试模式 |

`test define name { json }` 定义状态报告；`test state name { code }` 记录状态。

## 事件

```murex
event onSecondsElapsed timeout=60 {
    out "60 seconds elapsed"
    exit 1
}

event onFileSystemChange mywatch=/tmp {
    out "changed"
}

event onPrompt myprompt {
    out "hello"
}

!event onSecondsElapsed timeout
```

可用事件类型：`onCommandCompletion`、`onFileSystemChange`、`onKeyPress`、`onPrompt`、`onSecondsElapsed`、`onSignalReceived`、`onPreview`。用 `runtime --events` 查看当前版本支持项。

## 模块与包

```murex
murex-package install https://github.com/lmorg/murex-module-murex-dev.git
murex-package update
murex-package status
source module:devops/secrets        # 脚本中按需加载
```

- 模块目录默认 `~/.murex_modules`，包数据库 `packages.json`。
- 模块内用 `private` 缩小 API；用 `test unit private ...` 测试。
- 脚本中默认不加载 profile/模块；需要时用 `murex --load-modules script.mx` 或显式 `source module:...`。

## 代码块解析要点

- `{ ... }` 在传给命令时只是字符串；由命令决定是否当代码执行（`if`、`foreach`、`function` 等会解析）。
- 因此 `out { "a": 1 }` 输出的是字面量；要构造 JSON 用 `%{a: 1}`。
- 变量不会在字符串中做命令替换；用 `${...}` / `@{...}`。

## 常见错误

| 症状 | 原因 | 修法 |
| --- | --- | --- |
| `too many parameters ... (case)` | `switch` 单行写法 | case 换行或加 `then` |
| `variable 'x' does not exist` | 未赋值就读 | 用 `??` 默认值或先赋值 |
| `break` 无效 | 没带块名 | `break foreach` |
| 函数里改了变量，外面没变 | 新作用域 | 用 `$GLOBAL.x` |
| `catch` 后仍打印错误 | 正常：stderr 仍输出 | 重定向 `<!null>` 或用 `tryerr` 语义 |
