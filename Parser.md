Parser（语法分析器）是 Xero 工具链的第二阶段。它消费 Lexer 产生的 `Token` 流，构建出 `Ast` 表达程序结构。

## Shift-Reduce 语法分析

Xero 使用自底向上的 Shift-Reduce 分析引擎。核心操作只有两个：

- **Shift**：移入，即读取下一个 `Token`，压入符号栈；
- **Reduce**：规约，即匹配符号栈顶的特定模式，替换为更高层的 `Ast` 节点；

Parser 逐个处理 `Token`。每移入一个 `Token` 后，反复尝试应用规约规则直到无法再匹配。

## 语法规则

语法规则在 `rule.cpp` 中定义。每条规则包含：

- 一组符号模式 `SymbolPattern`，用于匹配 `Token` 或 `Ast` 节点；
- 一个规约回调函数，构造新的 Ast 节点；

### 如何定义？

一条规则的组成模板如下。

#### 概览
首先在注释写出用 AstNode 命名表示的规则，每个 Symbol 之间应该有 1 个空格的间隔。

#### Symbols
其次是在大花括号内完成定义，通过 RuleAdd 函数。PATS 是 SymbolPattern 的初始化列表，TT 表示 TokenType，AT 表示 AstType。

单独书写这两种 Type 时，会自动构造 SymbolPattern，被定义为单个匹配 Symbol；而使用 SymbolPattern({}) 构造的是必选多选一匹配 Symbol；使用 SymbolPattern::Opt({}) 构造的是可选多选一匹配 Symbol。

#### Reduce
这里的 Lambda 函数提供当前的 Symbols 栈，auto 处也可写为 `Token::Type token_next`，在某些规则中被用于超前检查下一个即将入栈的 Symbol。

以下方法的数字参数 `x` 都表示 Symbol 在当前规则的位置，第 1 个 Symbol 的位置是 1.
- `Rule::isOptPatternEmpty(symbols, x);`：检查 Symbol 是否填充；
- `Rule::Move<AstNode>(symbols, x)`：将 Symbol 以类型 AstNode 提取；
- `Rule::GetTokenType(symbols, x);`：获取与 Symbol 的 TokenType；

当返回值涉及非 AstNode 类型时（如 nullptr），应该手动标记返回类型 `-> ASTNODE`.

```
// └─ fn id?(exprs?) -> <id, typeexpr> blockexpr -> fnexpr
{
    RuleAdd(
        PATS_INIT{
            TT::Fn,
            SymbolPattern::Opt(AT::IdExpr),
            TT::LParen,
            SymbolPattern::Opt({ AT::Expr, AT::Exprs }),
            TT::RParen,
            TT::Arrow,
            SymbolPattern({ AT::IdExpr, AT::TypeExpr }),
            AT::BlockExpr
        },
        [](SS& symbols, auto) -> ASTNODE {
            std::string name = "";
            if (!Rule::isOptPatternEmpty(2))
                name = Rule::Move<IdExpr>(symbols, 2)->name_;

            if (Rule::is(symbols, 7, AT::IdExpr)) {
                return std::make_unique<FnExpr>(
                    name,
                    std::make_unique<TypeExpr>(
                        Rule::Move<IdExpr>(symbols, 7)->name_,
                        nullptr,
                        false
                    ),
                    Pack2Exprs(symbols, 4),
                    Rule::Move<BlockExpr>(symbols, 8)
                );
            }
            if (Rule::is(symbols, 7, AT::TypeExpr)) {
                return std::make_unique<FnExpr>(
                    name,
                    Rule::Move<TypeExpr>(symbols, 7),
                    Pack2Exprs(symbols, 4),
                    Rule::Move<BlockExpr>(symbols, 8)
                );
            }

            return nullptr;
        }
    );
}
```

### 已定义的规则

> [!NOTE]
> 每个 Symbol 之间以间隔分隔表示。
> 
> 紧贴尾部 '?' 的表示可选；使用尖括号组合的为必选多选一；尖括号内含竖线的为可选多选一；
>
> 过长的 Symbol 使用简称或统一命名，如 `LogicalOper`；

#### 声明与赋值

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `IdExpr [= Exprs? =]` | TypeExpr | 参数化类型表达式 |
| `IdExpr &` | TypeExpr | 引用类型表达式 |
| `IdExpr [= Exprs? =] &` | TypeExpr | 参数化引用类型表达式 |
| `IdExpr : IdExpr` | DeclExpr | 变量声明（无初始值） |
| `IdExpr : TypeExpr` | DeclExpr | 变量声明（无初始值） |
| `DeclExpr = Expr` | DeclExpr | 变量声明（附加初始值） |
| `Expr AssignOper Expr ;` | AssignStmt | 变量赋值与复合赋值 |

