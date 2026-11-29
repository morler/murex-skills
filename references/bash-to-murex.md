# 从 Bash 迁移到 Murex

来源：`docs/user-guide/rosetta-stone.md`、`docs/tour.md`，并在 v7.4.2002 上核对关键差异。

## 语义差异总表

| 概念 | Bash | Murex |
| --- | --- | --- |
| 变量赋值 | `foo="bar"` | `foo = "bar"`、`$foo = "bar"`、`set foo=bar` |
| 变量读取 | `"$foo"`（必须引号） | `$foo`（不需要引号，不会按空格拆分） |
| 数组 | `arr=(a b c)` | `%[a b c]`、`@arr` |
| 关联数组 | `declare -A m` | `%{a: 1}`、`$m[key]` |
| 子 shell（字符串） | `$(cmd)` | `${ cmd }` |
| 子 shell（数组） | `$(cmd)` | `@{ cmd }` |
| 命令替换（表达式） | `$(cmd)` | `cmd(args...)` |
| 算术 | `$((1+2*3))` | `1 + 2 * 3`、`out (1+2*3)` |
| 比较（字符串） | `[ "$x" = "y" ]` | `$x == "y"`（表达式） |
| 比较（数值） | `[ "$n" -eq 5 ]` | `$n == 5` |
| 退出码 | `$?` | `exitnum` |
| stderr 重定向 | `2>&1` | `<!out>` |
| 丢弃 stdout / stderr | `>/dev/null`、`2>/dev/null` | `<null>`、`<!null>` |
| 写文件（覆盖） | `>` | `\|>` |
| 写文件（追加） | `>>` | `>>` |
| 后台 | `cmd &` | `bg { cmd }` |
| 作业列表 | `jobs` / `ps` | `jobs` / `fid-list` |
| 后台转前台 | `fg %1` | `fg <fid>` |
| 单行注释 | `#` | `#` |
| 多行注释 | `:<<EOC ... EOC` | `/# ... #/` |
| glob（交互） | `*.txt` | `*.txt`（交互终端） |
| glob（脚本） | `*.txt` | `g '*.txt'`、`@{g '*.txt'}` |
| 正则文件名 | 无 | `rx 'pat'` |
| 文件类型过滤 | `test -f` | `f +f` |
| 花括号展开 | `a{1..5}b` | `a a[1..5]b` |
| 条件 | `if [ ... ]; then ...; fi` | `if { ... } then { ... }` |
| 多分支 | `case` | `switch` |
| for 循环 | `for x in ...; do` | `... -> foreach x { ... }` |
| C 风格 for | `for ((i=0;i<3;i++))` | `for {$i=0; $i<3; $i++} { ... }` |
| 函数 | `foo() { ... }` | `function foo { ... }` 或带参数声明 |
| 函数参数 | `$1`、`$@` | `$PARAMS`、`$ARGV`、`$1`，或声明参数 |
| 别名 | `alias ll='ls -l'` | `alias ll=ls -l`（不加引号） |
| 管道失败 | `set -o pipefail` | `trypipe { ... }` / `runmode trypipe function` |
| 错误即退出 | `set -e` | `try { ... }` 或函数首行 `runmode try` |
| 环境变量 | `export FOO=bar` | `export FOO=bar` 或 `$ENV.FOO = "bar"` |
| 命令名查找 | `command -v` | `which` / `type` |

## 一对一改写示例

### 变量与数组

```bash
# Bash
name="Bob"
echo "Hello $name"
files=(a.txt b.txt)
touch "${files[@]}"
```

```murex
name = "Bob"
out "Hello $name"
files = %[a.txt b.txt]
touch @files
```

### 子 shell

```bash
# Bash
echo "today: $(date +%F)"
mkdir $(ls -d */ | head -1)
```

```murex
out "today: ${datetime --in {now} --out {go}2006-01-02}"
mkdir @{a build[1..2]}         # 依次创建 build1、build2（已存在会报错）
```

> `${...}` 返回一个字符串参数；`@{...}` 返回多个参数。

### 条件与循环

```bash
# Bash
for f in *.txt; do
    echo "file: $f"
done

if [ -f Makefile ]; then
    echo yes
fi
```

```murex
g '*.txt' -> foreach f {
    out "file: $f"
}

if { g Makefile } then {
    out yes
}
```

### 错误处理

```bash
# Bash
set -euo pipefail
curl -s "$url" | jq .name
```

