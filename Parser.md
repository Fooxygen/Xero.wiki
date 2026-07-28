Parser（语法分析器）是 Xero 工具链的第二阶段。它消费 Lexer 产生的 ``Token`` 流，构建出 ``Ast`` 表达程序结构。

## Shift-Reduce 语法分析

Xero 使用自底向上的 Shift-Reduce 分析引擎。核心操作只有两个：

- **Shift**：移入，即读取下一个 ``Token``，压入符号栈；
- **Reduce**：规约，即匹配符号栈顶的特定模式，替换为更高层的 ``Ast`` 节点；

Parser 逐个处理 ``Token``。每移入一个 ``Token`` 后，反复尝试应用规约规则直到无法再匹配。

### 花括号作用域

遇到 ``{`` 时记录当前符号栈位置，遇到 ``}`` 时将该范围内所有符号归约为一个 ``BlockStmt`` 节点。

## 语法规则

语法规则在 `rule.cpp` 中定义。每条规则包含：

- 一组符号模式 ``SymbolPattern``，用于匹配 ``Token`` 或 ``Ast`` 节点；
- 一个规约回调函数，构造新的 Ast 节点；

### 已定义的规则

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `IdExpr : IdExpr = Expr ;` | DeclStmt | 变量声明 |
| `Expr = Expr ;` | AssignStmt | 变量赋值（支持下标） |
| `Expr +\|- Expr` | OperExpr | 加减法（带优先级检查） |
| `Expr *\|/ Expr` | OperExpr | 乘除法 |
| `- Expr` | NegExpr | 一元取负 |
| `( Expr )` | Expr | 括号表达式 |
| `Expr RelationOper Expr` | OperExpr | 关系运算 |
| `Expr LogicalOper Expr` | OperExpr | 逻辑运算 |
| `Id ( Expr )` | FnCallExpr | 函数调用（单参数） |
| `Id ( Exprs? )` | FnCallExpr | 函数调用（零或无限多参数） |
| `Expr . Id ( Exprs? )` | MethodCallExpr | 方法调用 |
| `! Expr` | NotExpr | 逻辑非 |
| `Expr [ Expr ]` | PickExpr | 下标选择表达式 |
| `Expr [ Expr .. Expr ]` | PickExpr | 左闭右开区间选择表达式 |
| `Expr [ Expr .. Expr .. Expr ]` | PickExpr | 左闭右开含步长区间选择表达式 |
| `Expr [ Expr .. Expr ..= Expr ]` | PickExpr | 双闭含步长区间选择表达式 |
| ``[ Exprs? ]`` | ArrayExpr | 数组字面量 |
| `if ( Expr ) BlockStmt` | CondStmt | 条件语句 |
| `CondStmt elif ( Expr ) BlockStmt` | CondStmt | 扩展条件分支 |
| `CondStmt else BlockStmt` | CondStmt | 条件语句末支 |
| `Expr .. Expr` | RangeExpr | `[)`左闭右开区间表达式 |
| `Expr .. Expr .. Expr` | RangeExpr | `[)`左闭右开含步长区间表达式 |
| `Expr .. Expr ..= Expr` | RangeExpr | `[]`双闭含步长区间表达式 |
| `for ( Id In RangeExpr ) BlockStmt` | ForStmt | 迭代语句 |
| `Expr , Expr` | Exprs | 构建参数列表 |
| `Exprs , Expr` | Exprs | 扩展参数列表 |

### 可选模式

使用 `SymbolPattern::Opt()` 可以标记某个模式为可选。可选模式下，将根据符号栈状态决定是否消耗符号。

### 优先级处理

`+` 和 `-` 的优先级低于 `*` 和 `/`。Parser 遇到 `+` 或 `-` 时，会检查下一个 ``Token`` 是否为高优先级运算符。如果是，则推迟规约，等待高优先级运算符先规约。

## 模式匹配

模式匹配使用动态规划算法，判断一组 SymbolPattern 能否匹配符号栈上的符号序列。

DP 匹配支持可选模式和变长栈位置，具有很高的灵活性。

`SymbolPattern` 支持层级类型检查。例如，期望 `Expr` 的模式可以匹配 `NumConst`、`OperExpr` 或其他任何表达式子类。
