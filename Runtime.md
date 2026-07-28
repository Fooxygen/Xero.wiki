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
| OperExpr | 求值左右操作数，统一提升为公共类型后应用运算符 |
| NegExpr | 求值操作数，应用一元取负 |
| NotExpr | 求值操作数，应用逻辑非 |
| PickExpr | 调用类型的 ``pick_`` 方法，返回元素引用或视图 |
| FnCallExpr | 求值每个参数，按函数名查 ``FnTable`` 并执行 |
| MethodCallExpr | 求值目标和参数，按目标类型与方法名查 ``MethodTable`` 并执行 |
| ArrayExpr | 创建持有数组的 ``Obj`` |
| BlockStmt | 按顺序执行每个子节点 |
| DeclStmt | 求值右侧表达式，自动转换为目标类型后声明变量 |
| AssignStmt | 通过 ``Obj`` 方法 ``Origin()`` 获取目标引用，调用类型的 ``assign_`` 方法写入 |
| CondStmt | 求值条件，若为 ``true`` 则执行对应块，否则尝试子条件 |
| ForStmt | 遍历范围表达式的每个值，声明迭代变量到当前作用域并执行块 |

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
