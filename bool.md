`bool` 是 Xero 的布尔类型，用于表达真与假，占 1 字节，属于值类型。

## 字面量

`bool` 只有两个值：`true` 和 `false`。

```
b: bool = true;
c: bool = false;
```

## 运算

`bool` 支持关系运算和逻辑运算：

```
x: bool = true == false;            # false
y: bool = true != false;            # true
z: bool = !true;                    # false
```

### 关系

使用关系运算符 `==` `!=` `<` `>` `<=` `>=`，比较两个布尔值，结果仍为 `bool`。

```
a: bool = true > false;             # true
b: bool = true < false;             # false
c: bool = false <= false;           # true
```

### 逻辑

使用逻辑运算符 `&&` `||` `!`，进行逻辑运算。

```
a: bool = true && false;            # false
b: bool = true || false;            # true
c: bool = !(true && false);         # true
```

支持短路求值：

```
x: bool = false && (10 / 0 == 0);   # 右侧表达式不会执行，避免除零错误
```

### 优先级

逻辑运算符的优先级低于关系运算符：

```
x: bool = 1 < 2 && 3 > 2;           # true && true = true
```

## 条件判断

`bool` 常作为条件语句的判断依据：

```
if (b) {
    println("b is true");
}
else {
    println("b is false");
}
```

## 方法

`bool` 没有内置方法。
