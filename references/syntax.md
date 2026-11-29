# Murex 语法参考

来源：`docs/tour.md`、`docs/parser/*`、`docs/user-guide/operators-and-tokens.md`、`docs/user-guide/murex-arrays.md`，并在 `murex v7.4.2002` 上逐条验证。

## 1. 表达式与语句

Murex 先把一行当**表达式**解析；表达式解析失败才当**语句**解析。

| | 表达式 | 语句 |
| --- | --- | --- |
| 例子 | `$x = 1 + 2`、`1+1==2`、`%{a: 1}` | `out hello`、`ls -l`、`git commit -m msg` |
| 字符串 | 必须加引号 | 可以裸写 |
| 类型 | 类型敏感 | 所有权值按字符串处理 |

两者可在同一管道中混用：

```murex
5 + 5 | grep 10
out (3 * 2)
echo (1 + 2)
```

> 括号必须是参数的**第一个字符**才会被当作内联表达式；`echo 1+(1+2)` 会原样输出。

### 语句中的表达式求值

```murex
expr 1+1==2          # true
expr 2+2             # 4
out (2+2)            # 4
out ${ expr 2+2 }    # 4
```

命令式位置不要写 `= 1+1==2`（会被当作名为 `=` 的命令并报错）。表达式可直接成行（`1+1==2` 输出 `true`）。

## 2. 引号与转义

