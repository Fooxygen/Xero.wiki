Xero 的日志系统使用 `log.hpp` 中的 `Log` 类及其子类输出运行时的状态信息。以下按阶段列出所有实际出现的日志，其中错误与警告可附带源码位置。

## 日志级别

| 类 | 标签 | 说明 |
| - | - | - |
| `Log` | | 基类 |
| `LogInfo` | `info` | 普通 |
| `LogWarn` | `warn` | 警告 |
| `LogErr` | `error` | 错误 |
| `LogBuild` |  | 编译流水线阶段完成 |

## `File`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"failed to open file '{}'"` | 打开文件失败 |
| `error` | `"unknown option '{}', try '--help'"` | 未知的命令行选项 |
| `error` | `"unexpected error: {}"` | 未预期的异常 |
| `error` | `"project config path must not be empty"` | 未提供项目配置路径 |
| `error` | `"file path must not be empty"` | 文件路径为空 |

## `Config`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"project: field 'name' must not be empty"` | 项目名缺失或为空 |
| `error` | `"project.packages: '{}' is not an existing directory"` | 包目录不存在 |
| `error` | ``"project.packages: '{}' is not a package, missing `{}`"`` | 缺少包配置文件 |
| `warn` | `"project.packages: '{}' is already listed"` | 包已列出，跳过 |
| `error` | `"project: field 'modules' must not be empty"` | 模块集合缺失或为空 |
| `error` | `"project.modules: '{}' is not an existing file"` | 模块不存在 |
| `error` | ``"project.modules: '{}' is not a file with the extension name `.xe`"`` | 模块扩展名不是 `.xe` |
| `error` | `"project.modules: '{}' is already listed"` | 模块已列出 |
| `error` | `"project: field 'profile' must not be empty"` | 预设名缺失或为空 |
| `error` | `"project.profile: failed to find '{}'"` | 预设未在 `[profiles]` 中定义 |
| `error` | `"project.profile: invalid optimization level '{}'"` | 优化级别非法 |
| `error` | `"failed to parse {} as project config: {}"` | 解析项目配置文件失败 |

## `Context`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"redefinition of alias '{}' in same module"` | 同模块内重复定义别名 |

## `Lexer`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"invalid token"` | 无效的 Token |
| `error` | `"unclosed char literal"` | 字符字面量未闭合 |
| `error` | `"invalid escape '{}'"` | 未知的转义序列 |
| `error` | `"unclosed string literal"` | 字符串字面量未闭合 |

## `Parser`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"invalid rule pattern index"` | 无效的规则模式下标 |
| `error` | `"unclosed brace"` | 花括号未闭合 |
| `error` | `"unexpected token '{}'"` | 意外的 Token |
| `error` | `"parameter of function must be a declaration, not '{}'"` | 函数参数必须为声明式 |
| `error` | `"struct field must end with ';'"` | 结构体字段缺少分号 |
| `error` | `"invalid struct member"` | 非法的结构体成员 |
| `error` | `"enum variant must end with ';'"` | 枚举变体缺少分号 |
| `error` | `"invalid enum member"` | 非法的枚举成员 |
| `error` | `"invalid match branch"` | 非法的匹配分支 |
| `error` | `"unexpected semicolon after struct declaration"` | 结构体声明后多余分号 |
| `error` | `"unexpected semicolon after enum declaration"` | 枚举声明后多余分号 |
| `error` | `"tuple type element must be a type"` | 元组类型元素必须是类型 |
| `error` | `"tuple type must have at least two elements"` | 元组类型至少包含两个元素 |
| `error` | `"destructuring target must be an identifier"` | 解构目标必须是标识符 |
| `error` | `"return type must follow '->'"` | 返回类型必须跟在 `->` 之后 |
| `error` | `"struct literal fields must be all named or all unnamed"` | 结构体字面量字段不能混用具名与省略 |
| `error` | `"enum '{}' must have at least one variant"` | 枚举至少需要一个变体 |
| `error` | `"tuple literal must be comma-separated expressions"` | 元组字面量必须是逗号分隔的表达式 |

