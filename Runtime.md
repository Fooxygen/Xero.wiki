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
| StringConst | 创建持有字符串值的 ``Obj`` |
| IdExpr | 按变量名查环境，返回值 |
| OperExpr | 求值左右操作数，统一提升为公共类型后应用运算符 |
| NegExpr | 求值操作数，应用一元取负 |
| NotExpr | 求值操作数，应用逻辑非 |
| PickExpr | 对目标执行下标或范围选择，返回元素或元素列表 |
| FnCallExpr | 求值每个参数，按函数名查 ``FnTable`` 并执行 |
| MethodCallExpr | 求值目标和参数，按目标类型与方法名查 ``MethodTable`` 并执行 |
| BlockStmt | 按顺序执行每个子节点 |
| DeclStmt | 求值右侧表达式，自动转换为目标类型后声明变量 |
| AssignStmt | 通过 Origin 获取目标的引用，调用类型的 ``assign`` 方法赋值 |
| CondStmt | 求值条件，若为 ``true`` 则执行对应块，否则尝试子条件 |
| ForStmt | 遍历 RangeExpr 的每个值，声明迭代变量到当前作用域并执行块 |

## 环境

`Env` 类使用作用域栈管理变量存储，每个作用域是一个 `unordered_map`。

- `ScopePush()`：新建一层作用域；
- `ScopePop()`：退出当前作用域；
- `Declare(name, obj)`：声明新变量到当前作用域；
- `Assign(name, obj)`：更新已有变量（从内向外查找）；
- `Get(name)`：获取变量值（从内向外查找）；

## 值对象

`Obj` 是 Xero 运行时的统一值表示。它使用 ``union`` 高效存储不同类型：

- 值类型直接存储在 ``union`` 中；
- 引用类型通过 `RefData` 指针存储，附带引用计数；

`Obj` 提供工厂方法构造各类值。

### 引用计数

字符串对象使用引用计数管理内存。

每个 `RefData` 实例持有实际数据的指针和一个计数器。`Obj` 拷贝时计数增加，析构时计数减少，归零时自动释放底层数据。

## Origin

``Origin`` 用于获取变量或容器元素的引用，而非拷贝值。赋值语句 ``AssignStmt`` 通过 ``Origin`` 获取目标位置，再调用类型的 ``assign`` 方法写入。

``Origin`` 支持链式解析，例如 ``arr[0][1..2]`` 会先解析外层的 ``arr[0]``，再在内层的子范围上继续解析。

## 调用包装器

Xengine 提供两个模板，用于安全调用类型函数指针：

- `CallThrow(call, args...)`：函数指针为 ``nullptr`` 时抛异常；
- `CallTry(call, args...)`：函数指针为 ``nullptr`` 时返回 `none` 值，并由上层处理；
