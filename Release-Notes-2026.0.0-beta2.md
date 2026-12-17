## 2026.0.0 Beta 2

[« 2026.0.0 Beta 1](./Release-Notes-2026.0.0-beta1) | [2026.0.0 RC 1 »](./Release-Notes-2026.0.0-rc1)

> [!note]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.0.0-beta2)

> [!caution]
> Beta 版本用于功能预览与反馈收集，可能包含未完成的功能与已知缺陷。本文档描述的语法与行为可能随后续 Beta 版本调整，请以最新版本的发行说明为准。

2026.0.0 Beta 2 是 Xero 的第二个公开 Beta 版本，发布于 **2026 年 8 月 16 日**。此次发布对工具链内部架构进行了部分重构：类型系统被拆分为语义层与解释层，使语义分析与运行时解释相互独立；同时错误报告支持行列定位，显著改善了调试体验，并修复了若干已知问题。

| 发行阶段 | 迭代序号 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| Beta | 2 | 2026 年 8 月 16 日 | 2026.0.0 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.0.0-beta2/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.0.0-beta2/xero-windows-x64.tar.gz) |

## 架构

- 类型系统拆分为语义层和解释层：Sema 语义层仅保留类型的语义定义与转换关系，Runtime 解释层承载类型的具体操作。
- 类型定义与解释现独立初始化，于 Parser 完成后统一执行。

## 调试

- 报错支持行列定位：错误与警告可携带源代码行列信息。
- 调试输出统一到 stderr。
- `println` 底层改用 `fwrite`。
- 出现 `LogErr` 时显示标记程序异常退出。

## 修复

- 修复同一作用域内变量名再次声明时被静默覆盖的漏洞。
- 修复无法规约的 Symbols 未能报错的问题。
- 修复 Token 流与 Ast 输出时含转义字符文本的显示问题，支持转义字符可视化。
