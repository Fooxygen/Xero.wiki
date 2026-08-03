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
| `IdExpr : IdExpr = Expr ;` | DeclStmt | 变量声明（有初始值） |
| `IdExpr : IdExpr ;` | DeclStmt | 变量声明（无初始值） |
| `Expr = Expr ;` | AssignStmt | 变量赋值（支持下标） |
| `Expr += Expr ;` | AssignStmt | 复合赋值（展开为 ``target = target + value``） |
| `Expr -= Expr ;` | AssignStmt | 复合赋值（展开为 ``target = target - value``） |

#### 表达式列表

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr , Expr` | Exprs | 构建表达式列表 |
| `Exprs , Expr` | Exprs | 扩展表达式列表 |

#### 函数与方法

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Id ( Expr )` | FnCallExpr | 函数调用（单参数） |
| `Id ( Exprs? )` | FnCallExpr | 函数调用（零或无限多参数） |
| `Expr . Id ( Expr )` | MethodCallExpr | 方法调用（单参数） |
| `Expr . Id ( Exprs? )` | MethodCallExpr | 方法调用（零或无限多参数） |
| `( Expr )` | Expr | 括号表达式 |

函数调用和方法调用作为独立语句时，会先归约为 ``ExprStmt`` 再参与执行。

#### 运算符

运算符统一归约为 ``OperExpr`` 节点，通过 ``OperType`` 区分具体运算：

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr [ Expr ]` | OperExpr | 二元容器选择（``Pick``） |
| `Expr *\|/ Expr` | OperExpr | 二元运算乘除（``Star`` / ``Slash``） |
| `Expr +\|- Expr` | OperExpr | 二元运算加减（``Plus`` / ``Minus``，带优先级检查） |
| `- Expr` | OperExpr | 一元运算取负（``Neg``） |
| `! Expr` | OperExpr | 一元逻辑非（``Not``） |
| `Expr RelationOper Expr` | OperExpr | 二元关系运算（``Gt`` / ``Lt`` / ``Ge`` / ``Le`` / ``Eq`` / ``Neq``） |
| `Expr LogicalOper Expr` | OperExpr | 二元逻辑运算（``And`` / ``Or``） |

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
| `if ( Expr ) Stmt` | CondStmt | 条件语句 |
| `if ( Expr ) Stmt elif ( Expr ) Stmt` | CondStmt | 条件语句（含 elif 分支） |
| `if ( Expr ) Stmt else Stmt` | CondStmt | 条件语句（含 else 分支） |
| `CondStmt elif ( Expr ) Stmt` | CondStmt | 扩展条件分支 |
| `CondStmt else Stmt` | CondStmt | 条件语句末支 |

#### 循环语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `for ( Id In Expr ) Stmt` | ForStmt | 迭代语句 |
| `break ;` | LoopSignalStmt | 退出当前循环 |
| `continue ;` | LoopSignalStmt | 跳过本次迭代 |

``if`` 和 ``for`` 接受任意 ``Stmt``，当不是 ``BlockStmt`` 时会被包装为 ``BlockStmt``。

#### 语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr ;` | ExprStmt | 表达式语句 |

### 可选模式

使用 `SymbolPattern::Opt()` 可以标记某个模式为可选。可选模式下，将根据符号栈状态决定是否消耗符号。

### 延迟与准许规约

每条规则可以附加前置（prefix）或后置（suffix）条件，控制规约的延迟：

- **prefix_delay**：待规约序列之前的符号命中集合时，延迟规约；
- **prefix_allow**：待规约序列之前的符号不在集合中时，延迟规约；
- **suffix_delay**：下一个 ``Token`` 命中集合时，延迟规约；
- **suffix_allow**：下一个 ``Token`` 不在集合中时，延迟规约。

例如 ``( Expr )`` 拆括号规则在 ``if``/``elif``/``for`` 关键字之后会延迟规约，保留括号以构成结构作用。

### Token 重写

分析开始前，Parser 会先将 ``Token`` 流中的标识符重写为对应的关键字类型，使关键字更早地以正确的 ``TokenType`` 进入符号栈。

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
