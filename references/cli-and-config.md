# Murex CLI、启动流程与配置

来源：仓库 `flags.go`、`main.go`、`docs/user-guide/profile.md`、`docs/commands/config.md`、已安装的 `murex --help`（v7.4.2002）。

## 启动参数

```text
murex [flags] [script.mx]
```

| 参数 | 作用 |
| --- | --- |
| （无参数） | 进入交互式 REPL |
| `script.mx` | 执行第一个位置参数指定的脚本文件 |
| `-c "<code>"` | 执行一段代码字符串；配合 `-i` 可在执行后进入 REPL |
| `-i` | `-c` 执行完成后继续启动交互式 shell |
| `--execute` | 把后续 argv 参数拼成命令行再执行（自动转义） |
| `--load-modules` | 非交互模式下也加载模块与 profile |
| `--quiet` | 不打印加 profile / 模块载入的提示 |
| `--setsid` | 创建新会话（POSIX 作业控制兼容；会削弱 Murex 自身作业控制） |
| `--debug` | 调试模式；等价于环境变量 `MUREX_DEBUG=true` |
| `--echo` | 回显 shell 函数 |
| `--run-tests` | 运行全部内建单元测试后退出 |
| `--try` / `--trypipe` / `--tryerr` / `--trypipeerr` | 对整个命令启用相应 runmode（遇到非零退出即中止） |
| `--ignore-whatsnew` | 抑制新版提示 |
| `-h` / `--help` | 帮助（打印后退出码 1） |
| `-v` / `--version` | 版本（退出码 0） |

注意：

- 上面是单横线长参数（Go `flag` 风格），`--help` 与 `-help` 都可。
- `-c` 与脚本模式**默认不加载用户 profile 与模块**，除非加 `--load-modules`。依赖 `$PATH` 之外的环境或自定义函数时要注意。
- `-c`/脚本执行时 stdout 走 IPC 数据类型通道，因此输出可能被类型化渲染（例如 JSON 默认缩进美化）。

## 运行脚本

```sh
murex deploy.mx                 # 直接传文件名
murex --load-modules deploy.mx  # 需要 profile/module 时
murex -c 'out hello'            # 单行
murex -c '-> cat'               # 读取 stdin
echo hello | murex -c '-> cat'
```

shebang 写法（仓库 `docs/commands/args.md` 示例）：

```murex
#!/usr/bin/env murex
out "hello"
```

## Profile 文件与加载顺序

1. `~/.murex_preload` — 仅放模块加载前需要的环境变量（如 `PATH`）
2. `~/.murex_modules/*/` — 模块目录，由 `murex-package` 管理
3. `~/.murex_profile` — 相当于 `.bashrc`；用户/机器配置放这里

Murex 不读取 `/etc/profile.d` 之类系统级 profile，用模块替代。

路径可用环境变量覆盖：

| 变量 | 含义 |
| --- | --- |
| `MUREX_PRELOAD` | preload 文件路径 |
| `MUREX_MODULES` | 模块目录 |
| `MUREX_PROFILE` | profile 文件路径 |
| `MUREX_HISTORY` | 历史记录文件路径 |
| `MUREX_CONFIG_DIR` | 以上所有实体的根目录（可被单项覆盖） |

XDG 用户可设 `export MUREX_CONFIG_DIR="$XDG_CONFIG_HOME/murex/"`。

## 配置系统：`config`

配置按 `app key` 二元组织，常见 app：`shell`、`proc`、`http`、`test`、`index`。

```murex
config get shell prompt              # 读
config set proc strict-types true    # 写
config set http timeout 10
out "custom prompt" -> config set shell prompt   # 从 stdin 写
config eval shell safe-commands { -> append function-name }   # 块内改
config default shell prompt          # 恢复默认
!config shell prompt                 # 同上，bang 形式
config define myapp mykey %{
    DataType: bool
    Default: false
    Description: "demo"
}                                # 自定义配置项（DataType/Description/Default 必填）
config get myapp mykey               # 读回自定义项
```

配置作用域默认为函数/模块级，子函数继承父级；在函数内改只影响自身。`global` 语义见 `docs/commands/config.md`。

> 写 `config set` 会改变运行中的会话。脚本里应尽量少改全局配置，或先保存旧值再恢复。

## 调试

| 手段 | 用法 |
| --- | --- |
| `--debug` / `MUREX_DEBUG=true` | 打开调试输出 |
| `debug` 命令 | 输出 stdin 的类型与内容元数据，如 `example -> debug -> [[ /Data-Type/Murex ]]` |
| `fid-list`（别名 `jobs`） | 列出本会话内函数/进程、状态与 runmode |
| `pt` | 管道遥测：写入字节数、读取字节数、数据类型 |
| `set -x` 等效 | 无；用 `--echo` 或 `test` 框架检查 stdout |
| 错误信息 | 含行号、列号、表达式与符号定位；stderr 以红色高亮 |

## 严格类型

默认算术会把形如数字的字符串转成数字（`1 + "2"` 得 `3`）。要强制类型安全：

```murex
config set proc strict-types true
```

该设置按函数作用域生效，不会泄漏到调用者。

## 环境变量（与启动/路径相关）

| 变量 | 含义 |
| --- | --- |
| `MUREX_EXE` | 当前 shell 可执行文件绝对路径 |
| `MUREX_ARGV` | 传给当前 shell 的 argv 数组 |
| `MUREX_CONFIG_DIR` 等 | 见上表 |
| `SHELL` | 当前 shell 路径 |
| `ARGV` / `PARAMS` | 当前作用域的命令名与参数（JSON 数组） |
