Xero 的类型系统采用注册式设计，并分为**语义层**与**解释层**两层：

- **Sema Type**：类型定义，仅保留语义信息（名称、宽度、堆存储、转换关系、参数）；
- **Runtime TypeImpl**：类型实现，承载运算与转换的函数指针。

类型定义在 Sema 语义分析阶段初始化，类型实现在 Runtime 运行时，将类型定义绑定至类型实现上。

## Type

按使用方式分为两种：

| 使用方式 | 说明 |
| - | - |
| `Base` | 普通类型，携带 `BaseInfo` |
| `Param` | 参数化类型，携带 `ParamInfo` |

`BaseInfo` 字段：

| 字段 | 说明 |
| - | - |
| `size_` | 类型字节宽度 |
| `isHeapStored_` | 是否在堆上存储 |
| `params_cnt_` | 类型参数个数 |

`ParamInfo` 字段：

| 字段 | 说明 |
| - | - |
| `base_` | 基类类型 |
| `params_` | 类型参数数组 |

每个 `Type` 还包含：

| 字段 | 说明 |
| - | - |
| `name_` | 类型名称，如 `"i32"` |
| `converts_` | 可转换到的类型集合 |
| `impl_` | 绑定的 `rt::TypeImpl` |

`base()` 返回基类（参数化类型返回其基类），`params()` 返回参数数组。

## TypeImpl

承载类型实现，包含一组函数指针：

| 字段 | 说明 |
| - | - |
| `clone_` | 深拷贝 |
| `destroy_` | 释放数据 |
| `to_string_` | 转换为字符串 |
| `assign_` | 写入目标引用 |
| `plus_` `minus_` `star_` `slash_` `neg_` `modt_` `modf_` | 算术运算 |
| `gt_` `lt_` `ge_` `le_` `eq_` `neq_` | 关系运算 |
| `and_` `or_` `not_` | 逻辑运算 |
| `pick_` | 选择 |

## 内置类型

| 类型 | 大小 | 堆存储 | 参数个数 | 支持的运算 |
| - | - | - | - | - |
| `none` | 0 | | | |
| `bool` | 1 | | | 关系 逻辑 赋值 |
| `char` | 4 | | | 关系 赋值 |
| `i32` | 4 | | | 算术 关系 赋值 |
| `i64` | 8 | | | 算术 关系 赋值 |
| `f32` | 4 | | | 算术 关系 赋值 |
| `f64` | 8 | | | 算术 关系 赋值 |
| `string` | 0 | 是 | | 算术(`+`) 关系(`==` `!=`) `pick_` 赋值 |
| `stringview` | 0 | 是 | | `pick_` 赋值 |
| `array` | 0 | 是 | 1 | 算术(`+`) `pick_` 赋值 |
| `arrayview` | 0 | 是 | | `pick_` 赋值 |
| `range` | 0 | 是 | | |
| `function` | 0 | 是 | | 赋值 |

## TypeTable

`sema::TypeTable` 是全局类型注册表，用 `unordered_map` 将类型名映射到 `Type` 对象。

- `Init()`：注册全部内置类型与转换关系；
- `Lookup(name)`：按名称查询类型，未找到会抛异常；
- `Set(type)`：注册一个新类型，重复注册会抛异常；
- `SetOrGetTypeParam(base, params)`：构造或查找参数化类型，校验参数个数；

## TypeImplTable

`rt::TypeImplTable` 将类型实现绑定到类型：

- `Set(type, typeimpl)`：绑定实现，重复绑定会抛异常；
- `Convert(obj, type)`：按转换表转换对象；

## 类型转换

`Converts` 是一张类型转换表，定义窄类型到宽类型的转换路径。

| 源类型 | 目标类型 |
| - | - |
| `i32` | `i64` `f32` `f64` |
| `i64` | `f32` `f64` |
| `f32` | `f64` |
| `char` | `string` |
| `stringview` | `string` |
| `arrayview` | `array` |

运算时 `OperExpr` 会先将两个操作数统一提升为公共类型，再执行运算。`DeclExpr` 和 `AssignStmt` 也会自动转换右值类型以匹配左侧声明的类型。

### Common

`TypeTable::Common()` 接受一组类型，计算最小公共类型。它利用 `converts` 集合的交集寻找公共目标，从交集中筛选出无法再转换到其他公共类型的最小结果。计算结果会被缓存以提高后续查询效率。
