## 条件语句

条件必须为 `bool`。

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

`else` 只会紧跟最近的一个 `if` 系列块语句。
