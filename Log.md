Xero 的日志系统使用 `log.hpp` 中的 `Log` 类及其子类输出运行时的状态信息。以下按流水线阶段列出所有实际出现的日志。

日志输出会标注流水线阶段，错误与警告可附带源码位置（行列）。

## 日志级别

| 类 | 标签 | 说明 |
| - | - | - |
| `Log` | | 基类 |
| `LogInfo` | `[info]` | 普通 |
| `LogWarn` | `[warn]` | 警告 |
| `LogErr` | `[err]` | 错误 |
| `LogDone` | ` done` | 阶段完成 |

日志格式为 `[阶段][行列][标签] 信息`，各标签以不同颜色区分。

## `File`

| 分类 | 信息 | 示例 |
| - | - | - |
| `[err]` | `"empty file path"` | 文件路径为空 |
| `[err]` | `"failed to open file '{}'"` | 打开文件失败 |
| `[err]` | `"usage: xero.exe <xero.project.toml>"` | 缺少命令行参数 |
| `[err]` | `"unexpected error: {}"` | 未预期的异常 |

## `Config`

| 分类 | 信息 | 示例 |
| - | - | - |
| `[err]` | `"failed to parse {} as config of project: {}"` | 解析项目配置文件失败 |
| `[err]` | `"project: field 'name' must not be empty"` | 项目名缺失或为空 |
| `[err]` | `"project: field 'modules' must not be empty"` | 模块组缺失或为空 |
| `[err]` | `"project.modules: '{}' is not an existing file"` | 模块不存在 |
| `[err]` | `"project.modules: '{}' is already listed"` | 模块已列出 |
| `[err]` | `"project.profile: failed to find '{}'"` | 预设未在 `[profiles]` 中定义 |
| `[err]` | `"project.build: field 'path' must not be empty"` | 产物路径缺失或为空 |

## `Lexer`

| 分类 | 信息 | 示例 |
| - | - | - |
| `[err]` | `"invalid token"` | 无效的 Token |
| `[err]` | `"unclosed single quotes of char"` | 字符字面量未闭合 |
| `[err]` | `"unknown escape '{}'"` | 未知的转义序列 |
| `[err]` | `"unclosed double quotes of string"` | 字符串字面量未闭合 |
| `[err]` | `"invalid utf8 leading byte 0x{:02x}"` | UTF-8 首字节非法 |
| `[err]` | `"invalid unicode codepoint U+{:X}"` | UTF-8 码点越界 |
| `[err]` | `"invalid utf8 sequence"` | UTF-8 字节序列非法 |
| `[warn]` | `"undefined print name for TokenType"` | 有 TokenType 未定义打印名称 |

## `Parser`

| 分类 | 信息 | 示例 |
| - | - | - |
| `[err]` | `"invalid rule pattern index"` | 无效的规则模式下标 |
| `[err]` | `"reduce failed with '{}' symbols unprocessed"` | 规约失败，存在 5 个未能规约的符号 |
| `[err]` | `"unclosed brace"` | 花括号未闭合 |

## `Sema`

