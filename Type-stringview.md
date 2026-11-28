`stringview` 是 Xero 的字符串视图类型，用于表达对字符串某个范围的引用，即指向原字符串的一段。

## 产生

`stringview` 由字符串的选择运算符产生，不能从字面量直接创建：

```
s: string = "Hello Xero";
v: stringview = s[1..3];        # "el"
w: stringview = s[6..10];       # "Xero"
```

## 运算

### 关系

使用关系运算符 `==` `!=` `<` `>` `<=` `>=`，按码点序比较视图内容，结果类型为 `bool`。

```
s: string = "Hello Xero";
a: bool = s[1..3] == s[1..3];   # true
b: bool = s[1..3] <  s[2..4];   # true
```

### 选择

使用选择运算符 `[]`，在视图上选择元素，单个下标返回 `char` 的引用 `char&` 。

```
v: stringview = s[1..3];
c: char = v[0];                 # 'e'
```

### 赋值

使用赋值运算符 `=`，将值写入视图，修改原字符串。

```
s: string = "Hello Xero";
v: stringview = s[0..5];        # "Hello"
v = "Wow";                      # s = "Wow Xero"
```

> [!caution]
> `stringyview` 指向原字符串的一段，对视图的修改会影响原字符串。

### 比较

使用关系运算符 `==` `!=`，比较视图内容。

```
a: bool = s[1..3] == s[1..3];   # true
```

## 遍历

`stringview` 可以与 `for` 结合遍历：

```
v: stringview = s[1..3];
for (x in v) {
    println(x);
}
```

## 方法

| 方法 | 说明 |
| - | - |
| `len` | 返回视图长度 |

```
v: stringview = s[1..3];
println(v.len());               # 2
t: string = v;                  # "el"
```

## 类型转换

`stringview` 可以转换为 `string`，得到该范围内容的副本：

```
v: stringview = s[0..4];
t: string = v;                  # "Hello"
```
