Xero 的运行时是一个树遍历解释器，名为 Xengine。它接收 Parser 输出的 ``Ast``，通过递归访问每个节点直接执行。

## Xengine

解释器核心是 `rt::Xengine` 类。它持有运行时环境，并为每种 ``Ast`` 节点类型提供 `Exec()` 重载方法。

### 执行流程

每种 Ast 节点对应一种执行逻辑：

| Ast 节点 | 执行方式 |
| - | - |
| Program | 按顺序，通过 Exec 执行每个子节点 |
| BoolConst | 创建持有布尔值的 ``Obj`` |
| NumConst | 解析数字字符串，创建对应类型的 ``Obj`` |
| CharConst | 创建持有字符值的 ``Obj`` |
| StringConst | 创建持有字符串值的 ``Obj`` |
| IdExpr | 按变量名查环境，返回值 |
| BlockExpr | 按顺序执行每个子节点；无论执行是否抛出异常，退出时都会回收作用域 |
| DeclExpr | 求值右侧表达式并自动转换为目标类型后声明变量；无初始值时创建空对象 |
| OperExpr | 对操作数应用运算符；``&&``/``||`` 在结果确定后短路，不再求值另一侧 |
| ArrayExpr | 创建持有数组的 ``Obj`` |
| FnExpr | 构造 ``Function`` 对象；带名称时声明到当前作用域 |
| FnCallExpr | 求值每个参数；先按名称查 ``FnTable``，未命中则求值被调用者并执行 ``function`` 类型对象函数 |
| MethodCallExpr | 求值目标和参数，按目标类型与方法名查 ``MethodTable`` 并执行 |
| ExprStmt | 求值内部表达式 |
| AssignStmt | 通过 ``Obj`` 方法 ``Origin()`` 获取目标引用，调用类型的 ``assign_`` 方法写入 |
| CondStmt | 求值条件，若为 ``true`` 则执行对应块，否则尝试子条件 |
| LoopSignalStmt | 抛出 ``LoopSignal`` 信号，由外层循环捕获处理 |
| ForStmt | 遍历数据的每个元素，声明迭代变量并执行块；捕获 ``LoopSignal`` 处理 ``break``/``continue`` |
| ReturnSignalStmt | 抛出 ``ReturnSignal`` 信号，由外层函数调用捕获处理 |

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
