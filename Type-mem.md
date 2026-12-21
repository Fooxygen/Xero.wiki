`mem` 是 Xero 的内存持有类型，持有数据指针与容量，并在释放时回收内存。

## 构造

`mem()` 构造空内存，`mem(n)` 分配 `n` 字节：

```
m: mem = mem(16);
e: mem = mem();
```

## 方法

| 方法 | 说明 |
| - | - |
| `alloc(n)` | 释放当前内存并重新分配 `n` 字节 |
| `capacity()` | 返回容量 |
| `view()` | 返回覆盖全部内存的 `memview` |
| `slice(l, r)` | 返回 `[l, r)` 范围的 `memview` |
