<img src="https://cdn.jsdelivr.net/gh/Fooxygen/Xero@main/docs/images/brand_xengine.png" style="margin=0">

# 解释器

> [!WARNING]
> 自 **2026.1.0 Snapshot** 起，Xengine 解释器不再编译与维护，Xero 由解释器转为编译器，由 Xcompiler 代码生成取代。
>
> 下方所述功能曾在 Xengine 中实现，相关能力将在 Xcompiler 中逐步补全，故予以保留以作参考。

解释器（Xengine）负责直接遍历 `Ast` 并执行，用于快速预览语言功能。

## Xengine

Xengine 是解释器的核心实现类。它持有执行环境，并为每种 `Ast` 节点类型提供 `Exec()` 重载方法。

### 复用语义分析结果

解释器直接复用 Sema 填充的解析信息，避免重复的类型检查与常量识别：

| 节点 | 复用内容 |
| - | - |
| `DeclExpr` | 以 `resolved_type_` 作为绑定类型 |
| `NumConst` | 按 `resolved_type_` 构造对应数值对象 |
| `ArrayExpr` | 以 Sema 推断的 `elem_type_` 创建数组 |
| `OperExpr` | 通过类型的 `impl()` 调用运算实现 |

### 类型实现

类型定义由 Sema 提供，运算实现由 `xengine::TypeImpl` 承载。`TypeImplTable::Set` 将实现绑定到对应类型，运算时通过 `type->impl()` 调用。

### Function

`Function` 分两种实现：

- **Native**：由 C++ 函数指针实现（内置函数）；
- **Lang**：由 `FnExpr` 实现（自定义函数）；

`FnCallExpr` 根据函数的 `usingtype` 选择执行路径。

## 环境

`Env` 类使用作用域栈管理变量存储。

- `ScopePush()`：新建一层作用域；
- `ScopePop()`：退出当前作用域；
- `Declare(name, obj)`：声明新变量到当前作用域，重复声明会报错；
- `Assign(name, obj)`：更新已有变量（从内向外查找）；
- `Lookup(name)`：获取变量引用（从内向外查找）；

## 调用包装器

Xengine 提供两个模板，用于安全调用类型函数指针：

- `CallThrow(call, args...)`：函数指针为 `nullptr` 时抛异常；
- `CallTry(call, args...)`：函数指针为 `nullptr` 时返回 `none` 值，并由上层处理；
