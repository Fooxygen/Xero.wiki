<img src="images/brand_xcompiler.png" style="margin=0">

# 编译器

编译器（Xcompiler）负责将经过 Sema 解析的 `Ast` 编译为可执行程序。它基于 LLVM 构建，承担 IR 生成、IR 优化、目标代码生成与链接四个阶段。

## LLVM 编译管线

Xcompiler 沿单条流水线依次执行，产物输出到 `build/{module_name}` 目录：

```
Exec(root) → IROutput → Optimizer → ObjectCodeOutput → Linker(g++)
```

| 阶段 | 动作 | 产物 |
| - | - | - |
| `IRGen::Exec` | 遍历 `Ast` 生成 LLVM IR | 内存中的 `Module` |
| `IRGen::IROutput` | 输出 IR 文本 | `build/{module_name}/ir/{module_name}.ll` |
| `Optimizer::Run` | 运行 LLVM 优化管线 | 优化的 `Module` |
| `IRGen::ObjectCodeOutput` | 生成目标代码 | `build/{module_name}/obj/{module_name}.o` |
| Linker | 调用 `g++` 链接目标文件 | `build/{module_name}/{module_name}.exe` |

## IRGen

`IRGen` 持有 `LLVMContext`、`Module`、`IRBuilder` 与 `ValueTable`，为每种 `Ast` 节点类型提供 `Exec()` 重载方法，将抽象语法树翻译为 LLVM IR。

工作流与 IR 生成分离：

- `IROutput(path)`：将 `Module` 以文本形式写入指定路径；
- `ObjectCodeOutput(path)`：初始化目标信息（Triple、CPU、特性），配置 `TargetMachine`，经 Legacy `PassManager` 产出对象文件。

## Optimizer

`Optimizer::Run(module, level)` 基于 LLVM `PassBuilder` 构建 per-module 默认管线，并注册各类 Analysis Manager 及其跨层代理，随后以指定优化级别运行优化。

当前编译流程使用 `llvm::OptimizationLevel::O2` 优化目标模块。

## 链接

目标代码通过系统 `g++` 链接为可执行文件。链接失败时返回非零退出状态并抛出错误。

编译器需要可用的 `g++`，否则无法完成链接阶段。
