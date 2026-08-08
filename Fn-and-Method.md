Xero 使用两个独立的注册表来管理可调用内置函数：

- **FnTable**：管理内建函数；
- **MethodTable**：管理绑定到特定类型的方法；

## FnTable

`FnTable` 是全局函数注册表，将内建函数名映射到实现。函数按名称查找，接受 `vector<Obj>` 参数，返回一个 `Obj`。

- `Set(name, fn)`：注册函数；
- `Get(name)`：按名称查找函数，未找到时返回 ``nullptr``；

## MethodTable

`MethodTable` 将函数绑定到特定类型，使之成为方法。一个方法由目标类型和方法名共同标识。

- `Set(type, name, fn)`：为指定类型注册方法；
- `Get(type, name)`：按类型和方法名查找；

## Function 类型

``function`` 是 Xero 的可调用类型，其值由函数表达式 ``FnExpr`` 构造：

```
say: function = fn (str: string) {
    println("Hello, " + str);
};
say("Xero");

fn plus(x: i32, y: i32) -> i32 {
    return x + y;
}
println(plus(1, 2));
```

函数表达式是否携带名称，决定是否声明到当前作用域。

- 携带名称时，函数表达式将该函数以该名称声明至当前作用域，并返回函数对象；
- 不携带时，仅返回函数对象，适用于用 ``function`` 类型的对象接收；

打印函数对象时，输出其签名 ``name(params) -> type``；空函数对象输出 ``<undefined function>``。

## 内建函数

### type

返回参数的类型名称，其返回的对象类型为 ``string``。

### print

调用每个参数的``to_string()``方法，以空格分隔输出，最后不换行。

### println

与 ``print`` 相同，但输出末尾追加换行。

## 调用解析流程

当 Xero 遇到函数调用时，将按以下流程处理：

- 求值每个实参，记录实参类型；
- 按函数名在 ``FnTable`` 中查找：
   - 命中：按内建函数执行；
   - 未命中：求值被调用者，若为 ``function`` 类型，则检查实参数量与类型，再声明形参并执行函数体；否则抛异常；

函数体中的 ``return`` 抛出 ``ReturnSignal`` 信号，由调用处捕获并作为返回值；返回值会按声明的返回类型做检查与转换。

方法调用的流程：先求 ``target`` 并确定其类型，然后在 ``MethodTable`` 中查找。``target`` 作为 ``args`` 第一个参数传入，其余显式参数依次排在后面。
