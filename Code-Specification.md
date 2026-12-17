Xero 的代码遵循统一的命名、排版、注释与导入规范，目标是保持代码清晰、易读。

## 命名

标识符统一使用小写字母、数字和下划线。

| 类别 | 风格 | 示例 | 书写方法 |
| - | - | - | - |
| 变量与参数 | snake_case | `count` `user_name` `is_full` `str` `cnt` | |
| 函数与方法 | snake_case | `is_valid` `push_back` `to_string` | 以动词为核心，前后都可以加修饰限定词 |
| 类型 | lowercase | `i32` `bool` `string` `point` `vec2` `stringview` | |
| 常量 | snake_case | `pi` `eps2` `i32_max` `i64_min` |
| 模块与命名空间 | lowercase | `math` `linalg` `str` `ascii` | |

- 多个单词用 `_` 连接：`find_first`、`take_prefix`；
- 布尔值使用 `is_` / `has_` 前缀：`is_empty`、`has_prefix`；
- 可使用常用缩写：`str`、`cnt`、`len`、`cap`；

## 排版

### 缩进与括号

- 使用 4 个空格缩进；
- 每条语句独占一行；简单的函数和分支允许写成单行。

```xero
fn find_first(s: string&, pat: string&) -> i64 {
    if (is_empty(pat))       return -1;
    if (pat.len() > s.len()) return -1;

    for (i in 0..=(s.len() - pat.len())) {
        if (s[i + j] != pat[j]) {
            is_match = false;
            break;
        }
    }

    if (is_match) return i;
    else          return -1;
}
```

```xero
fn abs(x: f32) -> f32 { return __abs(x); }
```

### 空格

#### 保留

- 二元运算符两侧：`a + b`、`x == 0`；
- 逗号后：`fn min(a: i32, b: i32)`；
- 类型标注的冒号后：`x: i32`、`s: string`；

#### 舍弃

- 一元运算符与操作数之间：`-x`、`&x`、`!ok`；
- 范围运算符两侧：`0..10`、`a[1..3]`、`0..2..10`；
- 参数化类型内部：`array[=i32=]`、`range[=f64=]`；

### 空行

- 顶层函数、结构体、枚举与常量块之间空一行；
- 函数内部用空行分隔不同的逻辑段落；
- 相邻的函数重载可以紧密排列；

### 对齐

同一组声明可以对应对齐 `:`、类型和 `=`，便于对比.

```xero
const i32_min: i32 = -2147483648;
const i32_max: i32 =  2147483647;
const i64_min: i64 = -9223372036854775808;
const i64_max: i64 =  9223372036854775807;
```

## 注释

- 注释符号与内容之间保留 1 个空格；
- 注释写在被说明代码的上方时，或行尾；

```xero
# Constant

const pi: f64 = 3.141592653589793;

# Calculate the distance between two points
fn distance2() -> f32 {
    return self.x * self.x + self.y * self.y;    # square distance
}
```

## 导入

- `use` 放在文件顶部、所有声明之前；
- 每行一个 `use`；
- 多个 `use` 连续书写，不插入空行；

```xero
use xero::math
use xero::str

fn main() {
    ...
}
```
  