#### 表达式列表

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr , Expr` | Exprs | 构建表达式列表 |
| `Exprs , Expr` | Exprs | 扩展表达式列表 |

#### 函数与方法

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Id ( Exprs? )` | FnCallExpr | 函数调用（零或无限多参数） |
| `Expr . Id ( Exprs? )` | MethodCallExpr | 方法调用（零或无限多参数） |
| `( Expr )` | Expr | 括号表达式 |

函数调用和方法调用作为独立语句时，会先归约为 `ExprStmt` 再参与执行。

#### 函数

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `fn Id? ( Exprs? ) -> <Id, TypeExpr> BlockExpr` | FnExpr | 函数表达式（声明返回类型） |
| `fn Id? ( Exprs? ) BlockExpr` | FnExpr | 函数表达式（缺省返回类型） |
| `return Expr? ;` | ReturnSignalStmt | 返回语句 |

#### 运算符

运算符统一归约为 `OperExpr` 节点，通过 `OperType` 区分具体运算：

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr [ Expr ]` | OperExpr | 二元选择运算（`Pick`） |
| `Expr <*, /> Expr` | OperExpr | 二元运算乘除（`Star` / `Slash`） |
| `Expr <%, %%> Expr` | OperExpr | 二元运算取模（`ModT` / `ModF`） |
| `Expr <+, -> Expr` | OperExpr | 二元运算加减（`Plus` / `Minus`） |
| `- Expr` | OperExpr | 一元运算取负（`Neg`） |
| `! Expr` | OperExpr | 一元逻辑非（`Not`） |
| `Expr <RelationOper> Expr` | OperExpr | 二元关系运算（`Gt` / `Lt` / `Ge` / `Le` / `Eq` / `Neq`） |
| `Expr <LogicalOper> Expr` | OperExpr | 二元逻辑运算（`And` / `Or`） |

#### 引用

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `& Expr` | RefExpr | 对变量取得引用 |

#### 数组

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `[ Expr ]` | ArrayExpr | 数组字面量（单元素） |
| `[ Exprs? ]` | ArrayExpr | 数组字面量（零或无限多元素） |

#### 范围

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr .. Expr` | RangeExpr | `[)` 左闭右开范围表达式 |
| `Expr ..= Expr` | RangeExpr | `[]` 双闭范围表达式 |
| `Expr .. Expr .. Expr` | RangeExpr | `[)` 左闭右开含步长范围表达式 |
| `Expr .. Expr ..= Expr` | RangeExpr | `[]` 双闭含步长范围表达式 |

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
| `for ( Id In Expr ) Stmt` | ForStmt | 遍历语句 |
| `while ( Expr ) Stmt` | WhileStmt | 遍历语句 |
| `break ;` | LoopSignalStmt | 退出当前循环 |
| `continue ;` | LoopSignalStmt | 跳过本次遍历 |

`if` 和 `for` 接受任意 `Stmt` 或 `BlockExpr`，当不是 `BlockExpr` 时会被包装为 `BlockExpr`。

#### 语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr ;` | ExprStmt | 表达式语句 |

### 多选模式

使用 `SymbolPattern({})`.

### 可选模式

使用 `SymbolPattern::Opt({})`.

### 延迟与准许规约

每条规则可以附加前置（prefix）或后置（suffix）条件，控制规约的延迟：

- **prefix_delay**：待规约序列之前的符号命中集合时，延迟规约；
- **prefix_allow**：待规约序列之前的符号不在集合中时，延迟规约；
- **suffix_delay**：下一个 `Token` 命中集合时，延迟规约；
- **suffix_allow**：下一个 `Token` 不在集合中时，延迟规约。

例如 `( Expr )` 拆括号规则在 `if`/`elif`/`for` 关键字之后会延迟规约，保留括号以构成结构作用。

一元运算符（`-` `!`）在前一个符号是表达式时会延迟规约，避免 `x - y` 被错误解析为 `x -y`。

### Token 重写

分析开始前，Parser 会先将 `Token` 流中的标识符重写为对应的关键字类型，使关键字更早地以正确的 `TokenType` 进入符号栈。

## 模式匹配

模式匹配使用动态规划算法，判断一组 SymbolPattern 能否匹配符号栈上的符号序列。

DP 匹配支持可选模式、多选模式和变长栈位置，具有很高的灵活性。

`SymbolPattern` 支持层级类型检查。例如，期望 `Expr` 的模式可以匹配 `NumConst`、`OperExpr` 或其他任何表达式子类。