```murex
url = "https://example.com/data.json"   # 先赋值；示意，需网络

trypipe {
    open $url -> [[ /name ]]
}
```

### 重定向

```bash
# Bash
cmd > out.txt 2> err.txt
cmd 2>&1 | less
cmd >/dev/null 2>&1
```

```murex
cmd |> out.txt              # stdout 覆盖写文件
cmd <!out> | less           # stderr 并入 stdout 再交给 less
echo <null> cmd             # stdout 丢弃（尖括号必须是第一个参数）
echo <!null> cmd            # stderr 丢弃
```

> Murex 没有 `2>`。stderr 不能直接用 `|>` 写入文件；
> 需要保存 stderr 时，把重定向写进外部命令自己的字符串里（`sh -c 'cmd 2>err.txt'`），
> 或用命名管道在 Murex 内部异步收集。


### 数组遍历与 JSON

```bash
# Bash
jq -r '.[] | .name' data.json | while read -r n; do
    echo "name: $n"
done
```

```murex
open data.json -> foreach item {
    out "name: $item[name]"
}
```

## Bashism 在 Murex 中不可用

| 写法 | 结果 | 替代 |
| --- | --- | --- |
| `$()` 命令替换 | `$(name)` 是变量属性读取 | `${ cmd }`、`@{ cmd }`、`cmd()` |
| 间接变量展开 | 会当子 shell | `$(x)` 或显式变量 |
| `${arr[@]}` | 语法不同 | `@arr` |
| `"$@"` | 不适用 | `@PARAMS`、`$PARAMS` |
| `2>&1` | 被当参数 | `<!out>` |
| `cmd &` | `&` 不是后台操作符，会被当成参数传给程序 | `bg { cmd }` |
| `$x = cmd args` | 报 `commands cannot begin with '
| `set -e` | 无此选项 | `try { }` / `runmode try` |
| `export -f` | 不存在 | 用模块或 `source` |
| `read -p "x" v` | 参数不同 | `read "x" v` 或 `read --prompt` |
| `[[ ... ]]` | 不存在 | 表达式 `( ... )` 或 `if { expr ... }` |
| `echo -e` | 不解析 | `{GREEN}` 等 ANSI 常量 |
| `function f() {}` | 语法错误 | `function f { }` |

> `&&` 与 `||` 在 Murex 中是有效的布尔操作符（`cmd && cmd`、`cmd || cmd`），与 Bash 一致；不要和后台 `&` 混淆。

## 从 Bash 迁移的检查清单

1. 把所有 `$(...)` 改成 `${...}`（字符串）或 `@{...}`（多参数）。
2. 把 `"$var"` 的引号去掉，确认变量不会被拆分。
3. 把 `2>&1` / `2>/dev/null` 改成 `<!out>` / `<!null>`。
4. 把 `>` 改成 `|>`（覆盖写）。
5. 把脚本中的 glob 改成 `g` / `rx` / `f` 并加 `@{...}` 展开。
6. 把 `set -e` / `pipefail` 改成 `try` / `trypipe`。
7. 把 `alias x='...'` 的引号去掉；复杂逻辑改 `function`。
8. 用 `murex --run-tests` 或 `test unit function` 建立回归测试。
` | `$x = ${cmd args}`、`$x = cmd(args)` |
| `set -e` | 无此选项 | `try { }` / `runmode try` |
| `export -f` | 不存在 | 用模块或 `source` |
| `read -p "x" v` | 参数不同 | `read "x" v` 或 `read --prompt` |
| `[[ ... ]]` | 不存在 | 表达式 `( ... )` 或 `if { expr ... }` |
| `echo -e` | 不解析 | `{GREEN}` 等 ANSI 常量 |
| `function f() {}` | 语法错误 | `function f { }` |

## 从 Bash 迁移的检查清单

1. 把所有 `$(...)` 改成 `${...}`（字符串）或 `@{...}`（多参数）。
2. 把 `"$var"` 的引号去掉，确认变量不会被拆分。
3. 把 `2>&1` / `2>/dev/null` 改成 `<!out>` / `<!null>`。
4. 把 `>` 改成 `|>`（覆盖写）。
5. 把脚本中的 glob 改成 `g` / `rx` / `f` 并加 `@{...}` 展开。
6. 把 `set -e` / `pipefail` 改成 `try` / `trypipe`。
7. 把 `alias x='...'` 的引号去掉；复杂逻辑改 `function`。
8. 用 `murex --run-tests` 或 `test unit function` 建立回归测试。
