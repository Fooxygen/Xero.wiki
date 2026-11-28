`match` 是 Xero 的模式匹配语句。它按顺序比较目标值与各分支的模式，执行第一个匹配的分支。

## 语法

```
match (target) {
    pattern => { ... }
    pattern => { ... }
}
```

- 由 `target` 以任意表达式确定匹配目标，由 `pattern` 以模式表达式确定匹配模式；
- 匹配目标的解析类型应为枚举、整型、布尔、字符或结构体；
- 匹配模式不允许重声明；

## 模式

### 常量模式 ConstPattern

使用整型、字符字面量、布尔、枚举变体匹配精确值：

```
match (x) {
    0            => { println("zero"); }
    1            => { println("one"); }
    'a'          => { println("char a"); }
    true         => { println("true"); }
    color::red   => { println("red"); }
}
```

### 通配模式 WildcardPattern

使用 `_` 或 `else` 通配分支匹配任意值：

```
match (x) {
    0    => { println("zero"); }
    else => { println("other"); }
}
```

> [!important]
> 通配分支应放在末尾，其后的分支会被警告为不可达。

### 结构体模式 StructPattern

使用结构体字面量匹配：

```
p: point = point { x = 0, y = 5 };

match (p) {
    point { x = 0, y = 0 } => { println("origin"); }
    point { x = 0, y = _ } => { println("y-axis"); }
    point { y = 0        } => { println("x-axis"); }
    else                   => { println("other"); }
}
```

未列出的，或 `_` 作用于的字段，表示不参与匹配；

## 穷尽性

匹配必须覆盖目标的所有可能值，或包含一个总是匹配的分支。

| 目标 | 要求 |
| - | - |
| 枚举 | 覆盖全部变体，或包含通配分支 |
| 布尔 | 同时包含 `true` 与 `false`，或包含通配分支 |
| 整型或字符 | 必须包含通配分支 |
| 结构体 | 必须包含总是匹配的分支，如 `point { }` 或通配分支 |
