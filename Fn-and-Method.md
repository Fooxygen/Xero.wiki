Xero 使用符号表与方法表管理可调用对象：

- **SymbolTable 符号表**：注册函数符号；
- **MethodTable 方法表**：管理绑定到特定类型的方法；

函数实现分为两种：

- **Native**：由 C++ 函数指针实现（仅内置函数，如 `print`）；
- **Lang**：由函数表达式 `FnExpr` 实现（任意函数）；

## 函数签名

函数与方法的签名由 `FnSymbol` 记录，包含返回类型、定长参数段与变参段：

- **定长段**：固定数量的参数，每个参数类型可指定；
- **变参段**：位于定长段之后，允许无限数量的参数，但类型统一固定；

调用时实参需与签名匹配，该检查由 Sema 在编译期完成。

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
- 不携带时，仅返回函数对象，适用于用 `function` 类型的对象接收；

打印函数对象时，输出其签名 `name(params) -> ret_type`；空函数对象输出 `<empty function>`；内置函数输出 `<native function>`。

## 内建函数

内置函数在 Sema 阶段注册到全局作用域：

### type

返回参数的类型名称，其返回的对象类型为 `string`。

### print

调用每个参数的`to_string()`方法，以空格分隔输出，最后不换行。

### println

在 `print` 基础上，输出末尾追加换行。

## 调用解析流程

函数调用分为两步：

1. **Sema 编译期**：按名称查符号表，得到函数签名，检查实参与签名匹配，确定返回类型；
2. **Runtime 运行时**：求值实参；按函数实现类型执行——Native 调用 C++ 指针，Lang 声明形参并执行函数体；

函数体中的 ``return`` 抛出 ``ReturnSignal`` 信号，由调用处捕获并作为返回值。

方法调用的流程：先求 ``target`` 并确定其类型，然后在 ``MethodTable`` 中查找。
