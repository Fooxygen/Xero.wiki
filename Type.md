Xero 的类型系统采用注册式设计，并分为**语义层**、**编译生成层**与**解释执行层**：

- **Type 语义层**：保留语义信息（名称、宽度、堆存储、转换关系、参数）；
- **TypeGen 编译生成层**：用于编译器中，生成相关操作的 IR；
- **TypeImpl 解释执行层**：用于解释器中，执行相关操作；

## 内置类型

| 类型 | 大小 | 堆存储 | 参数个数 |
| - | - | - | - |
| `none` | 0 | | |
| `bool` | 1 | | |
| `char` | 4 | | |
| `i32` | 4 | | |
| `i64` | 8 | | |
| `f32` | 4 | | |
| `f64` | 8 | | |
| `string` |  | Y | |
| `stringview` |  | Y | |
| `array` |  | Y | 1 |
| `arrayview` |  | Y |
| `range` |  | Y | 1 |
| `function` |  | Y | |

## Type

### 公共字段
| 字段 | 说明 |
| - | - |
| `name_` | 类型名称，如 `"i32"` |
| `converts_` | 可转换到的类型集合 |
| `impl_` | 绑定的 `TypeImpl` |
| `gen_` | 绑定的 `TypeGen` |

其余字段按使用方式分为两种：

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

`base()` 返回基类（参数化类型返回其基类），`params()` 返回参数数组。

## TypeGen

| 字段 | 说明 |
| - | - |
| `plus_` `minus_` `star_` `slash_` `neg_` `modt_` `modf_` | 算术运算 |
| `gt_` `lt_` `ge_` `le_` `eq_` `neq_` | 关系运算 |
| `and_` `or_` `not_` | 逻辑运算 |
| `pick_` | 容器运算 |

## TypeImpl

与 **TypeGen** 类似，但额外拥有的函数指针：

| 字段 | 说明 |
| - | - |
| `clone_` | 深拷贝 |
| `destroy_` | 释放 |
| `to_string_` | 转换为字符串 |
| `assign_` | 赋值 |

## TypeTable

全局语义层类型注册表。

- `Init()`：注册全部内置类型与转换关系；
- `Lookup(name)`：按名称查询类型，未找到会抛异常；
- `Set(type)`：注册一个新类型，重复注册会抛异常；
- `SetOrGetTypeParam(base, params)`：构造或查找参数化类型，校验参数个数；

## TypeGenTable

全局编译生成层类型注册表。

- `Set(type, typeimpl)`：绑定解释实现；
- `Convert(obj, type)`：按转换表转换对象；

## TypeImplTable

全局解释执行层类型注册表。

- `Set(type, typeimpl)`：绑定解释实现；
- `Convert(obj, type)`：按转换表转换对象；

## 类型转换

`Casts` 是一张类型转换表，定义窄类型到宽类型的转换路径。

| 源类型 | 目标类型 |
| - | - |
| `i32` | `i64` `f32` `f64` |
| `i64` | `f32` `f64` |
| `f32` | `f64` |
| `char` | `string` |
| `stringview` | `string` |
| `arrayview` | `array` |

## 公共类型

`TypeTable::Common()` 接受一组类型，计算最小公共类型。它利用 `casts` 集合的交集寻找公共目标，从交集中筛选出无法再转换到其他公共类型的最小结果。计算结果会被缓存以提高后续查询效率。
