## for 语句

```
for (id in iterable) { ... }
```

`range`、`array`、`arrayview`、`string`、`stringview` 可作为迭代对象。以 `range` 为例：

```
for (i in 0..15)        { println(i); }
for (i in 0..=15)       { println(i); }
for (i in 0..3.2..5)    { println(i); }
```

循环体内可以使用 `break` 和 `continue` 控制循环流程：

- `break`：立即退出当前循环；
- `continue`：跳过本次遍历的剩余部分，直接进入下一次遍历；

```
for (i in 0..10) {
    if (i == 5) break;
    println(i);             # 0 1 2 3 4
}
```

> [!important]
> 在循环外使用 `break` 或 `continue` 是非法的。下文的 while 语句也是同样的限制。


## while 语句

使用 `while` 执行循环，条件为真时反复进入执行体。

条件必须为 `bool`。

```
while (cond) { ... }
while (cond) stmt
```
```
i: i32 = 0;
while (i < 5) {
    println(i); i += 1;
}                           # 0 1 2 3 4
```
