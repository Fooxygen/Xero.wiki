`if` `elif` `else` 是 Xero 的条件匹配语句。它在条件为真时进入执行体。

## 语法

```
if   (cond) { ... }
elif (cond) { ... }
else        { ... }
```
```
if (x > 0) {
    println("positive");
}
elif (x == 0) {
    println("zero");
}
else {
    println("negative");
}
```

- 条件必须为 `bool`；
- `else` 只会紧跟最近的一个 `if` 系列块语句；
