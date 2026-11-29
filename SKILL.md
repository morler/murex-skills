---
name: murex
description: 编写、运行和调试 Murex shell 脚本与命令；处理 murex -c/-execute/shebang、管道与类型化数据（JSON/YAML/CSV）、%[]/%{} 容器、变量与表达式、if/switch/foreach/formap/while/for、函数与别名、try/trypipe 错误处理、test 测试框架、命名管道、murex-package 时使用。
license: MIT
---

# Murex Shell 使用手册

Murex 是带类型感知的 shell：兼容 POSIX 管道，又在管道上附加数据类型；表达式与语句可混用。本技能以仓库 `docs/`（v7.4 文档）为准，并核对已安装的 `murex v7.4.2002` 实际行为。**先查本技能的 references，再动手写脚本；不要套用 Bash 语义。**

## 何时用哪份参考

| 需求 | 读取 |
| --- | --- |
| 启动参数、`-c`、脚本文件、shebang、profile、调试与严格模式 | [references/cli-and-config.md](references/cli-and-config.md) |
| 词法语法：引号、注释、变量、数组/对象、表达式、操作符、子 shell、索引与范围 | [references/syntax.md](references/syntax.md) |
| 管道、重定向、`<stdin>`/`<pipe>`、格式转换、命名管道 | [references/pipelines-and-redirection.md](references/pipelines-and-redirection.md) |
| 内建命令清单（按类别）与常用命令用法 | [references/builtins.md](references/builtins.md) |
| 数据类型、编码、`cast`/`format`、二进制与 `pt` 遥测 | [references/types.md](references/types.md) |
| 控制流、函数、别名、事件、`try`/`catch`、`test` 单元测试、模块 | [references/scripting.md](references/scripting.md) |
| 可直接照抄的完整脚本范例 | [references/examples.md](references/examples.md) |
| 从 Bash 迁移的对照表与陷阱 | [references/bash-to-murex.md](references/bash-to-murex.md) |

## 最小必需知识

1. **两类解析**：先按*表达式*解析（`$x = 1 + 2`、`1+1==2`），失败才按*语句*解析（`echo hi`）。表达式里字符串必须加引号；语句参数可裸写。
2. **变量**：`$foo = "bar"`、`foo = "bar"`、`set foo=bar` 等价。取标量 `$foo`，展开数组 `@foo`。变量在语句中不会被空格拆成多个参数。
3. **容器**：数组 `%[a b c]` / `%[1..3]`，对象 `%{a: 1, b: 2}`。迭代用 `foreach`（数组）与 `formap`（映射）。
4. **管道**：`|` 与 `->` 在脚本中可互换；`=>` 先 `format generic` 再交给外部程序；`|>` 截断写文件，`>>` 追加。
5. **条件**：`if { 条件 } then { ... } else { ... }`；`switch` 中每个 `case` 必须独占一行（`case x { }` 或 `case x then { }`）。
6. **错误处理**：`try { ... } catch { ... }`；`if` 依据退出码与 stdout 的真值判断。

## 快速命令

```sh
murex                      # 交互式 REPL
murex -c 'out hello'       # 执行一段代码
murex script.mx            # 执行脚本文件
murex --version            # 版本
murex --help               # 全部启动参数
murex --run-tests          # 运行内置单元测试
murex-docs foreach         # 查看内建命令手册（别名 help；只覆盖内建命令）
builtins                   # 列出全部内建命令（runtime --builtins 的别名）
```

校验脚本时优先跑 `murex script.mx`（非交互、退出码可用；避免在 `-c` 里依赖当前目录与 profile）。

## 三条最容易踩的坑

- **重定向写法不同**：丢弃/改接流用 `<null>`、`<!null>`、`<err>`、`<!out>`，且必须是命令的**第一个参数**；写文件用 `|>` / `>>`；Bash 的 `2>` 与 `&` 不被识别。
- **脚本里没有自动 glob**：用 `g '*.txt'`、`rx '\.txt$'`、`f +f`，需要参数展开时写 `@{g '*.txt'}`。
- **表达式求值**：`expr 1+1==2` 或括号表达式 `out (2+2)`；不要用 `= 1+1==2` 这种形式。
