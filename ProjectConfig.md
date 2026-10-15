Xero 项目由项目根下的 `xero.project.toml` 配置，相对路径均以该文件所在目录为基准。配置分为基本、预设、构建与诊断四层。

## 示例

```
name     = "example"
profile  = "debug"
packages = [
    "../lib/xero"
]
modules  = [
    "main.xe"
]

[profiles.debug]
opt_level = "o0"        # "o0"

[profiles.release]
opt_level = "o3"

[build]
path    = "build"       # "build"
emit_ir = true          # true

[diag]
print_tokens = false    # false
print_ast    = false    # false

```

## 基本层 Basic

| 字段 | 说明 | 类型 | 默认值 |
| - | - | - | - |
| `name` | 项目名 | `string` | 必填 |
| `profile` | 使用的预设 | `string` | 必填 |
| `packages` | 包集合 | `array<string>` | |
| `modules` | 模块集合 | `array<string>` | 必填 |

## 预设层 Profile

`profiles` 下的每个表为一个预设，表名即预设名，由 `profile` 选用。

| 字段 | 说明 | 类型 | 默认值 |
| - | - | - | - |
| `opt_level` | 优化级别 | `string` | `o0` |

### `opt_level` 的可选值

| 值 | 说明 |
| - | - |
| `o0` | 不优化 |
| `o1` | 轻度优化 |
| `o2` | 中度优化 |
| `o3` | 高度优化 |
| `os` | 以体积为优先优化 |
| `oz` | 更激进地以体积为优先优化 |

## 构建层 Build

| 字段 | 说明 | 类型 | 默认值 |
| - | - | - | - |
| `path` | 产物目录 | `string` | 必填 |
| `emit_ir` | 是否输出中间文件 | `bool` | `true` |

## 诊断层 Diag

| 字段 | 说明 | 类型 | 默认值 |
| - | - | - | - |
| `print_tokens` | 是否打印 Token 流 | `bool` | `false` |
| `print_ast` | 是否打印 Ast | `bool` | `false` |
