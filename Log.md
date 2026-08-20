Xero 的日志系统使用 `log.hpp` 中的 ``Log`` 类及其子类输出运行时的状态信息。以下按模块列出所有实际出现的日志。

日志输出会标注模块，错误与警告可附带源码位置（行列）。

## 日志级别

| 类 | 符号 | 说明 |
| - | - | - |
| ``Log`` | | 基类 |
| ``LogInfo`` | 💬 | 普通 |
| ``LogWarn`` | 🚧 | 警告 |
| ``LogErr`` | 🚨 | 错误 |
| ``LogStart`` | 🔵 | 阶段开始 |
| ``LogFinish`` | 🟢 | 阶段结束 |

## ``File``

| 分类 | 信息 | 说明 |
| - | - | - |
| 🚨 | ``"empty file path"`` | 文件路径为空 |
| 🚨 | ``"failed to open file '{}'"`` | 打开文件失败 |
| 🚨 | ``"usage: xero.exe <file.xe> [--ast] [--tok]"`` | 缺少命令行参数 |

## ``Lexer``

| 分类 | 信息 | 说明 |
| - | - | - |
| 🔵 | ``"output tokens"`` | 开始输出 Token 流 |
| 🟢 | ``"output tokens"`` | 完成输出 Token 流 |
| 🚨 | ``"invalid token"`` | 无效的 Token |
| 🚨 | ``"unclosed double quotes of string"`` | 字符串未闭合 |
| 🚨 | ``"unclosed single quotes of char"`` | 字符字面量未闭合 |
| 🚨 | ``"unknown escape '{}'"`` | 未知的转义序列 |
| 🚧 | ``"undefined print name for TokenType"`` | 未定义 TokenType 打印名称 |

## ``Parser``

| 分类 | 信息 | 说明 |
| - | - | - |
| 🔵 | ``"output ast"`` | 开始输出 Ast |
| 🟢 | ``"output ast"`` | 完成输出 Ast |
| 🚨 | ``"unclosed brace"`` | 花括号未闭合 |

## ``Sema``

| 分类 | 信息 | 说明 |
| - | - | - |
| 🚧 | ``"cannot convert type '{}' to itself"`` | 不能转换类型到自身 |
| 🚨 | ``"empty declared name"`` | 声明了空名称 |
| 🚨 | ``"duplicate definition of '{}' in same scope"`` | 同一作用域重复定义 |
| 🚨 | ``"undefined symbol '{}'"`` | 未定义的符号 |
| 🚨 | ``"undefined type '{}'"`` | 未定义的类型 |
| 🚨 | ``"existing type '{}'"`` | 重复注册类型 |
| 🚨 | ``"'{}' is not a identifier"`` | 名称不是标识符 |
| 🚨 | ``"invalid type parameter"`` | 无效的类型参数 |
| 🚨 | ``"cannot use parameterized type '{}' as base type"`` | 参数化类型不能作为基类 |
| 🚨 | ``"type '{}' expects {} type parameter(s), got {}"`` | 类型参数个数不匹配 |
| 🚨 | ``"cannot match type '{}' to type '{}'"`` | 无法匹配类型 |
| 🚨 | ``"'{}' expects {}, got {}"`` | 实参与函数签名不匹配 |
| 🚨 | ``"no method '{}' on type '{}'"`` | 类型上无此方法 |
| 🚨 | ``"condition must be bool, not {}"`` | 条件必须为 ``bool``，而不是 ``i32`` |
| 🚨 | ``"invalid float format '{}'"`` | 无效的浮点数格式 |
| 🚨 | ``"numeric overflow '{}'"`` | 数字溢出 |

## ``Runtime``

| 分类 | 信息 | 示例 |
| - | - | - |
| 🚨 | ``"division by zero"`` | 除零错误 |
| 🚨 | ``"array index out of bounds"`` | 数组下标越界 |
| 🚨 | ``"assignment with step in '[]' not allowed"`` | 选择表达式不允许使用步长 |
| 🚨 | ``"pick must be range, not {}"`` | 选择参数必须为 ``range`` |
| 🚨 | ``"iterator type of range must be i32 or i64, not {}"`` | 范围迭代器类型必须为 ``i32`` 或 ``i64`` |
| 🚨 | ``"failed to generate valid range iterator with '{}' and '{}'"`` | 无法生成有效迭代器 |
| 🚨 | ``"failed to generate valid range iterator with '{}', '{}' and '{}'"`` | 无法生成有效含步长迭代器 |
| 🚨 | ``"unsupported 'for' statement"`` | 不支持的 ``for`` 语句形式 |
| 🚨 | ``"unsupported operator '{}' between '{}' and '{}'"`` | 不支持的运算符 |
| 🚨 | ``"cannot match type '{}' to type '{}'"`` | 无法匹配类型 |
| 🚨 | ``"cannot make type '{}' compatible with '{}'"`` | 无法兼容类型 |
| 🚨 | ``"undefined object '{}'"`` | 未定义的对象 |
| 🚨 | ``"undefined function '{}'"`` | 未定义的函数 |
| 🚨 | ``"no method '{}' on type '{}'"`` | 类型上无此方法 |
| 🚨 | ``"call not implemented for type"`` | 该类型未实现该方法 |
| 🚨 | ``"method '{}' not implemented"`` | 未实现的方法 |
| 🚨 | ``"cannot assign to empty arrayview"`` | 不能对空的数组视图赋值 |
| 🚨 | ``"cannot assign to empty stringview"`` | 不能对空的字符串视图赋值 |
| 🚨 | ``"empty function"`` | 调用空的函数对象 |
| 🚨 | ``"missing return in function"`` | 声明了返回类型但缺少 ``return`` |
| 🚨 | ``"number literal not resolved"`` | 数字字面量未解析 |
| 🚨 | ``"number literal must be i32, i64, f32 or f64, not {}"`` | 数字字面量类型必须为数值类型 |
| 🚨 | ``"empty declared name"`` | 声明了空名称 |
| 🚨 | ``"duplicate definition of '{}' in same scope"`` | 同一作用域重复定义 |
| 🚨 | ``"cannot make empty value for type '{}'"`` | 无法创建该类型的空值 |
| 🚨 | ``"method 'clone()' not implemented for type"`` | 类型未实现 ``clone`` |
| 🚨 | ``"method 'destroy()' not implemented for type"`` | 类型未实现 ``destroy`` |
| 🚨 | ``"method 'to_string()' not implemented for type"`` | 类型未实现 ``to_string`` |
| 🚨 | ``"method 'assign()' not implemented for type"`` | 类型未实现 ``assign`` |
| 🚨 | ``"'break' outside of loop"`` | 在循环外使用 ``break`` |
| 🚨 | ``"'continue' outside of loop"`` | 在循环外使用 ``continue`` |
| 🚨 | ``"'return' outside of function"`` | 在函数外使用 ``return`` |
