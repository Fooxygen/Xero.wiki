Xero 的运行时是一个树遍历解释器，名为 Xengine。它接收 Parser 输出的 ``Ast``，通过递归访问每个节点直接执行。

## Xengine

解释器核心是 `rt::Xengine` 类。它持有运行时环境，并为每种 ``Ast`` 节点类型提供 `Exec()` 重载方法。

### 执行流程

递归遍历 Ast 节点，使用 ``Xengine`` 的 ``Exec()`` 方法执行节点。

## 环境

`Env` 类使用作用域栈管理变量存储，每个作用域是一个 `unordered_map`。

- `ScopePush()`：新建一层作用域；
- `ScopePop()`：退出当前作用域；
- `Declare(name, obj)`：声明新变量到当前作用域；
- `Assign(name, obj)`：更新已有变量（从内向外查找）；
- `Get(name)`：获取变量值（从内向外查找）；

## 调用包装器

Xengine 提供两个模板，用于安全调用类型函数指针：

- `CallThrow(call, args...)`：函数指针为 ``nullptr`` 时抛异常；
- `CallTry(call, args...)`：函数指针为 ``nullptr`` 时返回 ``none`` 值，并由上层处理；
