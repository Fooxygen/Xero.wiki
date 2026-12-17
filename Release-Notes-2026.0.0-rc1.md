## 2026.0.0 RC 1

[« 2026.0.0 Beta 2](./Release-Notes-2026.0.0-beta2) | [2026.0.0 »](./Release-Notes-2026.0.0)

> [!note]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.0.0-rc1)

> [!warning]
> RC 版本仅关注漏洞修复，不再引入功能变更。本文档描述的语法与行为可能与最终 Release 版本存在细微差异，请以最新版本的发行说明为准。

2026.0.0 RC 1 是 Xero 的第一个候选发布版本，发布于 **2026 年 8 月 23 日**。此次发布标志着语义分析与编译框架的建立：引入符号表与语义解析，实现字面量推断与类型填充；类型系统拆分为基本类型与参数化类型；函数与方法、内置与自定义的调用模型得到统一；并同步推动 Runtime 复用 Sema 分析结果优化执行。此外还修复了若干对象克隆与语义检查方面的漏洞，并将原有的 Nightly 通道更名为 Snapshot。

| 发行阶段 | 迭代序号 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| RC | 1 | 2026 年 8 月 23 日 | 2026.0.0 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.0.0-rc1/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.0.0-rc1/xero-windows-x64.tar.gz) |

## 架构

### 语义分析与编译框架

- 引入 `SymbolTable` 符号表与语义解析，实现字面量类型推断与表达式类型填充。
- 条件语句（`if`/`elif`/`else`）与 `while` 循环的 `Condition` 在编译期进行类型检查。
- Runtime复用 Sema 的分析结果，优化解释执行。

### 类型系统

- `Type` 拆分为基本类型与参数化类型，例如基本类型 `array` 与参数化类型 `array[=i32=]`。
- 参数化类型通过 `[=` 与 `=]` 复合符号组表示参数，支持嵌套使用。
- 方法查找、类型转换、空值创建等操作，仅依赖类型基类，而在操作语义细节时才使用类型参数。
- `range` 现为参数化类型 `range[=T=]`，`ForStmt` 重新支持对 `range` 的迭代，边界和步长具有方向性。

### 函数

- 统一函数与方法、内置与自定义的调用模型。
- `FnSymbol` 统一函数标识，参数由定长段与无限长段组合，无限长段的元素类型一致。
- `Function` 实现分为 Native 与 Lang。
- Sema 注册内建函数与方法，Runtime 执行其实现；废弃 Runtime 的 `FnTable`。

### 模块

- 拆分 Type 与 Method 模块，分类整理，并统一 include 风格。

## 修复

- 修复 `NumConst`、`RangeExpr` 克隆时未复制解析值字段（`resolved_value_`、迭代值字段）的漏洞。
- 修复 Sema 未检查函数是否为空返回类型的漏洞。
- 修复 Sema 对空数组强制获取元素类型的漏洞。
- 修复 `DeclExpr` 针对 `TypeExpr` 输出 Ast 时的错误访问，并补全 `FnExpr` 返回类型对 `TypeExpr` 的适配。

## 其他

- 新增 Snapshot 通道，替代原有的 Nightly 通道。
- 补全语法高亮。
- 调整若干 Log 信息，规范代码风格并修正拼写。
  