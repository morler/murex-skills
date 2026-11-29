# 管道、重定向与命名管道

来源：`docs/user-guide/pipeline.md`、`docs/parser/pipe-*.md`、`docs/parser/stdin.md`、`docs/parser/namedpipe.md`、`docs/parser/file-truncate.md`、`docs/user-guide/namedpipes.md`，并在 v7.4.2002 上验证。

## 管道 token

| Token | 行为 |
| --- | --- |
| `|` | POSIX 管道，stdout 接到右侧 stdin |
| `->` | 脚本中与 `|` 等价；在交互终端里按数据类型给出方法补全 |
| `=>` | 先 `format generic` 再管道，适合给不认识 Murex 类型的旧程序 |
| `?>` / `?` | 8.0 起移除的 stderr 管道，不要使用 |

```murex
out Hello, world! -> regexp s/world/Earth/
ja [Mon..Wed] => cat            # 每行一个，而不是 JSON
```

> `|` 与 `->` 都会并发执行管道各段；`->` 只是交互补全时更聪明。

## 重定向（不是 Bash 语法）

Murex 用尖括号命名管道，而不是 `2>` / `>&1`：

| 写法 | 含义 |
| --- | --- |
| `<out>` | 显式写 stdout（默认） |
| `<err>` | 把命令 stdout 改接到 stderr |
| `<null>` | stdout 丢弃 |
| `<!out>` | 把 stderr 改接到 stdout（可继续被管道处理） |
| `<!null>` | stderr 丢弃 |
| `<stdin>` | 读父代码块的 stdin |
| `<name>` | 读写 Murex 命名管道 `name` |

```murex
echo <null> hi              # stdout 丢弃，不打印
echo <!null> hi             # stderr 丢弃，正常打印 hi
err <!null> boom            # stderr 丢弃，无输出
err <!out> "boom" -> regexp s/boom/B/    # stderr 接到 stdout，输出 B
curl <!null> https://example.com         # 忽略 stderr，stdout 照常
out <err> "to stderr"       # stdout 改接 stderr
```

关键规则（v7.4 实测）：

- 尖括号管道必须是命令的**第一个参数**。写在参数末尾只会作为普通字符串传给命令（`echo hi <null>` 会输出 `hi <null>`）。
- `<null>` 与 `<!null>` 一次只能一个；同时写两个会抑制全部输出。
- 同一命令重复指定同一流会报 `you specified stderr multiple times`。

> 把 stderr 单独存文件不是靠 `|>`；让外部命令自己重定向（`sh -c 'cmd 2>err.txt'`），或用命名管道异步收集。

## 写文件

| Token | 行为 |
| --- | --- |
| `\|>` | 截断写文件（`--wait-for-eof` / `-w` 可在覆盖前等待 stdin EOF） |
| `>>` | 追加写文件 |

```murex
out "hello" |> /tmp/hello.txt
out "again" >> /tmp/hello.txt
g '*.txt' |> files.txt
```

`|>` 会做竞态检测：如果文件名也出现在同一管道的其他参数里，会等到 stdin EOF 才截断。所以 `open log | regexp m/error/ |> log` 是安全的。

读取用 `open`：

```murex
open /tmp/hello.txt -> cat
open data.json -> [[ /items/0 ]]
open https://api.github.com/repos/lmorg/murex -> foreach issue { out "$issue[number]: $issue[title]" }
```

`open` 按扩展名或 HTTP `Content-Type` 决定数据类型；`.gz` 自动解压。不支持的类型按 generic 处理。

## 类型转换

```murex
out [1,2,3] | cast json          # 只改注解，不改字节
out [1,2,3] | :json: cat         # cast 的语法糖 token
out %{a: 1} -> format yaml       # 真正重排格式
ja [Mon..Wed] => cat             # => 等价于 format generic
```

- `cast`：只改类型注解。
- `format`：把数据重新编码成目标格式。
- `=>`：管道中自动插入 `format generic`。

## 命名管道

命名管道是全局、可异步通信的端点，适合后台任务与多路输出。

```murex
pipe example                       # 创建
bg { <example> -> match Hello }    # 后台读
out "foobar"        -> <example>
out "Hello, world!" -> <example>
!pipe example                      # 删除
```

也可以把命名管道内联到参数：

```murex
out <example> "Hello, world!"
tout <example> json %{a: 1}
```

TCP 等类型：

```murex
pipe example --tcp-dial google.com:80
runtime --pipes        # 查看所有支持的管道类型
```

> 命名管道是全局命名空间。模块里创建时建议加包名前缀，避免冲突。

## `<stdin>` 与空管道

```murex
function double {
    <stdin> -> count
}
%[a b c] -> double        # 3
```

- 在 `foreach` 的「读 stdin」形式里，stdin 只能是块内第一条命令：

```murex
%[1 2 3] -> foreach { -> cat }
```

## 常见错误

| 症状 | 原因 | 修法 |
| --- | --- | --- |
| `exec: "2>": executable file not found` | 用了 Bash 重定向 | 用 `<err>`、`<null>`、`\|>` |
| `exec: "stdin": ...` | 把 `<stdin>` 写成裸词 | 保留尖括号，或直接依赖方法式 stdin |
| 外部程序收到压缩 JSON | 类型化管道直接喂给旧程序 | 用 `=>` 或 `format generic` |
| 写入后读到空文件 | `\|>` 与读同一文件并发 | 默认竞态检测已覆盖；必要时 `-w` |
