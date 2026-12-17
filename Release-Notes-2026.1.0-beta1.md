## 2026.1.0 Beta 1

[« 2026.0.0](./Release-Notes-2026.0.0) | [2026.1.0 Beta 2 »](./Release-Notes-2026.1.0-beta2)

> [!note]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.1.0-beta1)

> [!caution]
> Beta 版本用于功能预览与反馈收集，可能包含未完成的功能与已知缺陷。本文档描述的语法与行为可能随后续 Beta 版本调整，请以最新版本的发行说明为准。

2026.1.0 Beta 1 是 2026.1.0 的首个 Beta 版本，发布于 **2026 年 9 月 29 日**。基于 LLVM 的 Xcompiler 代码生成使 Xero 正式由解释器转为编译器；类型系统同步大幅重构，并引入项目配置文件。

| 发行阶段 | 迭代序号 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| Beta | 1 | 2026 年 9 月 29 日 | 2026.1.0 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.1.0-beta1/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.1.0-beta1/xero-windows-x64.tar.gz) |

## 架构

### 由解释器到编译器

- Xero 由解释器转为编译器，基于 LLVM 的 Xcompiler 代码生成取代 Xengine 解释器；
- 接入 LLVM 编译管线，由 Xero 生成 IR，调用 LLVM 完成 IR 优化、目标代码与链接；
- 部分模块命名同步调整；

### 类型系统

- 类型系统大幅重构，拆分为类型语义层与类型实现层；
- 新增绑定类型，参数化类型按参数实例化方法签名；
- 新增引用类型；
- `function` 类型尚未对齐；

### 函数与方法

- 函数与方法统一调用模型，引入函数签名与函数重载；
- 明确区分值语义与引用语义；

### 内存管理

- 新增内存方法：拷贝方法 `@copy` 与释放方法 `@release`，于变量声明与赋值时自动完成值的拷贝与释放；

## 项目配置文件

- 引入项目配置文件 `xero.project.toml`，使用 TOML 解析；
- 设定项目名称、入口文件、预设、产物路径与诊断开关；预设决定优化级别；
- 仅通过命令行传入项目配置文件路径即可开始执行；