## `Sema`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"redefinition of variable '{}' in same scope"` | 同作用域内重复定义变量 |
| `error` | `"undefined variable '{}'"` | 未定义变量 |
| `error` | `"redefinition of constant '{}' in same scope"` | 同作用域内重复定义常量 |
| `error` | `"undefined identifier '{}'"` | 未定义标识符 |
| `error` | `"undefined function '{}'"` | 未定义函数 |
| `error` | `"undefined overload {} of function '{}'"` | 函数未定义该重载 |
| `error` | `"ambiguous overload {} of function '{}'"` | 函数重载存在歧义 |
| `error` | `"undefined overload {} of method '{}'"` | 方法未定义该重载 |
| `error` | `"ambiguous overload {} of method '{}'"` | 方法重载存在歧义 |
| `error` | `"undefined method '{}'"` | 未定义方法 |
| `error` | `"undefined type '{}'"` | 未定义类型 |
| `error` | `"redefinition of type '{}'"` | 重复定义类型 |
| `error` | `"invalid basic type '{}'"` | 无效的基本类型 |
| `error` | `"type '{}' expects {} type parameters, got {}"` | 参数化类型参数数量不符 |
| `error` | `"redefinition of variant '{}' in enum '{}'"` | 枚举中重复定义变体 |
| `error` | `"enum '{}' expects at most {} variants, got {}"` | 枚举变体数量超过上限 |
| `error` | `"module constant cannot have a reference type"` | 模块常量不能使用引用类型 |
| `error` | `"unsupported module constant type '{}'"` | 不支持的模块常量类型 |
| `error` | `"unsupported module variable"` | 不支持的模块变量 |
| `error` | `"constant must have an initializer"` | 常量必须带初始化 |
| `error` | `"cannot make type '{}' compatible with '{}'"` | 类型不兼容 |
| `error` | `"struct '{}' with reference field must be initialized with a struct literal"` | 含引用字段的结构体必须用结构体字面量初始化 |
| `error` | `"reference field '{}' of struct '{}' must be initialized"` | 引用字段必须初始化 |
| `error` | `"cannot make a reference to constant '{}'"` | 不能引用常量 |
| `error` | `"left bound type '{}' must be compatible with right bound type '{}'"` | 范围的左右边界类型不兼容 |
| `error` | `"step type '{}' must be compatible with boundary type '{}'"` | 范围的步长类型与边界类型不兼容 |
| `error` | `"type protocol method '{}' cannot be called directly"` | 类型协议方法不能直接调用 |
| `error` | `"struct declaration must be at module scope"` | 结构体必须在模块作用域声明 |
| `error` | `"enum declaration must be at module scope"` | 枚举必须在模块作用域声明 |
| `error` | `"cyclic definition of struct '{}' by value"` | 结构体按值循环定义 |
| `error` | `"base of field access must be a struct type, not '{}'"` | 字段访问的基类型必须是结构体 |
| `error` | `"struct literal of type '{}' expects at most {} fields, got {}"` | 结构体字面量字段过多 |
| `error` | `"duplicate field '{}' in struct literal of type '{}'"` | 结构体字面量中重复字段 |
| `error` | `"ambiguous path '{}'"` | 路径存在歧义 |
| `error` | `"undefined variant '{}' in enum '{}'"` | 枚举中未定义变体 |
| `error` | `"undefined member '{}' in type '{}'"` | 类型中未定义成员 |
| `error` | `"invalid float format '{}'"` | 无效的浮点数格式 |
| `error` | `"numeric overflow '{}'"` | 数值溢出 |
| `error` | `"cannot assign to constant '{}'"` | 不能给常量赋值 |
| `error` | `"cannot assign to enum variant '{}'"` | 不能给枚举变体赋值 |
| `error` | `"'condition' must be 'bool', not '{}'"` | 条件必须是 `bool` |
| `warn` | `"unreachable pattern"` | 匹配模式不可达 |
| `error` | `"match on type '{}' must have an 'else' pattern"` | 匹配缺少 `else` 分支 |
| `error` | `"duplicate match pattern"` | 重复的匹配模式 |
| `error` | `"match expects {} patterns, got {}"` | 匹配模式数量不符 |
| `error` | `"match target must be an enum, scalar, or struct type, not '{}'"` | 匹配目标类型不支持 |
| `error` | `"type '{}' must be iterable"` | 类型不可迭代 |
| `error` | `"match pattern must be an enum variant"` | 匹配模式必须是枚举变体 |
| `error` | `"match pattern must be a 'bool' literal"` | 匹配模式必须是 `bool` 字面量 |
| `error` | `"match pattern must be a 'char' literal"` | 匹配模式必须是 `char` 字面量 |
| `error` | `"match pattern must be an integer literal"` | 匹配模式必须是整数字面量 |
| `error` | `"struct pattern of type '{}' expects at most {} fields, got {}"` | 结构体模式字段过多 |
| `error` | `"duplicate field '{}' in struct pattern of type '{}'"` | 结构体模式中重复字段 |
| `error` | `"inferred declaration must not be at module scope"` | 推断声明不能在模块作用域 |
| `error` | `"redefinition of field '{}' in struct '{}'"` | 结构体中重复定义字段 |
| `error` | `"redefinition of type protocol method '{}' in enum '{}'"` | 枚举中重复定义协议方法 |
| `error` | `"type parameter must be a type, not '{}'"` | 类型参数必须是类型 |
| `error` | `"destructuring declaration must be a variable"` | 解构声明必须是变量 |
| `error` | `"destructuring source must be a tuple type, not '{}'"` | 解构源必须是元组类型 |
| `error` | `"tuple type '{}' expects {} elements, got {}"` | 元组元素数量不符 |
| `error` | `"inferred declaration must be a variable"` | 推断声明必须是变量 |
| `error` | `"type '{}' is not assignable to '{}'"` | 类型不可赋值 |
| `error` | `"module constant initializer must be a constant expression"` | 模块常量初始化必须是常量表达式 |
| `error` | `"reference type '{}' must be initialized with '&identifier'"` | 引用类型必须使用 `&identifier` 初始化 |
| `error` | `"reference type must have an initializer"` | 引用类型必须带初始化 |
| `error` | `"reference target must be an identifier"` | 引用目标必须是标识符 |
| `error` | `"array element type '{}' must match '{}'"` | 数组元素类型必须一致 |
| `error` | `"function callee must be an identifier or path, not '{}'"` | 函数调用目标必须是标识符或路径 |
| `error` | `"type '{}' is not castable to '{}'"` | 类型不可转换 |
| `error` | `"undefined constructor for type '{}'"` | 类型未定义构造 |
| `error` | `"struct literal type must be a struct type, not '{}'"` | 结构体字面量类型必须是结构体类型 |
| `error` | `"undefined field '{}' in struct '{}'"` | 结构体中未定义字段 |
| `error` | `"match target of constant pattern must be an enum or scalar type, not '{}'"` | 常量模式的目标类型不支持 |
| `error` | `"match pattern must be a '{}' struct"` | 匹配模式必须是结构体 |
| `error` | `"match target of struct pattern must be a struct type, not '{}'"` | 结构体模式的目标不是结构体 |
| `error` | `"constructor of '{}' must return '{}'"` | 构造必须返回所属类型 |
| `error` | `"tuple type must have at least two elements"` | 元组类型至少包含两个元素 |
| `error` | `"ambiguous constructor for type '{}'"` | 类型构造存在歧义 |
| `error` | `"variable name must not be empty"` | 变量名称为空 |

