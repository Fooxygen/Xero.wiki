`arrayview` 是 Xero 的数组视图类型，用于表达对数组某个范围的引用，即指向原数组的一段。

## 产生

`arrayview` 由数组的选择运算符产生，不能从字面量直接创建：

```
a: array[=i32=] = [10, 20, 30, 40];
v: arrayview = a[1..3];         # [20, 30]
w: arrayview = a[0..=2];        # [10, 20, 30]
```

> [!WARNING]
> 在 `array` 和 `arrayview` 中，选择运算符不允许使用 `step`。

## 运算

### 选择

使用选择运算符 `[]`，在视图上选择元素。

```
a: array[=i32=] = [10, 20, 30, 40];
v: arrayview = a[1..3];
x: i32 = v[0];                  # 20
```

### 赋值

使用赋值运算符 `=`，将值写入视图，修改原数组。

```
a: array[=i32=] = [10, 20, 30, 40];
v: arrayview = a[1..2];
v = [99, 88];                   # a = [10, 99, 88, 40]
```

## 迭代

`arrayview` 可以与 `for` 结合遍历：

```
v: arrayview = a[1..3];
for (x in v) {
    println(x);
}
```

## 方法

| 方法 | 说明 |
| - | - |
| `len` | 返回视图长度 |
| `to_array` | 转换为 `array` |

```
v: arrayview = a[1..3];
println(v.len());               # 2
t: array[=i32=] = v.to_array();
```

> [!NOTE]
> 这些方法由已废除的 Xengine 实现，将在 Xcompiler 逐步补全。

## 类型转换

`arrayview` 可以转换为 `array`，得到该范围内容的副本：

```
v: arrayview = a[0..2];
t: array[=i32=] = v;            # [10, 20]
```

## 注意事项

`arrayview` 指向原数组的一段，对视图的修改会影响原数组。
