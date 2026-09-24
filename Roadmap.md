# 技术路线

## 工具链

- **Lexer 词法分析**：读取源代码文件，生成 `Token` 流；
- **Parser 语法分析**：消费 `Token` 流，构建 `Ast`；
- **Sema 语义分析**：遍历 `Ast`，完成符号收集、类型推断与编译期检查；
- **Xcompiler 编译器**：基于 LLVM，进行 IR 生成、优化、目标文件链接、可执行文件生成；

## 后端演进

Xero 曾同时维护 **Xengine 解释器** 与 **Xcompiler 编译器** 两条路线，其中 Xengine 用于快速体验与验证语言特性。

自 **2026.1.0 Snapshot** 起，**Xengine 解释器已废除**，Xcompiler 编译器成为唯一的执行后端。曾由 Xengine 实现的功能，将在 Xcompiler 中逐步补全。

## 尚未对齐的功能

| 类别 | 功能 |
| - | - |
| 类型 | `function` |
