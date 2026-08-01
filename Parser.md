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

#### 声明与赋值

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `IdExpr : IdExpr = Expr ;` | DeclStmt | 变量声明 |
| `Expr = Expr ;` | AssignStmt | 变量赋值（支持下标） |

#### 表达式列表

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr , Expr` | Exprs | 构建表达式列表 |
| `Exprs , Expr` | Exprs | 扩展表达式列表 |

#### 函数与方法

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `FnCallExpr ;` | FnCallExpr | 函数调用语句 |
| `MethodCallExpr ;` | MethodCallExpr | 方法调用语句 |
| `Id ( Expr )` | FnCallExpr | 函数调用（单参数） |
| `Id ( Exprs? )` | FnCallExpr | 函数调用（零或无限多参数） |
| `Expr . Id ( Expr )` | MethodCallExpr | 方法调用（单参数） |
| `Expr . Id ( Exprs? )` | MethodCallExpr | 方法调用（零或无限多参数） |
| `( Expr )` | Expr | 括号表达式 |

#### 运算符

运算符统一归约为 ``OperExpr`` 节点，通过 ``OperType`` 区分具体运算：

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr [ Expr ]` | OperExpr | 容器选择（``Pick``） |
| `Expr *\|/ Expr` | OperExpr | 运算乘除（``Star`` / ``Slash``） |
| `Expr +\|- Expr` | OperExpr | 运算加减（``Plus`` / ``Minus``，带优先级检查） |
| `- Expr` | OperExpr | 运算一元取负（``Neg``） |
| `! Expr` | OperExpr | 逻辑非（``Not``） |
| `Expr RelationOper Expr` | OperExpr | 关系运算（``Gt`` / ``Lt`` / ``Ge`` / ``Le`` / ``Eq`` / ``Neq``） |
| `Expr LogicalOper Expr` | OperExpr | 逻辑运算（``And`` / ``Or`` / ``Not``） |

#### 数组

| 模式 | 产生节点 | 说明 |
| - | - | - |
| ``[ Expr ]`` | ArrayExpr | 数组字面量（单元素） |
| ``[ Exprs? ]`` | ArrayExpr | 数组字面量（零或无限多元素） |

#### 范围

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr .. Expr` | RangeExpr | `[)` 左闭右开区间表达式 |
| `Expr ..= Expr` | RangeExpr | `[]` 双闭区间表达式 |
| `Expr .. Expr .. Expr` | RangeExpr | `[)` 左闭右开含步长区间表达式 |
| `Expr .. Expr ..= Expr` | RangeExpr | `[]` 双闭含步长区间表达式 |

#### 逻辑语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `if ( Expr ) BlockStmt` | CondStmt | 条件语句 |
| `CondStmt elif ( Expr ) BlockStmt` | CondStmt | 扩展条件分支 |
| `CondStmt else BlockStmt` | CondStmt | 条件语句末支 |
| `for ( Id In Expr ) BlockStmt` | ForStmt | 迭代语句 |

### 可选模式

使用 `SymbolPattern::Opt()` 可以标记某个模式为可选。可选模式下，将根据符号栈状态决定是否消耗符号。

### 优先级处理

Parser 根据运算符优先级决定规约顺序。优先级从高到低为：

| 优先级 | 运算符 |
| - | - |
| 高 | 一元 ``-`` ``!`` |
| | ``[ ]`` |
| | ``*`` ``/`` |
| | ``+`` ``-`` |
| | ``>`` ``>=`` ``<`` ``<=`` ``==`` ``!=`` |
| | ``&&`` |
| 低 | ``\|\|`` |
| 独立 | ``..`` ``..=`` |

## 模式匹配

模式匹配使用动态规划算法，判断一组 SymbolPattern 能否匹配符号栈上的符号序列。

DP 匹配支持可选模式和变长栈位置，具有很高的灵活性。

`SymbolPattern` 支持层级类型检查。例如，期望 `Expr` 的模式可以匹配 `NumConst`、`OperExpr` 或其他任何表达式子类。
