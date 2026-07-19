Xero 使用两个独立的注册表来管理可调用对象：

- **FnTable**：管理独立函数；
- **MethodTable**：管理绑定到特定类型的方法；

## FnTable

`FnTable` 是全局函数注册表，将函数名映射到实现。函数按名称查找，接受 `vector<Obj>` 参数，返回一个 `Obj`。

- `Set(name, fn)`：注册函数；
- `Get(name)`：按名称查找函数；

## MethodTable

`MethodTable` 将函数绑定到特定类型，使之成为方法。一个方法由目标类型和方法名共同标识。

- `Set(type, name, fn)`：为指定类型注册方法；
- `Get(type, name)`：按类型和方法名查找；

## 内建函数

### type

返回参数的类型名称，结果为 ``string``。

```
println(type(42));         # i32
println(type(true));       # bool
println(type("Xero"));     # string
```

### print

将每个参数以空格分隔输出，最后不换行。

```
print("hello", 42);
```

### println

与 `print` 相同，但输出末尾追加换行。

## 内建方法

### string.len

返回字符串长度，类型为 `i32`。

```
s: string = "Xero";
len: i32 = s.len();     # len = 4
```

## 调用解析流程

当 Xero 遇到调用时，将按以下流程处理：

1. **函数调用**：在 ``FnTable`` 中按名称查找。未找到则抛异常；

2. **方法调用**：先求 ``target`` 并确定其类型，然后在 ``MethodTable`` 中查找。``target`` 作为 ``args`` 第一个参数传入，其余显式参数依次排在后面；
