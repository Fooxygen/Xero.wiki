`enum` 是 Xero 的枚举类型，用于表达一组具名常量。

## 声明

```
enum name {
    variant;
    variant;
}
```

- 只能声明在模块顶层；
- 至少包含一个变体，变体名不可重复；
- 枚举内可以声明方法；

```
enum color {
    red;
    green;
    blue;
}
```

## 变体

使用 `::` 访问变体：

```
c: color = color::red;
p: a::b::color = a::b::color::red;
```

变体是常量，不可赋值：

```
color::red = color::blue;       # 错误：不能给变体赋值
```

## 方法

在枚举体内用 `fn` 声明方法，`self` 隐式存在，类型为枚举引用：

```
enum color {
    red;
    green;
    blue;

    fn is_warm() -> bool {
        return self == color::red;
    }
}
```

```
c: color = color::red;
println(c.is_warm());           # true
```

枚举会自动注册以下类型协议方法：

| 方法 | 说明 |
| - | - |
| `@copy` | 拷贝值 |
| `@release` | 释放值，无操作 |
| `@eq` | 相等比较 |
| `@neq` | 不等比较 |
| `@cast` | 显式转换为 `i32` 或 `i64` |
| `@print` | 输出枚举值 |

除 `@print` 外，在枚举内重新声明这些方法会报错。

## 比较与转换

枚举支持 `==` 与 `!=`：

```
a: bool = color::red == color::red;     # true
b: bool = color::red != color::blue;    # true
```

转换为整数使用显式类型转换：

```
i: i32 = i32(color::green);     # 1
l: i64 = i64(color::blue);      # 2
```

## 打印

默认输出：

```
println(color::red);            # color::red
```

枚举内可以覆盖 `@print`：

```
enum color {
    red;
    green;
    blue;

    fn @print() {
        if   (self == color::red)   print("Red");
        elif (self == color::green) print("Green");
        else                        print("Blue");
    }
}
```
