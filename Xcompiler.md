# 编译器

编译器（Xcompiler）是 Xero 唯一的执行后端。它接收经过 Sema 解析的 `Ast` 与函数签名表，基于 LLVM 构建，负责 IR 生成、IR 优化、目标代码生成与链接，最终产出可执行程序。

## Xcompiler::Run

`Xcompiler::Run(module_name, node, fn_table)` 沿统一流水线执行，产物输出到 `build/{module_name}` 目录：

| 步骤 | 动作 | 产物 |
| - | - | - |
| 1. 目录创建 | 创建 `build/{module_name}/ir` 与 `build/{module_name}/obj` | |
| 2. 类型实现初始化 | `TypeImplTable::Init()` 注册类型方法实现 | |
| 3. 内置函数注册 | `BuiltinFnRegister(fn_table)` 绑定 `print`/`println` 实现 | |
| 4. IR 生成 | `IRGen::Exec(node)` 遍历 `Ast` 生成 LLVM IR | 内存中的 `Module` |
| 5. IR 输出 | `IRGen::IROutput` | `build/{module_name}/ir/{module_name}.ll` |
| 6. IR 优化 | `Optimizer::Run`（O2） | 优化的 `Module` |
| 7. 目标代码输出 | `IRGen::ObjectCodeOutput` | `build/{module_name}/obj/{module_name}.o` |
| 8. 链接 | 调用 `g++` 链接目标文件 | `build/{module_name}/{module_name}.exe` |

## IRGen

`IRGen` 持有 `LLVMContext`、`Module`、`IRBuilder` 与 `VarTable`，为每种 `Ast` 节点提供 `Exec()` 重载方法，将抽象语法树翻译为 LLVM IR。

当前支持的节点：`BlockExpr`、`IdExpr`、`DeclExpr`、`OperExpr`、`FnCallExpr`、`FnExpr`、`NumConst`、`BoolConst`、`ExprStmt`、`AssignStmt`、`ReturnSignalStmt`、`Program`。

- `IROutput(path)`：将 `Module` 以文本形式写入 `.ll` 文件；
- `ObjectCodeOutput(path)`：初始化目标信息（Triple、CPU、特性），配置 `TargetMachine`，经 Legacy `PassManager` 产出对象文件；

> [!NOTE]
> `MethodCallExpr` 的 IR 生成当前为占位，尚未实现。

## 变量表 `VarTable`

Xcompiler 侧同样有 `VarTable`，但结构不同于 Sema 侧。它以作用域栈组织，记录**变量名 -> LLVM 内存槽位（`llvm::Value*`）**的映射：

- `ScopePush()` / `ScopePop()`：进入 / 退出作用域；
- `Declare(name, value)`：声明变量到当前作用域；
- `Lookup(name)`：从内向外查找变量，未找到报错；

## 函数实现 `FnImpl`

函数签名由 Sema 层定义，Xcompiler 层为其绑定唯一实现。`FnImplTable` 以 `const FnSign*` 为键，管理签名到实现的映射。

| 类 | 说明 |
| - | - |
| `FnImpl` | 函数实现的抽象基类 |
| `NativeFnImpl` | 实现为回调 `std::function`，用于生成 LLVM 指令（内置函数、类型方法） |
| `LangFnImpl` | 实现为 `llvm::Function*`，通过 LLVM `call` 指令调用（自定义函数） |
| `FnImplTable` | 全局函数实现表，`FnSign` -> `FnImpl` |

`FnCallExpr` 生成 IR 时，通过 `callee_fnsign_` 查 `FnImplTable`：`NativeFnImpl` 执行其回调；`LangFnImpl` 生成 `CreateCall`。

## 类型实现 `TypeImpl`

类型定义由 Sema 层提供，运算实现由 Xcompiler 层 `TypeImpl` 承载。`TypeImplTable` 维护 `sema::Type` ↔ `TypeImpl` 的双向映射。

`TypeImpl` 持有 `methods_`：`FnSign` -> `FnImpl`，即把类型的方法签名链接到唯一实现：

- `MethodAdd(name, impl, sign)`：按名称与签名从 Sema 方法表解析签名并登记实现；
- `MethodGet(sign)`：取方法实现，未注册报错；

当前 `TypeImplTable::Init()` 已为 `bool`、`i32`、`i64`、`f32`、`f64` 注册方法实现：

| 类型 | 已注册方法 |
| - | - |
| `bool` | `print`、`eq`、`neq`、`and`、`or`、`not` |
| `i32` / `i64` | `print`、`plus`、`minus`、`star`、`slash`、`neg`、`modt`、`modf`、`gt`、`lt`、`ge`、`le`、`eq`、`neq`、`cast` |
| `f32` / `f64` | 同上（算术为浮点运算），`f32` 含 `cast` 到 `f64` |

## 类型转换

`TypeImplTable::Cast(gen, val, from, to)` 依据 Sema 层建立的隐式转换表执行转换：

1. 同类型直接返回；
2. 从 `casts_fnsign_` 查找目标类型的转换签名；
3. 取对应方法实现并执行（`SExt`、`SIToFP`、`FPExt` 等）。

## 内置函数实现

`BuiltinFnRegister(fn_table)` 为 `print` / `println` 注册 `NativeFnImpl`。实现通过各参数类型的 `print` 方法逐值输出，并以空格分隔；`println` 在末尾追加换行。底层调用 `LibC_printf`（`builtin.hpp` 中声明的 libc `printf`）。

## Optimizer

`Optimizer::Run(module, level)` 基于 LLVM `PassBuilder` 构建 per-module 默认管线，注册各类 Analysis Manager 及其跨层代理，以指定优化级别运行。当前流程使用 `llvm::OptimizationLevel::O2`。

## 链接

目标代码通过系统 `g++` 链接为可执行文件。链接需要可用的 `g++`，链接失败时返回非零退出状态并报错。
