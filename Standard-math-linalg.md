`xero::math::linalg` 是 Xero 标准库的线性代数模块，目前提供二维向量 `vec2`。

## vec2

| 字段 | 类型 |
| - | - |
| `x` | `f64` |
| `y` | `f64` |

```
use xero::math::linalg

v: linalg::vec2 = linalg::vec2 { x = 1.0, y = 2.0 };
```

无初始值的 `vec2` 字段为 `0.0`。

## 打印

`@print` 输出 `(x, y)` 形式。

## 逐分量

| 表达式 | 说明 |
| - | - |
| `a + b` | 加 |
| `a - b` | 减 |
| `a * s` | 乘 `f64` |
| `a / s` | 除 `f64` |
| `-a` | 取负 |

| 方法 | 返回类型 | 说明 |
| - | - | - |
| `min(v)` | `vec2` | 取较小值 |
| `max(v)` | `vec2` | 取较大值 |
| `clamp(l, h)` | `vec2` | 限制到 `[l, h]` |
| `abs()` | `vec2` | 绝对值 |
| `floor()` | `vec2` | 向下取整 |
| `ceil()` | `vec2` | 向上取整 |
| `round()` | `vec2` | 四舍五入 |

## 比较

| 表达式 | 说明 |
| - | - |
| `a == b` | 逐分量相等 |
| `a != b` | 逐分量不等 |

## 度量

| 方法 | 返回类型 | 说明 |
| - | - | - |
| `length_squared()` | `f64` | 长度平方 |
| `length()` | `f64` | 长度 |
| `distance_squared(v)` | `f64` | 距离平方 |
| `distance(v)` | `f64` | 距离 |
| `length_manhattan()` | `f64` | 曼哈顿长度 |
| `distance_manhattan(v)` | `f64` | 曼哈顿距离 |

## 方向

| 方法 | 返回类型 | 说明 |
| - | - | - |
| `normalized()` | `vec2` | 返回单位向量；零向量返回零向量 |
| `normalize()` | `none` | 原地单位化 |

## 积

| 方法 | 返回类型 | 说明 |
| - | - | - |
| `dot(v)` | `f64` | 点积 |
| `cross(v)` | `f64` | 二维叉积 |

## 几何

| 方法 | 返回类型 | 说明 |
| - | - | - |
| `project(v)` | `vec2` | 投影到 `v` |
| `reflect(n)` | `vec2` | 按法线 `n` 反射 |

## 相似度

| 方法 | 返回类型 | 说明 |
| - | - | - |
| `cosine(v)` | `f64` | 两向量夹角的余弦 |
