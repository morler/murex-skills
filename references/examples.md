# Murex 完整示例集

所有片段都在 `murex v7.4.2002` 上实跑验证（除标注「示意」的网络/交互片段）。运行方式：存成 `.mx` 后 `murex file.mx`，或 `murex -c '...'`。

## 1. Hello World 与函数

```murex
#!/usr/bin/env murex

function greet (name: str) {
    out "Hello $name"
}

greet World
```

输出：`Hello World`

## 2. 遍历数组

```murex
%[1..3] -> foreach i { out $i }
```

输出 `1` `2` `3`（各一行）。等价的流式写法：

```murex
a [1..3] -> foreach i { out $i }
```

## 3. 遍历映射

```murex
%{Bob: {age: 10}, Richard: {age: 20}, Sally: {age: 30}} -> formap name person {
    out "$name is $person[age] years old"
}
```

> 映射顺序不保证与书写顺序一致。

## 4. 处理 JSON 文件

```murex
open package.json -> [[ /name ]]
```

在本仓库下输出 `murex-docs`。读嵌套字段用 `[[ /a/b ]]`，取数组元素：

```murex
open data.json -> [[ /items/0 ]]
```

## 5. 对象数组与字段访问

```murex
$data = %[ {name: Alice, age: 30}, {name: Bob, age: 25} ]

$data -> foreach p {
    out "$p[name] is $p[age]"
}
```

输出：

```text
Alice is 30
Bob is 25
```

## 6. 过滤与正则

```murex
%[1 2 3 4 5] -> regexp m/^[35]$/
```

输出 `["3","5"]`。排除匹配：

```murex
%[a b c] -> !regexp m/b/
```

输出 `["a","c"]`。

## 7. 类型转换

```murex
tout json %{a: 1, b: %[1 2]} -> format yaml
```

输出：

```yaml
a: 1
b:
    - 1
    - 2
```

## 8. 条件分支

```murex
$user = "root"

if { $user == "root" } then {
    out "do not run as root"
} else {
    out "ok"
}
```

多分支：

```murex
$user = "root"     # 上一段已赋值；单独运行时需要保留这一行

switch $user {
case "root" { out "admin" }
case "guest" { out "limited" }
default { out "user" }
}
```

## 9. C 风格循环

```murex
for {$i=1; $i<=3; $i++} {
    out "Step $i"
}
```

## 10. while 循环

```murex
i = 0
while { $i < 3 } {
    $i += 1
    out $i
}
```

## 11. 读 stdin 的函数

```murex
function count-lines {
    <stdin> -> count
}

%[a b c] -> count-lines
```

输出 `3`。

## 12. 错误处理

```murex
try {
    open missing.json -> [[ /x ]]
}
catch {
    err "config not found"
    exit 1
}
```

> 失败命令自身的错误信息仍会打印到 stderr；`catch` 负责后续处理。

## 13. 管道到外部程序

```murex
ja [Mon..Wed] => cat
```

输出每行一个：

```text
Mon
Tue
Wed
```

对纯文本使用 POSIX 管道：

```murex
out "Hello, World!" | grep World
```

## 14. 写文件与读回

```murex
out "hello" |> /tmp/hello.txt
out "again" >> /tmp/hello.txt
open /tmp/hello.txt -> cat
```

## 15. glob 与文件过滤

```murex
g '*.go' | f +f
```

需要把结果作为参数时：

```murex
rm @{g '*.tmp' | f +f}
```

> 脚本中没有自动 glob，必须显式写 `@{g ...}`。
> 匹配不到任何文件时 `g` 会报 `no data returned`（退出码非 0），所以脚本里要先用 `if { g 'pat' }` 判断，或接受该错误。

## 16. 命令行参数解析（`args`）

```murex
#!/usr/bin/env murex

args args %{
    AllowAdditional: true
    Flags: {
        --name: str
        --verbose: bool
        -v: --verbose
    }
}
catch {
    err $args.error
    exit 1
}

out "name=${$(args.Flags.--name)}"
```

> `args` 见仓库 `docs/commands/args.md`；具体字段以该文档为准。

## 17. 单元测试

```murex
function hello {
    test define hello-test {
        "StdoutRegex": (^Hello World$)
    }
    out "Hello World"
}

test run { hello }
```

对已有函数做单元测试：

```murex
function hello { out "Hello World" }

test unit function hello {
    "StdoutRegex": "^Hello World\\n$",
    "StdoutType": "str"
}

test run hello
```

输出形如 `[PASSED] (unit) ... hello`。

## 18. 后台任务与命名管道

```murex
pipe example

bg {
    <example> -> match Hello
}

out "foobar"        -> <example>
out "Hello, world!" -> <example>
out "foobar"        -> <example>

!pipe example
```

> 后台任务与写入的时序会影响可观察输出；此例来自官方 `pipe` 文档。

## 19. 事件

```murex
event onSecondsElapsed tick=1 {
    out tick
}

sleep 2
!event onSecondsElapsed tick
```

## 20. 模块加载

```murex
source module:devops/secrets
```

或启动时加载全部模块：

```sh
murex --load-modules script.mx
```

## 21. 配置查询

```murex
config get shell prompt
config -> [[ /shell/prompt/Default ]]
```

## 22. 调试管道类型

```murex
function example {
    cast json
    out '{"foo": "bar"}'
}

example -> debug -> [[ /Data-Type/Murex ]]
```

输出 `json`。

## 23. HTTP（示意）

```murex
open https://api.github.com/repos/lmorg/murex -> [[ /name ]]
get https://api.github.com/repos/lmorg/murex -> [[ /Status/Code ]]
```

## 24. 迭代并生成 JSON map

```murex
%{a: 1, b: 2} -> formap --jmap k v { $k } { $v }
```

输出：

```json
{
    "a": "1",
    "b": "2"
}
```

## 25. Lambda 一行流（交互场景）

```murex
%[1 2 3] -> [{ $.v * 2 }]
%[a b c] -> [{ $.v == "b" }]
```

分别输出 `2 4 6` 与 `["b"]`。脚本中更推荐 `foreach`。
