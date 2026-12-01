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

### 其他模式 AnyPattern

使用 `else` 分支匹配任意值：

```
match (x) {
    0    => { println("zero");  }
    else => { println("other"); }
}
```

> [!important]
> `else` 分支应放在末尾，其后的分支会被警告为不可达。

### 常量模式 ConstPattern

使用整型、字符、布尔、枚举变体匹配精确值：

```
x: i32 = 1;
match (x) {
    0 => { println("zero"); }
    1 => { println("one");  }
}

y: char = 'a';
match (x) {
    'a' => { println("char a"); }
    'b' => { println("char b"); }
}

z: bool = false;
match (x) {
    true  => { println("true");  }
    false => { println("false"); }
}

w: color = color::green;
match (x) {
    color::red   => { println("red"); }
    color::green => { println("green"); }
    color::blue  => { println("blue"); }
}
```

### 结构体模式 StructPattern

使用结构体字面量匹配：

```
p: point = point { x = 0, y = 5 };

match (p) {
    point { x = 0, y = 0 } => { println("origin"); }
    point { x = 0        } => { println("y-axis"); }
    point { y = 0        } => { println("x-axis"); }
    else                   => { println("other"); }
}
```

未列出的字段表示不参与匹配；

## 穷尽性

匹配必须覆盖目标的所有可能值，或包含一个总是匹配的分支。

| 目标 | 要求 |
| - | - |
| 枚举 | 覆盖全部变体，或包含其它分支 |
| 布尔 | 同时包含 `true` 与 `false`，或包含其它分支 |
| 整型或字符 | 必须包含其它分支 |
| 结构体 | 必须包含总是匹配的分支，如 `point { }` 或其它分支 |
