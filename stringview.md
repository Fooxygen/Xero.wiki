`stringview` 是 Xero 的字符串视图类型，用于表达对字符串某个范围的引用，即指向原字符串的一段。

## 产生

`stringview` 由字符串的选择运算符产生，不能从字面量直接创建：

```
s: string = "Hello Xero";
v: stringview = s[1..3];        # "ell"
w: stringview = s[6..10];       # "Xero"
```

范围使用 `..`（不含上限）或 `..=`（含上限）。

## 运算

### 选择

使用选择运算符 `[]`，在视图上选择元素。

```
v: stringview = s[1..3];
c: char = v[0];                 # 'e'
```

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
| `to_string` | 转换为 `string` |

```
v: stringview = s[1..3];
println(v.len());               # 3
t: string = v.to_string();
```

> [!NOTE]
> 这些方法由已废除的 Xengine 实现，将在 Xcompiler 逐步补全。

## 类型转换

`stringview` 可以转换为 `string`，得到该范围内容的副本：

```
v: stringview = s[0..4];
t: string = v;                  # "Hello"
```

## 注意事项

`stringview` 指向原字符串的一段，若原字符串在视图使用期间被修改，视图观察到的是修改后的内容。
