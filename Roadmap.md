# 技术路线

Xero 是一门静态类型编程语言。工具链包含词法分析、语法分析、语义分析，提供**编译器**与**解释器**两种后端。

## 工具链

- **Lexer 词法分析**：读取源代码文件，生成 `Token` 流；
- **Parser 语法分析**：消费 `Token` 流，构建 `Ast`；
- **Sema 语义分析**：遍历 `Ast`，进行编译期检查；
- **Xcompiler 编译器**：IR 生成、目标文件链接、可执行文件生成；
- **Xengine 解释器**：执行 `Ast`；

## 双后端策略

Xero 目前同时维护编译与解释两条路线：

- **解释器**：最块语言特性实现，负责快速体验与验证语言特性；
- **编译器**：最终构建可执行程序，面向分发与运行；

## 演进目标

随着 Xcompiler 编译器的逐步完善，其功能覆盖将不断追平 Xengine 解释器。当两者能力对齐后，**解释器将被淘汰，编译器成为唯一的执行后端**。

自 **2026.1.0 Snapshot** 起，Xengine 解释器如无必要则不再更新，Xcompiler 编译器将致力于对齐功能。

## Xcompiler 相对 Xengine 尚未实现的功能

> [!NOTE]
> Xcompiler 只展示比 Xengine 少实现的功能，留空则已全部实现。

#### bool

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 逻辑运算 | `and_` `or_` `not_` |  |
| 比较运算 | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` | `gt_` `lt_` `ge_` `le_` |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` |  |
| 字面量 | BoolConst | BoolConst |

#### i32

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 算术运算 | `plus_` `minus_` `star_` `slash_` `neg_` `modt_` `modf_` |  |
| 比较运算 | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` |  |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` |  |
| 字面量 | NumConst |  |
| 类型转换 | 到 `i64` `f32` `f64` |  |

#### i64

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 算术运算 | `plus_` `minus_` `star_` `slash_` `neg_` `modt_` `modf_` |  |
| 比较运算 | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` |  |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` |  |
| 字面量 | NumConst |  |
| 类型转换 | 到 `f32` `f64` |  |

#### f32

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 算术运算 | `plus_` `minus_` `star_` `slash_` `neg_` `modt_` `modf_` |  |
| 比较运算 | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` |  |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` |  |
| 字面量 | NumConst |  |
| 类型转换 | 到 `f64` |  |

#### f64

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 算术运算 | `plus_` `minus_` `star_` `slash_` `neg_` `modt_` `modf_` |  |
| 比较运算 | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` |  |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` |  |
| 字面量 | NumConst |  |
| 类型转换 | `-` |  |

#### char

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 比较运算 | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` | `gt_` `lt_` `ge_` `le_` `eq_` `neq_` |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` | `to_string_` |
| 字面量 | CharConst | CharConst |
| 类型转换 | 到 `string` | 到 `string` |

#### string

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 算术运算 | `plus_` `neg_` | `plus_` `neg_` |
| 比较运算 | `eq_` `neq_` | `eq_` `neq_` |
| 索引/切片 | `pick_` | `pick_` |
| 赋值 | `assign_` | `assign_` |
| 方法 | `len` `clear` | `len` `clear` |
| 打印 | `to_string_` | `to_string_` |
| 字面量 | StringConst | StringConst |
| 类型转换 | 接受 `stringview` `char` | 接受 `stringview` `char` |

#### stringview

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 索引/切片 | `pick_` | `pick_` |
| 赋值 | `assign_` | `assign_` |
| 方法 | `len` `to_string` | `len` `to_string` |
| 打印 | `to_string_` | `to_string_` |
| 类型转换 | 到 `string` | 到 `string` |

#### array

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 算术运算 | `plus_` `neg_` | `plus_` `neg_` |
| 索引/切片 | `pick_` | `pick_` |
| 赋值 | `assign_` | `assign_` |
| 方法 | `len` `clear` `insert` `remove` `push_front` `pop_front` `push_back` `pop_back` | `len` `clear` `insert` `remove` `push_front` `pop_front` `push_back` `pop_back` |
| 打印 | `to_string_` | `to_string_` |
| 字面量 | ArrayExpr | ArrayExpr |
| 类型转换 | 接受 `arrayview` 单值 | 接受 `arrayview` 单值 |

#### arrayview

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 索引/切片 | `pick_` | `pick_` |
| 赋值 | `assign_` | `assign_` |
| 方法 | `len` `to_array` | `len` `to_array` |
| 打印 | `to_string_` | `to_string_` |
| 类型转换 | 到 `array` | 到 `array` |

#### range

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 赋值 | `assign_` | `assign_` |
| 打印 | `to_string_` | `to_string_` |
| 字面量 | RangeExpr | RangeExpr |

#### function

| 功能 | Xengine | Xcompiler |
| --- | --- | --- |
| 打印 | `to_string_` | `to_string_` |
| 字面量 | Function |  |