| 语法 | 行为 |
| --- | --- |
| `'single'` | 字面量，不展开变量 |
| `"double"` | 展开变量与转义 |
| `%(brace quote)` | 展开变量；开闭字符不同，便于嵌套引号 |
| \`backtick\` | 已弃用，会被自动转换成单引号（v8 移除） |

```murex
name = "Bob"
out 'Hello $name'    # Hello $name
out "Hello $name"    # Hello Bob
out %(Hello 'Bob')   # Hello 'Bob'
```

引号可跨行。双引号内**不能**用 \`\\"\` 转义内层引号（会报 `missing closing quote`）；需要嵌套引号时用 `%(...)`，或在单引号里放双引号：

```murex
out %(a "q" b)      # a "q" b
out 'a "q" b'       # a "q" b
```

反斜杠只用于转义 token，不用于字符串内引号。词法转义码（`docs/parser/README.md`）：`\s` 空格、`\t` 制表、`\r` 回车、`\n` 换行、行尾反斜杠续行。

## 3. 注释

```murex
# 单行注释
echo Hello /# 行内注释 #/ Murex
/#
多行注释
#/
```

## 4. 变量

### 赋值

```murex
foo = "bar"          # 表达式赋值（推荐）
$foo = "bar"         # 合法
set foo=bar          # 函数形式，值为字符串
set int age = 30     # 声明类型
global theme=dark    # 全局变量
export API_URL=https://example.com   # 环境变量
$GLOBAL.foo = "bar"  # 显式全局
$ENV.FOO = "bar"     # 显式环境变量
```

### 读取与展开

| 写法 | 含义 |
| --- | --- |
| `$foo` | 标量；在语句中不会因空格被拆成多参数 |
| `$GLOBAL.foo` | 强制读全局 |
| `$ENV.FOO` | 强制读环境变量 |
| `@foo` | 把数组展开为多个参数 |
| `$foo[0]` / `$foo.0` | 取第一个元素（从 0 计数） |
| `@foo[0 2]` | 取第 1、3 个元素并展开 |
| `$foo[[ /a/b ]]` | 取嵌套路径 |
| `$` | 当前迭代块的 meta 值（JSON） |
| `$(name.path)` | 读取变量内的嵌套字段（与 `$name.path` 等价） |

```murex
file = "file name.txt"
touch $file                      # 一个参数，不会拆成两个
files = %[a.txt b.txt]
touch @files                     # 两个参数
```

变量未定义时读取会报错；需要默认值用 `??` / `?:`。

### 作用域

新的作用域由「像函数的东西」创建：`function`、`private`、事件、动态补全、`open` agent、`config` 中的代码块。`if`、`switch`、`foreach`、`source`、子 shell **不会**创建新作用域。

```murex
set foo=oof
function example {
    if { true } then { set foo=bar }
    out $foo        # bar
}
example
out $foo            # oof
```

## 5. 数组与对象

### 数组 `%[...]`

元素可用空白或逗号分隔；支持范围与内嵌片段：

```murex
%[apples oranges bananas]
%[1,2,3]
%[1..5]
%[a0..a3]
%[Monday..Sunday]
%[[2024..2026]\, [spring..winter]]
```

数组中不必给字符串加引号，除非要让 `"123"`、`"true"` 保持字符串。输出为 JSON 时是压缩格式。

### 对象 `%{...}`

```murex
%{foo: bar}
%{a: 1, b: %[1 2 3], c: %{nested: true}}
```

规则：每个 key 后跟冒号；value 后跟逗号、换行或 `}`；未加引号的值会尝试解析为数字/布尔，其余按字符串。

### 索引、范围与嵌套

```murex
%[a b c] -> [ 0 2 ]
%[a b c] -> ![ 1 ]          # 排除
%[a b c] -> [ 1..2 ]        # 闭区间
a [Jan..Dec] -> [ ..3 ]     # 前 3 个
a [Jan..Dec] -> [3..]       # 从第 3 项到末尾
a [January..December] -> [March..]se   # 按内容匹配需带后缀（见范围文档）
%{a: %{b: 42}} -> [[ /a/b ]]
```

范围对象是元素内容或索引（默认从 1 计），`[ ... ]` 索引从 0 计。路径分隔符可由路径第一个字符自定义：`[[ ,a,b ]]`。

## 6. 操作符与优先级

求值顺序（高到低）：子 shell/子表达式 → 乘除 → 加减 → 不可变合并 `~>` → 比较 → `&&` → `||` → Elvis `?:` → 赋值 → 从左到右。

| 类别 | 操作符 |
| --- | --- |
| 算术 | `+` `-` `*` `/` |
| 赋值 | `=` `<~`（合并赋值） `+=` `-=` `*=` `/=` `++` `--`；`:=` 为实验性 |
| 比较 | `>` `>=` `<` `<=` `==` `!=` `~~`（like） `!!` `=~`（正则） `!~` |
| 条件 | `??`（仅 null/未定义时取右值） `?:`（falsy 时取右值） |
| 合并 | `~>`（不可变合并，返回新值） |
| 布尔 | `&&` `||` |
| 管道 | `|` `->` `=>` |

```murex
$x = $missing ?? "default"     # 未定义 -> default
$y = 0 ?: "default"            # 0 为 falsy -> default
$a = %[1 2]; $a <~ %[3]; out @a        # 1 2 3
$b = %[1 2] ~> %[3]; out @b            # 1 2 3（$a 不变）
```

## 7. 子 shell 与内联

| 语法 | 用途 |
| --- | --- |
| `${ cmd }` | 把命令输出作为一个字符串参数 |
| `@{ cmd }` | 把命令输出按行/数组展开成多个参数 |
| `cmd(args...)` | C 风格内联命令（表达式友好） |
| `( expression )` | 内联表达式 |
| `[{ ... }]` | Lambda，遍历数组/映射 |

```murex
touch ${ %[1,2,3] }        # 一个文件 '[1,2,3]'
touch @{ %[1,2,3] }        # 三个文件 1 2 3
out ${ out nested }
$now = ${datetime --in "{now}" --out {unix}}
out uname(-a)
%[1 2 3] -> [{ $.v * 2 }]           # 2 4 6
%[a b c] -> [{ $.v == "b" }]        # ["b"]
```

C 风格函数只能用于纯字母/数字/下划线/`!` 组成的命令名；不支持重定向与变量内联。

## 8. glob 与花括号展开

脚本中不做自动 glob；用命令显式匹配：

```murex
g '*.txt'
rx '\.(txt|md)$'
f +f
f +d
ls @{g '*.txt'}
rm @{g '*.txt' | f +s}
a a[1..5]b          # Bash 的 a{1..5}b
```

## 9. 真值与 `if` 判定

`if` 看代码块的退出码：

- 退出码 > 0 → false；退出码 < 0 → true
- 退出码为 0 → 看 stdout；为空或为 `0`、`false`、`no`、`off`、`null`、`fail`、`failed`、`disabled` → false

```murex
if { g somefile.txt } then { out "File exists" }
!if { g somefile.txt } then { out "File does not exist" }
if { out false } then { out t } else { out f }   # f
if { 1 == 1 } then { out yes }                   # yes
```

> 注意：`out $value` 输出 `"false"` 字符串时会被判为 false；需要布尔值时用表达式（`1 == 1`、`expr ...`）。

## 10. 词法边界与常见错误

- 语句不能以 `$` 开头（`$v = ...` 是表达式；`$x = 命令` 见下条）。`%[...]`、`%{...}` 可以单独成行，会按 JSON 输出。
- 裸的 `[1,2,3]` 不是数组字面量：`[` 是索引命令，会报 `expects to be pipelined`。数组要写 `%[...]`。
- 变量名可含字母、数字、`_`、`-`；避免用 Bash 的 `${var}` 形式（在 Murex 中是子 shell）。
- `$()` 在 Murex 中表示变量属性读取（如 `$(args.Flags.--name)`），不是子 shell。
- **赋值右侧不能直接放命令**：`$x = datetime ...`、`$x = open file` 都会报 `commands cannot begin with '$'`。改用子 shell 或 C 风格函数：`$x = ${datetime ...}`、`$x = out(hi)`；表达式赋值（`$x = 1 + 2`）不受影响。
- 数组索引 `[0]` 从 0 计；范围按内容匹配时默认从 1 计。
