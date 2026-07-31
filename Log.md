Xero 的日志系统使用 `log.hpp` 中的 ``Log`` 类及其子类输出运行时的状态信息。以下按模块列出所有实际出现的日志。

## 日志级别

| 类 | 说明 |
| - | - |
| ``Log`` | 基类 |
| ``LogInfo`` | 普通 |
| ``LogWarn`` | 警告 |
| ``LogErr`` | 错误 |
| ``LogStart`` | 阶段开始 |
| ``LogFinish`` | 阶段结束 |

## ``File``

| 代码 | 说明 |
| - | - |
| ``"failed to open file '{}'"`` | 打开文件失败 |

## ``Lexer``

| 代码 | 说明 |
| - | - |
| ``"output tokens"`` | 开始输出 Token |
| ``"output tokens"`` | 完成输出 Token |
| ``"invalid token"`` | 无效的 Token |
| ``"unclosed double quotes of string"`` | 字符串未闭合 |
| ``"unclosed single quotes of char"`` | 字符字面量未闭合 |
| ``"unknown escape '{}'"`` | 未知的转义序列 |
| ``"undefined print name for TokenType"`` | 未定义 TokenType 打印名称 |

## ``Parser``

| 代码 | 说明 |
| - | - |
| ``"output ast"`` | 开始输出 Ast |
| ``"output ast"`` | 完成输出 Ast |
| ``"unclosed brace"`` | 花括号未闭合 |

## ``Runtime``

| 代码 | 示例 |
| - | - |
| ``"program"`` | 程序开始执行 |
| ``"program"`` | 程序完成执行 |
| ``"division by zero"`` | 除零错误 |
| ``"condition must be bool, not {}"`` | 条件语句的条件必须为 ``bool``，而不是 ``i32`` |
| ``"pick must be range, not {}"`` | 选择表达式参数类型必须为 ``range``，而不是 ``string`` |
| ``"call not implemented for type"`` | 该类型未实现该方法 |
| ``"unsupported operator '{}' between '{}' and '{}'"`` | 不支持在 ``i32`` 和 ``char`` 中使用 ``Plus`` 运算符 |
| ``"invalid float format '{}'"`` | 无效的浮点数格式 ``1.2.3`` |
| ``"numeric overflow '{}'"`` | 数字溢出 ``9223372036854775808`` |
| ``"cannot make type '{}' compatible with type '{}'"`` | 无法兼容类型 ``i32`` 到类型 ``string`` |
| ``"assignment with step in '[]' not allowed"`` | 不允许在当前选择表达式中使用步长 |
| ``"iterator type of range must be i32 or i64, not {}"`` | 范围表达式参数类型必须为 ``i32`` 或 ``i64``，而不是 ``string`` |
| ``"failed to generate valid range iterator with '{}' and '{}'"`` | 范围表达式无法通过 ``i32`` 和 ``bool`` 生成有效迭代器 |
| ``"failed to generate valid range iterator with '{}', '{}' and '{}'"`` | 范围表达式无法通过 ``i32`` 和 ``bool`` 生成有效含步长迭代器 |
| ``"unsupported 'for' statement"`` | 不支持的 ``for`` 语句形式 |
| ``"undefined object '{}'"`` | 未定义的对象 ``x`` |
