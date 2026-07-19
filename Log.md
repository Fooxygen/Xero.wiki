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
| ``"unclosed string"`` | 字符串未闭合 |
| ``"unknown escape '{}'"`` | 未知的转义序列 |
| ``"undefined print name for TokenType"`` | 未定义 TokenType 打印名称 |

## ``Parser``

| 代码 | 说明 |
| - | - |
| ``"output ast"`` | 开始输出 Ast |
| ``"output ast"`` | 完成输出 Ast |
| ``"unclosed brace"`` | 花括号未闭合 |
| ``"undefined print name for AstNode"`` | AstNode 未定义打印名称 |

## ``Runtime``

| 代码 | 说明 |
| - | - |
| ``"program"`` | 程序开始执行 |
| ``"program"`` | 程序完成执行 |
| ``"division by zero"`` | 除零错误 |
| ``"condition must be bool"`` | 条件语句的条件必须为 ``bool`` |
| ``"call not implemented for type"`` | 该类型未实现该方法 |
| ``"incompatible types '{}' and '{}'"`` | 不兼容的类型，无法运算 |
| ``"unsupported operator '{}'"`` | 不支持的运算符 |
| ``"unsupported negation for '{}'"`` | 不支持对该类型执行取负运算 |
| ``"invalid float format '{}'"`` | 无效的浮点数格式 |
| ``"numeric overflow '{}'"`` | 数字溢出 |
| ``"cannot assign type '{}' to type '{}'"`` | 无法赋值到目标类型 |
| ``"range failed to produce a valid iterator with '{}' and '{}'"`` | 范围表达式无法生成有效迭代器 |
| ``"invalid range iterator type '{}'"`` | 无效的范围迭代器类型 |
| ``"undefined object '{}'"`` | 未定义的对象 |
