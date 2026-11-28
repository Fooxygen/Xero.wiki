`xero::str` 是 Xero 标准库的字符串模块，提供查找、判断、截取、修剪、连接与分割函数。

## 查找

| 函数 | 返回类型 | 说明 |
| - | - | - |
| `find_first(s, pat)` | `i64` | 首次出现的位置，未找到返回 `-1`，空 `pat` 返回 `0` |
| `find_last(s, pat)` | `i64` | 最后一次出现的位置，未找到返回 `-1`，空 `pat` 返回字符串长度 |
| `find_first_in(s, chars)` | `i64` | 首个属于 `chars` 的字符位置 |
| `find_first_out(s, chars)` | `i64` | 首个不属于 `chars` 的字符位置 |
| `find_last_in(s, chars)` | `i64` | 最后一个属于 `chars` 的字符位置 |
| `find_last_out(s, chars)` | `i64` | 最后一个不属于 `chars` 的字符位置 |

## 判断

| 函数 | 返回类型 | 说明 |
| - | - | - |
| `is_empty(s)` | `bool` | 是否为空字符串 |
| `has(s, pat)` | `bool` | 是否包含子串 |
| `has_prefix(s, pre)` | `bool` | 是否以 `pre` 开头 |
| `has_suffix(s, suf)` | `bool` | 是否以 `suf` 结尾 |

## 截取

| 函数 | 返回类型 | 说明 |
| - | - | - |
| `take_prefix(s, len)` | `string` | 取前 `len` 个字符 |
| `take_suffix(s, len)` | `string` | 取后 `len` 个字符 |

## 修剪

| 函数 | 返回类型 | 说明 |
| - | - | - |
| `trim_start(s)` | `string` | 去除开头空白 |
| `trim_end(s)` | `string` | 去除结尾空白 |
| `trim(s)` | `string` | 去除两端空白 |
| `trim_start(s, chars)` | `string` | 去除开头属于 `chars` 的字符 |
| `trim_end(s, chars)` | `string` | 去除结尾属于 `chars` 的字符 |
| `trim(s, chars)` | `string` | 去除两端属于 `chars` 的字符 |

默认空白字符为空格、制表符、换行与回车。

## 连接与分割

| 函数 | 返回类型 | 说明 |
| - | - | - |
| `join(parts, sep)` | `string` | 用 `sep` 连接字符串数组 |
| `split(s, sep)` | `array[=string=]` | 按 `sep` 分割字符串数组 |
