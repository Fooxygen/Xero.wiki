`string` 是 Xero 的字符串类型，用于表达变长文本。

`string` 本质上是元素类型限定为 `char` 的 [`array`]。它继承了数组的存储与运算机制（拼接、反转、选择、`len()`、`clear()`），只是元素类型限定为字符，并额外提供文本相关的转义与转换能力。

## 字面量

字符串字面量使用双引号包裹，是 `char` 数组的字面量形式：

```
s: string = "Hello World!";
```

支持转义序列：

| 转义 | 含义 |
| - | - |
| `\n` | 换行 |
| `\t` | 制表符 |
| `\r` | 回车 |
| `\\` | 反斜杠 |
| `\"` | 双引号 |

```
s: string = "Line1\nLine2";
```

## 运算

### 关系

使用关系运算符 `==` `!=` `<` `>` `<=` `>=`，按码点序比较字符串内容，结果类型为 `bool`。

```
a: bool = "abc" == "abc";       # true
b: bool = "abc" != "xyz";       # true
c: bool = "abc" < "abd";        # true
d: bool = "abc" >= "ab";        # true
```

### 拼接

使用加法运算符 `+`，将两个字符串连接为一个新字符串。

```
a: string = "Hello";
b: string = " Xero";
c: string = a + b;              # "Hello Xero"
```

### 反转

使用一元取负运算符 `-`，反转字符串。

```
s: string = -"Xero";            # "oreX"
```

### 比较

使用关系运算符 `==` `!=`，比较字符串内容，结果类型为 `bool`。

```
a: bool = "abc" == "abc";       # true
b: bool = "abc" != "xyz";       # true
```

### 选择

使用选择运算符 `[]`，选择元素。因为元素类型固定为 `char`，单个下标返回 `char` 的引用（`char&`）。

```
s: string = "Hello";
c: char = s[0];                 # 'H'
v: stringview = s[1..3];        # "el"
```

- 单个下标 `s[i]` 返回 `char` 的引用 `char&`；
- 范围 `s[l..r]` 返回 `stringview`；

## 遍历

`string` 可以与 `for` 结合遍历：

```
s: string = "Hello";
for (c in s) {
    println(c);                 # H e l l o
}
```

## 方法

| 方法 | 说明 |
| - | - |
| `len` | 返回字符串长度 |
| `clear` | 清空字符串 |

```
s: string = "Hello";
println(s.len());               # 5
s.clear();
println(s);                     # (空)
```

## 类型转换

`char` 可以转换为 `string`：

```
c: char = 'A';
s: string = c;                  # "A"
```
