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
| 🚨 | `"invalid rule pattern index"` | 无效的规则模式索引 |
| 🚨 | `"reduce failed with '{}' symbols unprocessed"` | 规约失败，存在 5 个未能规约的符号 |
| 🚨 | `"unclosed brace"` | 花括号未闭合 |

## `Sema`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | `"empty declared name"` | 空的声明名称 |
| 🚨 | `"duplicate definition of '{}' in same scope"` | 在当前作用域内重复定义符号 `x` |
| 🚨 | `"undefined symbol '{}'"` | 未定义符号 `symbol` |
| 🚨 | `"undefined type '{}'"` | 未定义类型 `name` |
| 🚨 | `"undefined identifier '{}'"` | 未定义标识符 `name` |
| 🚨 | `"undefined function '{}'"` | 未定义函数 `get` |
| 🚨 | `"undefined method '{}' on type '{}'"` | 未定义于类型 `string` 上的方法 `minus` |
| 🚨 | `"existing type '{}'"` | 已定义类型 `i32` |
| 🚨 | `"cannot make type '{}' compatible with '{}'"` | 类型 `i32` 无法兼容类型 `char` |
| 🚨 | `"type '{}' expects {} type parameter(s), got {}"` | 类型 `array` 期望 `1` 个参数，取得 `2` 个参数 |
| 🚨 | `"function '{}' expects {} type parameter(s), got {}"` | 函数 `add` 期望 `(i32, i32)`，取得 `(f64, string)` |
| 🚨 | `"'{}' must be '{}', not '{}'"` | 选择运算符参数必须为 `range`，而不是 `bool` |
| 🚨 | `"invalid type parameter '{}'"` | 无效的类型参数 `Exprs` |
| 🚨 | `"invalid float format '{}'"` | 无效的浮点数格式 `3.14.15926` |
| 🚨 | `"invalid base type '{}'"` | 无效的基础类型 `array[=i32=]` |
| 🚨 | `"numeric overflow '{}'"` | 数字 `3.9999999999999999999999999999999999` 溢出 |

## `Xcompiler`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | `"failed to open file '{}'"` | 打开文件失败 `build/main/obj/main.o` |
| 🚨 | `"failed to lookup target: {}"` | 查找目标平台失败 |
| 🚨 | `"failed to generate object code"` | 目标代码生成失败 |
| 🚨 | `"failed to find g++"` | 找不到 `g++` 链接器 |
| 🚨 | `"failed to link object file"` | 链接目标文件失败 |

## `Xengine`

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | `"division by zero"` | 除零错误 |
| 🚨 | `"array index out of bounds"` | 数组越界 |
| 🚨 | `"empty declared name"` | 空的声明名称 |
| 🚨 | `"duplicate definition of '{}' in same scope"` | 在当前作用域内重复定义符号 `x` |
| 🚨 | `"undefined obj '{}'"` | 未定义对象 `a` |
| 🚨 | `"undefined function '{}'"` | 未定义函数 `call` |
| 🚨 | `"undefined method '{}' on type '{}'"` | 未定义于类型 `string` 上的方法 `minus` |
| 🚨 | `"existing type '{}'"` | 已定义类型 `i32` |
| 🚨 | `"cannot make type '{}' compatible with '{}'"` | 类型 `i32` 无法兼容类型 `char` |
| 🚨 | `"cannot make empty value for type '{}'"` | 无法创建类型 `arrayview` 的空值 |
| 🚨 | `"cannot assign to '{}'"` | 不能对空的数组视图赋值 |
| 🚨 | `"unsupported operator '{}' between '{}' and '{}'"` | 不支持运算符 `add` 应用于 `i32` 和 `string` 之间 |
| 🚨 | `"'{}' must be '{}', not '{}'"` | 选择运算符参数必须为 `range`，而不是 `bool` |
| 🚨 | `"assignment with step in '[]' not allowed"` | 选择运算符中不允许使用步长 |
| 🚨 | `"missing return in function"` | 函数声明了返回类型但缺少 `return` |
| 🚨 | `"'break' outside of loop"` | 在循环外使用 `break` |
| 🚨 | `"'continue' outside of loop"` | 在循环外使用 `continue` |
| 🚨 | `"'return' outside of function"` | 在函数外使用 `return` |
| 🚨 | `"unsupported '{}' in '{}' statement"` | 不支持在 `for` 语句上使用 `char` |