## `Xcompiler`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"failed to lookup target: {}"` | 查找目标平台失败 |
| `error` | `"failed to open file '{}'"` | 打开文件失败 |
| `error` | `"failed to generate object code"` | 目标代码生成失败 |
| `error` | `"failed to find g++"` | 找不到 `g++` 链接器 |
| `error` | `"failed to link object file"` | 链接目标文件失败 |
| `error` | `"undefined type '{}'"` | 未定义类型 |
| `error` | `"unresolved binding type '{}'"` | 未解析的绑定类型 |
| `error` | `"undefined function '{}'"` | 未定义函数 |
| `error` | `"undefined method '{}'"` | 未定义方法 |
| `error` | `"undefined variable '{}'"` | 未定义变量 |
| `error` | `"undefined identifier '{}'"` | 未定义标识符 |
| `error` | `"cannot make type '{}' compatible with '{}'"` | 类型不兼容 |
| `error` | `"undefined implementation of type '{}'"` | 类型未绑定实现 |
| `error` | `"redefinition implementation of function '{}', overload is {}"` | 重复注册函数重载实现 |
| `error` | `"undefined implementation of function '{}', overload it attempts to obtain is {}"` | 未注册函数重载实现 |
| `error` | `"redefinition implementation of method {} for type '{}', overload is {}"` | 重复注册方法重载实现 |
| `error` | `"undefined implementation of method {} for type '{}', overload it attempts to obtain is {}"` | 未注册方法重载实现 |
| `error` | `"undefined implementation of method '{}' for type '{}'"` | 方法未绑定实现 |
| `error` | `"cannot assign to a non-referenceable value"` | 不能给不可引用的值赋值 |
| `error` | `"'break' or 'continue' outside of loop"` | `break` 或 `continue` 位于循环外 |
| `error` | `"cyclic definition of module constant '{}'"` | 模块常量循环定义 |
| `error` | `"identifier '{}' is not a module constant"` | 标识符不是模块常量 |
| `error` | `"path is not a module constant or enum variant"` | 路径不是模块常量或枚举变体 |
| `error` | `"expression '{}' is not a module constant expression"` | 表达式不是模块常量表达式 |
| `error` | `"invalid module constant expression"` | 无效的模块常量表达式 |
| `error` | `"unsupported operator '{}' in module constant expression"` | 模块常量表达式不支持该运算符 |
| `error` | `"undefined implementation of type protocol method '@print' for type '{}'"` | 类型缺少 `@print` 实现 |
| `error` | `"file path must not be empty"` | 文件路径为空 |
| `error` | `"type '{}' is not castable to '{}'"` | 类型不可转换 |
| `error` | `"module constant type '{}' is not castable to '{}'"` | 模块常量类型不可转换 |
| `error` | `"type '{}' is incompatible with '{}'"` | 类型不兼容 |

## `Undefined`

| 分类 | 信息 | 示例 |
| - | - | - |
| `error` | `"unhandled ast node '{}'"` | 依赖扫描遇到未处理的 Ast 节点 |
