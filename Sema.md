Sema（语义分析器）是 Xero 工具链的第三阶段，位于 Parser 与 Xcompiler 之间。它遍历 `Ast`，完成符号收集、类型推断与编译期检查，为 Xcompiler 提供解析后的类型与函数签名信息。

## 职责

Sema 在编译期回答"这个名字是什么、这个表达式是什么类型"：

- **符号收集**：将变量声明到 `VarTable`，将函数签名声明到 `FnTable`；
- **类型推断**：为每个表达式节点填充 `resolved_type_`；
- **签名解析**：函数/方法调用按实参类型解析到具体 `FnSign`，填充 `callee_fnsign_`；
- **编译期检查**：条件必须为 `bool`、实参与签名匹配、同一作用域重复声明报错等；

经由语义分析后，Xcompiler 直接复用解析出的类型与签名信息，聚焦于 IR 生成。

## Sema 与 Analyzer

`Sema` 是门面类，持有唯一的 `Analyzer` 成员：

| 类 | 职责 |
| - | - |
| `Sema` | 入口，负责 `TypeTable::Init()` 建立类型系统，随后调用 `Analyzer::Exec(root)` |
| `Analyzer` | 真正的语义分析器，持有 `VarTable` 与 `FnTable`，为每种 `Ast` 节点提供 `Exec()` 重载 |

`Analyzer::fn_table()` 向外部（Xcompiler）暴露函数表。

## 变量表 `VarTable`

按词法作用域组织。进入一个块（函数体、`if` 分支等）压入一层作用域，离开时弹出；查找时从内向外逐层搜索，内层声明可遮蔽外层的同名变量。

- `Declare(var)`：声明变量，同一作用域内重复声明会报错；
- `Lookup(name)`：查找变量，未找到报错；
- `LookupTry(name)`：查找变量，未找到返回 `nullptr`；

## 函数签名体系

`FnTable` 是全局函数表，按名称索引到 `Fn`；`Fn` 持有该名称的全部重载签名 `FnSign`。

| 类 | 说明 |
| - | - |
| `FnSign` | 函数签名：返回类型、定长参数、可选变参、修饰符 |
| `FnModifier` | 签名修饰符，当前标记该签名是否为隐式转换（`hasCast_`） |
| `Fn` | 某一名称的函数，持有一组重载签名 |
| `FnTable` | 全局函数表，`Add` 注册、`Lookup` 查找 |

`FnSign` 记录：

- **返回类型**：`ret_type_`；
- **定长段**：`params_type_fix_`，固定数量的参数，类型逐一指定；
- **变参段**：`params_type_var_`，位于定长段之后，允许无限数量的参数；值为 `nullptr` 表示接受任意类型；
- **修饰符**：`modifier_`，标记隐式转换签名；

匹配时有两种判定：

- **精确匹配**（`isSignEqual`）：返回类型、参数与修饰符逐一相等，用于查重与登记；
- **宽松匹配**（`isSignMatch`）：按实参类型解析，允许实参隐式转换到形参，用于调用解析；

同一名称可登记多个不同 `FnSign`，由此支持函数重载。

## 类型与方法

类型的运算、比较、打印与转换都以**方法**形式注册在类型自身携带的方法表 `FnTable method_table_` 中（见 [Type 类型](./Type)）。方法签名与普通函数签名同为 `FnSign`，由 `BasicType::method_table().Add(name, sign)` 注册。

### 内置函数

`Analyzer::BuiltinFnRegister()` 在进入程序根块时向全局 `FnTable` 注册内置函数：

| 函数 | 签名 | 说明 |
| - | - | - |
| `print` | 返回 `none`，定参为空，变参为任意类型 | 以空格分隔输出 |
| `println` | 同 `print` | 输出末尾追加换行 |

### 函数声明

`Analyzer` 处理 `FnExpr` 节点时，会根据函数定义自动生成 `FnSign` 并写入全局函数表 `FnTable`。

## 类型填充

每个 `Ast` 节点带有 `resolved_type_` 字段，Sema 遍历节点时填充：

| 节点 | 解析类型 |
| - | - |
| `IdExpr` | 变量类型或函数返回类型 |
| `TypeExpr` | 类型定义解析（含参数化类型） |
| `DeclExpr` | 绑定类型 |
| `OperExpr` | 算术为公共类型，关系与逻辑为 `bool` |
| `ArrayExpr` | `array[=T=]`（由元素类型推断） |
| `RangeExpr` | `range[=T=]`（由边界类型推断迭代器类型） |
| `FnCallExpr` | 函数返回类型，并填充 `callee_fnsign_` |
| `FnExpr` | 函数返回类型，并填充 `fnsign_` |
| `NumConst` | `i32` / `i64` / `f32` / `f64`（字面量推断） |
| ... | ... |

## 类型转换与公共类型

每个 `Type` 维护 `casts_`：该类型可隐式转换到的目标类型集合（恒包含自身），以及 `casts_fnsign_`：目标类型对应的转换方法签名。标有 `FnModifier.hasCast_` 的 `cast` 方法经 `TypeTable::CastRecompute()` 计算为转换边。

- `TypeTable::Common(types)`：接受一组类型，计算其最小公共（提升后）类型，结果被缓存；
- 二元算术用 `Common` 求公共类型，范围边界亦据此统一类型；

## 编译期检查

- `CondStmt` / `WhileStmt`：条件必须为 `bool`；
- `FnCallExpr`：实参数量与类型需匹配函数签名；
- `RangeExpr`：左右边界、步长类型需兼容；
- 同一作用域内重复声明同名变量会报错；
- ...
