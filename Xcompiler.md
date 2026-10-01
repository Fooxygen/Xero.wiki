<img src="https://cdn.jsdelivr.net/gh/Fooxygen/Xero@main/docs/images/brand_xcompiler.png" style="margin=0">

# 代码生成

代码生成 Xcompiler 基于 LLVM 构建，接收 Sema 处理过的 `Ast` 与函数表，生成 IR，经 LLVM 优化后产出目标代码，并由链接器链接为可执行程序。

## 流水线

| 阶段 | 动作 | 产物 |
| - | - | - |
| IR 生成 | 生成 LLVM IR | 内存中的 `Module` |
| IR 优化 | 使用 LLVM 优化管线 | 优化后的 `Module` |
| IR 输出 | 生成 `.ll` 文件 | `build/{proj-profile}/ir/{proj}.ll` |
| 目标代码 | 生成 `.o` 文件 | `build/{proj-profile}/obj/{proj}.o` |
| 链接 | 调用 `g++` 链接 | `build/{proj-profile}/{proj}.exe` |

## 产物

编译产物全部位于 `build/{proj-profile}/` 目录下。
