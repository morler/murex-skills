# Murex 数据类型与编码

来源：`docs/types/README.md` 及 `docs/types/*.md`，并在 v7.4.2002 上验证转换行为。

## 类型总览

| 类型 | 类别 | 说明 |
| --- | --- | --- |
| `json` | 结构化 | Murex 内部结构化数据的标准格式；`%[]`、`%{}` 即 JSON |
| `yaml` | 结构化 | YAML；可选内置但常见发行版都有 |
| `toml` | 结构化 | TOML；同上 |
| `hcl` | 结构化 | HashiCorp HCL（实验性） |
| `xml` | 结构化 | XML（实验性） |
| `csv` | 表格 | CSV/TSV 等分隔表格，分隔符可配置 |
| `jsonl` | 流式 | JSON Lines，一行一条记录 |
| `jsonc` | 流式 | 拼接 JSON（Concatenated JSON） |
| `commonlog` | 表格 | Apache httpd common log |
| `str` | 原始 | 字符串 |
| `*` / `generic` | 原始 | 外部程序输出的默认类型 |
| `int` / `float` / `num` | 原始 | 整数 / 浮点 / 通用数值（默认数值类型） |
| `bool` | 原始 | true / false |
| `null` | 原始 | null |
| `path` / `paths` | 专用 | 文件路径对象 / `$PATH` 风格数组 |

类型是**管道/变量的注解**。外部命令的输出默认是 `*`；`open` 会按扩展名或 MIME 推断；内建命令输出各自声明。

## 类型操作

```murex
... -> cast json          # 只改注解，不重编码
... -> :json: cat         # cast json 的语法糖
... -> format yaml        # 真正重编码
... => cat                # 管道自动 format generic
tout json %{a: 1}         # 输出并标注类型
get-type \$var            # 查询变量类型
get-type stdin            # 在函数内查 stdin 类型
runtime --marshallers     # 支持序列化的类型
runtime --unmarshallers   # 支持反序列化的类型
```

`cast` 与 `format` 的区别：

- 数据其实是 JSON 文本但被当成 `str` 时用 `cast json`。
- 数据是 Murex 结构化值（如 `%{a: 1}`）需要变成 YAML 文本时用 `format yaml`。

## 转换可移植性（v7.4 实测）

| 源 → 目标 | 结果 |
| --- | --- |
| json → yaml | ✅ |
| json → toml | ✅（数字写成 `1.0`） |
| json → xml | ✅ 简单对象可转 |
| json → csv | ✅ 数组转行 |
| json → jsonl | ✅ 数组逐行输出 |
| json → jsonc | ❌ 需要 slice，对象报错 |
| json → hcl | ❌ marshaller 不支持 |
| csv → 索引 | ✅ `-> [0]` 取第一行/列 |
| str → int/num | ✅ 用 `cast`（不做格式转换） |

> 不要假设任意类型都能互转；先 `runtime --marshallers` 查目标类型是否支持。

## 文件与 MIME 推断

```murex
open data.json            # json
open data.yaml            # yaml
open data.csv             # csv
open data.json.gz         # 自动解压
open https://example.com/api   # 按 Content-Type
```

扩展名映射在 `config get shell extensions`；MIME 映射在 `config get shell mime-types`。未识别的扩展名按 `*`。

## 二进制与压缩

Murex 本身的数据管道可传二进制（`str`/generic）。压缩用外部工具或可选内建：

```murex
out "hi" -> gzip -> gunzip          # 走外部 gzip/gunzip
curl -s https://example.com/big.bin -> pt |> big.bin
```

`pt`（pipe telemetry）会输出写入/读取字节数与数据类型，适合确认二进制是否被破坏：

```text
Pipe telemetry: `out` written 3 bytes -> pt -> `murex` read 0 bytes (Data type: str)
```

可选内建（是否编译取决于发行版）：`base64`、`bz2`、`gz`、`qr`、`select`、`sleep`。用 `bexists` 检查：

```murex
bexists qr gzip runtime config
# {"Installed":["runtime","config"],"Missing":["qr","gzip"]}
# 有缺失项时退出码为 2（可用于脚本判断）
```

> 注意：系统里若同时存在同名外部命令（如 `base64`），Murex 的查找顺序是 别名 → 函数 → 内建 → 外部。用 `which base64` 或 `type base64` 确认实际执行的是谁。

## 路径类型

```murex
$PWD -> [[ /-1 ]]          # 路径倒数第一段
$PATH -> format paths      # 以 paths 形式处理
%[ @PATH /opt/bin ] | format paths | export $PATH
```

`path` 把路径变成结构化对象，根目录 `/` 算作一段；相对路径不含根。`paths` 是 `$PATH` 风格的分隔数组。

## 元数据

`debug` 会输出当前进程的 `Data-Type`（Go 类型、Murex 类型、反序列化错误）、`Process` 元数据与上下游管道：

```murex
function example { cast json; out '{"foo":"bar"}' }
example -> debug -> [[ /Data-Type/Murex ]]     # json
```

## 常见问题

| 症状 | 原因 | 修法 |
| --- | --- | --- |
| 外部程序收到 `{"a":1}` | 结构化数据被压缩成 JSON 字符串 | `=>` 或 `format generic` |
| `format yaml` 报 marshaller 错误 | 目标类型不支持 | 查 `runtime --marshallers` |
| 读文件得到 `*` | 扩展名未注册 | `cast` 或改 `config shell extensions` |
| 数字变字符串 | 来自语句参数 | 用表达式或 `cast int` |
| `count` 得到 1 而不是字符数 | `count` 数的是数组元素/行 | 用 `wc -c` 或 `--runes` 数 stdin 字符 |
