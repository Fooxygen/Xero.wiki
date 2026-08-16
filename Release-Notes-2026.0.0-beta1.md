## 2026.0.0 Beta 1

> [!NOTE]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.0.0-beta1)

> [!WARNING] 
> Beta 版本用于功能预览与反馈收集，可能包含未完成的功能与已知缺陷。本文档描述的语法与行为可能随后续 Beta 版本调整，请以最新版本的发行说明为准。

2026.0.0 Beta 1 是 Xero 的首个公开版本，也是 2026.0.0 的首个 Beta 版本，发布于 **2026 年 8 月 9 日**。此次发布首次公开了 Xero 的语言能力与工具链，包括静态类型系统、完整的运算符与表达式、范围与数组切片、条件与循环控制、函数与方法、内置函数，以及命令行调试输出与 VS Code 语法高亮。

| 发行阶段 | 版本迭代 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| Beta | 1 | 2026 年 8 月 9 日 | 2026.0.0 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.0.0-beta1/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.0.0-beta1/xero-windows-x64.tar.gz) |

### 语言特性

- 添加单行注释符 `#` 和多行注释符 `## ... ##`。
- 添加变量声明 `id: type = value;` 与赋值语句 `id = value`。
- 添加复合赋值，如 `+=` `-=` `*=` `/=` `%=` `%%=`。
- 添加关系和逻辑运算符，截断取模 `%` 和向下取模 `%%`。
- 添加短路布尔求值。
- 添加范围表达式 `a..b` 和 `a..=b`，支持迭代步长 `a..c..b`。
- 添加选择表达式 `[]`。

### 控制流

- 添加控制流，支持 `if`、`elif` 和 `else` 控制流。
- 添加 `for` 语句，支持范围表达式，支持对 `array` 的遍历。
- 添加 `while` 语句。
- 添加控制语句 `break` 和 `continue`。

### 类型

- 值类型：`none`、`bool`、`i32`、`i64`、`f32`、`f64`、`char`。
- 引用类型：`string`、`stringview`、`array`、`arrayview`、`range`、`function`。
- 支持隐式类型提升与自动转换。

### 函数

- 函数表达式 `fn`：支持参数列表与返回值类型声明 `-> type`，执行后返回函数对象。
- 函数类型 `function`：函数可作为值存储于变量，并通过函数调用表达式调用。
- 支持 `return` 与 `return expr;`，校验返回值类型。

### 内建函数与方法

- 函数：`print`、`println`、`type`、`abs`。
- 字符串方法：`len()`、`clear()`。
- 数组方法：`len()`、`insert()`、`remove()`、`push_front()`、`pop_front()`、`push_back()`、`pop_back()`、`clear()`。
- 视图方法：`len()`、`to_string()`。

### 工具链

- 为 Visual Studio Code 提供语言扩展（语法高亮）。
- 支持携带参数 `--tok | -t` `--ast | -a` 执行程序。
