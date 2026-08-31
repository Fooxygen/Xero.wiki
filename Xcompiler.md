<img src="https://cdn.jsdelivr.net/gh/Fooxygen/Xero@main/docs/images/brand_xcompiler.png" style="margin=0">

# 编译器

编译器（Xcompiler）是 Xero 唯一的执行后端，基于 LLVM 构建。

它接收 Sema 处理过的 `Ast` 与函数签名表，生成中间表示（IR），优化后产出目标代码，并链接为可执行程序。

## 编译流水线

| 阶段 | 动作 | 产物 |
| - | - | - |
| IR 生成 | 遍历 `Ast` 生成 LLVM IR | 内存中的 `Module` |
| IR 输出 | 写入 `.ll` 文本 | `build/{模块}/ir/{模块}.ll` |
| IR 优化 | LLVM 优化管线（O2） | 优化后的 `Module` |
| 目标代码 | 生成对象文件 | `build/{模块}/obj/{模块}.o` |
| 链接 | 调用 `g++` 链接 | `build/{模块}/{模块}.exe` |

## 产物

编译产物全部位于 `build/{Module}/` 目录下，其中 `{Module}` 为源代码文件名（不含扩展名）。

## 当前能力

已支持基础类型（`bool`、`i32`、`i64`、`f32`、`f64`）的运算与内置函数 `print` / `println`，以及变量声明、运算、赋值、返回等基础语句。方法调用等部分能力尚在补全。

关于函数与方法的实现如何在 Xcompiler 中绑定，见 [函数与方法](./Fn-and-Method)；关于类型实现，见 [类型系统](./Type)。