| 分类 | 信息 | 示例 |
| - | - | - |
| `[err]` | `"empty variable declared name"` | 变量声明名称为空 |
| `[err]` | `"redefinition of variable '{}' in same scope"` | 在当前作用域内重复定义变量 `x` |
| `[err]` | `"undefined variable '{}'"` | 未定义变量 `i` |
| `[err]` | `"undefined identifier '{}'"` | 未定义标识符 `name` |
| `[err]` | `"undefined function '{}'"` | 未定义函数 `get` |
| `[err]` | `"undefined signature {} for function '{}'"` | 函数 `add` 未定义签名 `(i32, i32)` |
| `[err]` | `"undefined signature {} for method '{}'"` | 方法 `len` 未定义签名 `(i32)` |
| `[err]` | `"undefined type '{}'"` | 未定义类型 `name` |
| `[err]` | `"unresolved binding type '{}'"` | 未解析绑定类型 `T` |
| `[err]` | `"redefinition of type '{}'"` | 重定义类型 `i32` |
| `[err]` | `"invalid basic type '{}'"` | 无效的基本类型 `array[=i32=]` |
| `[err]` | `"invalid type parameter '{}'"` | 无效的参数化类型的参数 `i32` |
| `[err]` | `"invalid float format '{}'"` | 无效的浮点数格式 `3.14.15926` |
| `[err]` | `"numeric overflow '{}'"` | 数字 `3.9999999999999999999999999999999999` 溢出 |
| `[err]` | `"cannot make type '{}' compatible with '{}'"` | 类型 `i32` 无法兼容类型 `char` |
| `[err]` | `"type '{}' expects {} type parameter(s), got {}"` | 类型 `array` 期望 `1` 个参数，取得 `2` 个参数 |
| `[err]` | `"'left bound type of range' must be compatible with 'right bound type of range'"` | 范围的左右边界类型不兼容 |
| `[err]` | `"'step type of range' must be compatible with 'boundary type of range'"` | 范围的步长类型与边界类型不兼容 |
| `[err]` | `"'condition' must be 'bool', not '{}'"` | 条件必须是 `bool`，而不是 `i32` |
| `[err]` | `"cannot reference a non-referenceable value"` | 对字面量等不可引用值取引用 |
| `[err]` | `"reference type must be initialized with a value"` | 引用类型声明未带初始值 |
| `[err]` | `"cannot assign non-reference value to reference type '{}'"` | 用非标识符初始化引用类型 `i32&` |
| `[err]` | `"parameter of function must be a declaration, not '{}'"` | 函数参数必须为声明式，而不是 `name` |

## `Xcompiler`

| 分类 | 信息 | 示例 |
| - | - | - |
| `[err]` | `"failed to lookup target: {}"` | 查找目标平台失败 |
| `[err]` | `"empty file path"` | 输出文件路径为空 |
| `[err]` | `"failed to open file '{}'"` | 打开文件失败 `build/{proj-profile}/obj/{proj}.o` |
| `[err]` | `"failed to generate object code"` | 目标代码生成失败 |
| `[err]` | `"failed to find g++"` | 找不到 `g++` 链接器 |
| `[err]` | `"failed to link object file"` | 链接目标文件失败 |
| `[err]` | `"undefined type '{}'"` | 未定义类型 `char` |
| `[err]` | `"cannot make type '{}' compatible with '{}'"` | 类型 `i32` 无法兼容类型 `string` |
| `[err]` | `"undefined function '{}'"` | 未定义函数 `foo` |
| `[err]` | `"undefined variable '{}'"` | 未定义变量 `x` |
| `[err]` | `"undefined type with implementation '{}'"` | 实现 `i32` 未关联语义类型 |
| `[err]` | `"undefined implementation of type '{}'"` | 类型 `array` 未绑定实现 |
| `[err]` | `"undefined implementation of method {} for type '{}', signature it attempts to obtain is {}"` | 类型 `i32` 未注册方法 `@plus` 的实现，尝试获取的签名是 `(i32, i32)` |
| `[err]` | `"unsupported method '{}'"` | 方法 `@foo` 没有可用的实现 |
| `[err]` | `"redefinition implementation of function '{}', signature is {}"` | 重复注册函数 `add` 的实现，签名是 `(i32, i32)` |
| `[err]` | `"redefinition implementation of method {} for type '{}', signature is {}"` | 类型 `i32` 重复注册方法实现 `@minus`，签名是 `(i32, i32)` |
| `[err]` | `"undefined implementation of function '{}', signature it attempts to obtain is {}"` | 未注册签名 `(i32, i32)` 的函数实现 |
| `[err]` | `"cannot cast type from '{}' to '{}'"` | 无法从 `i64` 转换为 `i32` |
| `[err]` | `"'break' or 'continue' outside of loop"` | `break` 或 `continue` 不能位于循环外 |
