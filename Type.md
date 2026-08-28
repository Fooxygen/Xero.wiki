Xero 的类型系统采用注册式设计，并分为**语义层**与**编译生成层**：

- **Type 语义层（Sema）**：保留语义信息（名称、使用方式、转换关系、方法定义表）；
- **TypeImpl 编译生成层（Xcompiler）**：为类型绑定方法实现，生成相关操作的 IR；

## 内置类型

| 类型 | 大小 | 参数个数 |
| - | - | - |
| `none` | 0 | |
| `bool` | 1 | |
| `char` | 4 | |
| `i32` | 4 | |
| `i64` | 8 | |
| `f32` | 4 | |
| `f64` | 8 | |
| `string` | | |
| `stringview` | | |
| `array` | | 1 |
| `arrayview` | | |
| `range` | | 1 |
| `function` | | |

## Type

语义层类型，分为**基本类型**与**参数化类型**两种使用方式：

| 使用方式 | 说明 |
| - | - |
| `Basic` | 基本类型，如 `array` |
| `Parametric` | 参数化类型，如 `array[=i32=]` |

公共字段：

| 字段 | 说明 |
| - | - |
| `name_` | 类型名称，如 `"i32"` |
| `casts_` | 可隐式转换到的目标类型集合（恒包含自身） |
| `casts_fnsign_` | 目标类型对应的转换方法签名 |

### 基本类型 `BasicType`

| 字段 | 说明 |
| - | - |
| `params_cnt_` | 类型参数个数 |
| `method_table_` | 该类型的方法表（`FnTable`） |

`BasicType` 内嵌一个方法表 `FnTable`，类型的运算、比较、打印、转换都以方法签名形式注册于此。

### 参数化类型 `ParametricType`

| 字段 | 说明 |
| - | - |
| `basic_type_` | 对应的基本类型 |
| `params_type_` | 类型参数数组 |

`base()`（`BasicTypeGet()`）返回基类，`is(name)` 递归到基类判断归属。

## TypeImpl

编译生成层实现，与一个 `sema::Type` 关联：

| 字段 | 说明 |
| - | - |
| `link_type_` | 关联的语义层类型 |
| `name_` | 类型名称 |
| `size_` | 类型字节宽度 |
| `methods_` | 方法签名到实现（`FnImpl`）的映射 |

`MethodAdd(name, impl, sign)` 按名称与签名从 Sema 方法表解析签名并登记实现；`MethodGet(sign)` 取方法实现。各类型的算术（`plus`、`minus`、`star`…）、比较（`gt`、`lt`、`eq`…）、`print`、`cast` 等都在此生成对应 LLVM 指令。

## TypeTable

全局语义层类型注册表。

- `Init()`：注册全部内置类型与各类型方法、转换方法，并调用 `CastRecompute()`；
- `Lookup(name)`：按名称查询类型，未找到会抛异常；
- `Set(type)`：注册一个新类型，重复注册会抛异常；
- `ParametricTypeGet(type, params)`：构造或查找参数化类型，校验参数个数；

## TypeImplTable

全局编译生成层类型注册表，维护 `sema::Type` ↔ `TypeImpl` 的双向映射。

- `Init()`：为各内置类型绑定 `TypeImpl` 与方法实现；
- `Set(type_impl)`：绑定实现；
- `Lookup(type)`：按语义类型取实现，未绑定抛异常；
- `Cast(gen, val, from, to)`：按转换表生成转换 IR；

## 类型转换

隐式转换以标有 `FnModifier.hasCast_` 的 `cast` 方法形式注册，`TypeTable::CastRecompute()` 将之计算为转换边（`casts_` 集合）。

| 源类型 | 目标类型 |
| - | - |
| `i32` | `i64` `f32` `f64` |
| `i64` | `f32` `f64` |
| `f32` | `f64` |

## 公共类型

`TypeTable::Common()` 接受一组类型，计算最小公共类型。它利用 `casts_` 集合的交集寻找公共目标，从交集中筛选出无法再转换到其他公共类型的最小结果。计算结果会被缓存以提高后续查询效率。
