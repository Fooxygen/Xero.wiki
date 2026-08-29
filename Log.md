Xero 的日志系统使用 `log.hpp` 中的 `Log` 类及其子类输出运行时的状态信息。以下按模块列出所有实际出现的日志。

日志输出会标注模块，错误与警告可附带源码位置（行列）。

## 日志级别

| 类 | 符号 | 说明 |
| - | - | - |
| `Log` | | 基类 |
| `LogInfo` | 💬 | 普通 |
| `LogWarn` | 🚧 | 警告 |
| `LogErr` | 🚨 | 错误 |
| `LogStart` | 🔵 | 阶段开始 |
| `LogFinish` | 🟢 | 阶段结束 |

## `File`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | `"empty file path"` | 文件路径为空 |
| 🚨 | `"failed to open file '{}'"` | 打开文件失败 |
| 🚨 | `"usage: xero.exe <file.xe> [--ast] [--tok]"` | 缺少命令行参数 |

## `Lexer`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🔵 | `"output tokens"` | 开始输出 Token 流 |
| 🟢 | `"output tokens"` | 完成输出 Token 流 |
| 🚨 | `"invalid token"` | 无效的 Token |
| 🚨 | `"unclosed double quotes of string"` | 字符串字面量未闭合 |
| 🚨 | `"unclosed single quotes of char"` | 字符字面量未闭合 |
| 🚨 | `"unknown escape '{}'"` | 未知的转义序列 |
| 🚨 | `"char literal must contain exactly one character"` | 字符字面量只能包含 1 个字符 |
| 🚧 | `"undefined print name for TokenType"` | 有 TokenType 未定义打印名称 |

## `Parser`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🔵 | `"output ast"` | 开始输出 Ast |
| 🟢 | `"output ast"` | 完成输出 Ast |
| 🚨 | `"invalid rule pattern index"` | 无效的规则模式下标 |
| 🚨 | `"reduce failed with '{}' symbols unprocessed"` | 规约失败，存在 5 个未能规约的符号 |
| 🚨 | `"unclosed brace"` | 花括号未闭合 |

## `Sema`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | `"empty variable declared name"` | 变量声明名称为空 |
| 🚨 | `"redefinition of variable '{}' in same scope"` | 在当前作用域内重复定义变量 `x` |
| 🚨 | `"undefined variable '{}'"` | 未定义变量 `i` |
| 🚨 | `"undefined identifier '{}'"` | 未定义标识符 `name` |
| 🚨 | `"undefined function '{}'"` | 未定义函数 `get` |
| 🚨 | `"undefined overload {} for function '{}'"` | 函数 `add` 未定义签名 `(i32, i32)` 的重载 |
| 🚨 | `"undefined type '{}'"` | 未定义类型 `name` |
| 🚨 | `"redefinition of type '{}'"` | 重定义类型 `i32` |
| 🚨 | `"invalid basic type '{}'"` | 无效的基础类型 `array[=i32=]` |
| 🚨 | `"invalid type parameter '{}'"` | 无效的参数化类型的参数 `i32` |
| 🚨 | `"invalid float format '{}'"` | 无效的浮点数格式 `3.14.15926` |
| 🚨 | `"cannot make type '{}' compatible with '{}'"` | 类型 `i32` 无法兼容类型 `char` |
| 🚨 | `"type '{}' expects {} type parameter(s), got {}"` | 类型 `array` 期望 `1` 个参数，取得 `2` 个参数 |
| 🚨 | `"'left bound type of range' must be compatible with 'right bound type of range'"` | 范围的左右边界类型不兼容 |
| 🚨 | `"'step type of range' must be compatible with 'boundary type of range'"` | 范围的步长类型与边界类型不兼容 |
| 🚨 | `"'condition' must be 'bool', not '{}'"` | 条件必须是 `bool`，而不是 `i32` |
| 🚨 | `"numeric overflow '{}'"` | 数字 `3.9999999999999999999999999999999999` 溢出 |

## `Xcompiler`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | `"failed to open file '{}'"` | 打开文件失败 `build/main/obj/main.o` |
| 🚨 | `"failed to lookup target: {}"` | 查找目标平台失败 |
| 🚨 | `"failed to generate object code"` | 目标代码生成失败 |
| 🚨 | `"failed to find g++"` | 找不到 `g++` 链接器 |
| 🚨 | `"failed to link object file"` | 链接目标文件失败 |
| 🚨 | `"undefined type '{}'"` | 未定义类型 `char` |
| 🚨 | `"cannot make type '{}' compatible with '{}'"` | 类型 `i32` 无法兼容类型 `string` |
| 🚨 | `"undefined function '{}'"` | 未定义函数 `foo` |
| 🚨 | `"undefined variable '{}'"` | 未定义变量 `x` |
| 🚨 | `"undefined type with implementation '{}'"` | 实现 `i32` 未关联语义类型 |
| 🚨 | `"undefined implementation of type '{}', signature it attempts to obtain is {}"` | 类型 `array` 未绑定实现 |
| 🚨 | `"undefined implementation of method {} for type '{}', signature it attempts to obtain is {}"` | 类型 `i32` 未注册方法 `plus` 的实现，尝试获取的签名是 `(i32, i32)` |
| 🚨 | `"redefinition implementation of function '{}', signature is {}"` | 重复注册函数 `add` 的实现，签名是 `(i32, i32)` |
| 🚨 | `"redefinition implementation of method {} for type '{}', signature is {}"` | 类型 `i32` 重复注册方法实现 `sub`，签名是 `(i32, i32) |
| 🚨 | `"cannot cast type from '{}' to '{}'"` | 无法从 `i64` 转换为 `i32` |
| 🚨 | `"redefinition implementation of function, signature is {}"` | 重复注册签名 `(i32, i32)` 的函数实现 |
| 🚨 | `"undefined implementation {} of function"` | 未注册签名 `(i32, i32)` 的函数实现 |
