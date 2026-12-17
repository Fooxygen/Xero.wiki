`struct` 是 Xero 的结构体类型，用于把一组具名字段组合为一个值类型。

## 声明

```
struct point {
    x: i32;
    y: i32;
}
```

- 只能声明在模块顶层；
- 字段按声明顺序排列，决定内存布局；
- 字段名不可重复，字段类型必须已定义；
- 声明结尾不加分号；
- 可以按引用包含自身，但不能按值包含自身：

```
struct node {
    next: node&;            # 正确
}

struct node {
    next: node;             # 错误：按值递归
}
```

## 字面量

结构体字面量使用类型名后跟花括号构造：

```
p: point = point { x = 1, y = 2 };
```

未列出的字段取空值：

```
p: point = point { x = 1 };     # y = 0
```

字段名可以按声明顺序省略：

```
p: point = point { 1, 2 };
q: point = point { 3 };         # y = 0
```

字段必须存在、不可重复。命名与省略不能混用，省略的字段数不能超过定义字段数。

## 空值

无初值的结构体变量，所有字段写入空值：

```
p: point;                   # x = 0, y = 0
```

## 字段访问

字段访问返回字段的引用，可以读取，也可以赋值：

```
p: point;
p.x = 1;
p.y = 2;

println(p.x);               # 1
```

## 方法

在 `struct` 体内用 `fn` 声明方法，`self` 隐式存在，类型为结构体引用，无需写进参数列表：

```
struct point {
    x: i32;
    y: i32;

    fn distance2() -> f32 {
        return self.x * self.x + self.y * self.y;
    }

    fn move(dx: i32, dy: i32) {
        self.x += dx;
        self.y += dy;
    }
}
```

```
p: point = point { x = 3, y = 4 };
println(p.distance2());     # 25
p.move(1, 1);
println(p.x, p.y);          # 4 5
```
