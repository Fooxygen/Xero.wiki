语法分析 Parser 是 Xero 工具链的第二阶段。它消费 Lexer 产生的 `Token` 流，构建出 `Ast` 表达程序结构。

## 语法分析 Shift-Reduce

Xero 使用自底向上的 Shift-Reduce 分析引擎。核心操作只有两个：

- **Shift**：移入，即读取下一个 `Token`，压入符号栈；遇到 `{` / `}` 时会折叠块作用域，把其中的符号包成 `BlockExpr`；
- **Reduce**：规约，即匹配符号栈后缀的特定模式，替换为更高层的 `Ast` 节点；

Parser 逐个处理 `Token`。每移入一个 `Token` 后，反复尝试应用语法规则直到无法再匹配。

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

单独书写这两种 Type 时，会自动构造 SymbolPattern，被定义为单个匹配 Symbol；而使用 SymbolPattern({}) 构造的是多选模式；使用 SymbolPattern::Opt({}) 构造的是可选模式。

#### Reduce
这里的 Lambda 函数提供下一个即将入栈的 `Token` 类型，在某些规则中被用于超前检查。

以下方法的数字参数 `x` 都表示 Symbol 在当前规则的位置，第 1 个 Symbol 的位置是 1.
- `IsOptPatternEmpty(x)`：检查 Symbol 是否填充；
- `Move<AstNode>(x)`：将 Symbol 以类型 AstNode 提取；
- `PatternTokenTypeGet(x)`：获取 Symbol 的 TokenType；

以上均为 `Parser` 的成员方法，直接在规则回调中调用。

当返回值涉及非 AstNode 类型时（如 nullptr），应该手动标记返回类型 `-> ASTNODE`.

```
// └─ fn id?(exprs?) ->? <id, typeexpr, pathexpr>? blockexpr -> fnexpr
{
    RuleAdd(
        PATS_INIT{
            TT::Fn,
            SymbolPattern::Opt(AT::IdExpr),
            TT::LParen,
            SymbolPattern::Opt({ AT::Expr, AT::Exprs }),
            TT::RParen,
            SymbolPattern::Opt(TT::Arrow),
            SymbolPattern::Opt({ AT::IdExpr, AT::TypeExpr, AT::PathExpr }),
            AT::BlockExpr
        },
        [this](auto) -> ASTNODE {
            // Name
            std::string name = "";
            if (!IsOptPatternEmpty(2)) {
                name = Move<IdExpr>(2)->name_;
            }

            // Params
            auto params = Pack2Exprs(*this, 4);
            for (auto& param : params->exprs_) {
                if (param->type_ != AT::DeclExpr) {
                    throw LogErr(LogStage::Parser, std::format(
                        "parameter of function must be a declaration, not '{}'",
                        param->TypeName()
                    ), param->loc_);
                }
            }

            // Return Type
            bool has_arrow       = !IsOptPatternEmpty(6);
            bool has_return_type = !IsOptPatternEmpty(7);
            std::unique_ptr<TypeExpr> return_type = nullptr;

            if (has_arrow && !has_return_type) {
                throw LogErr(LogStage::Parser, "return type expected after '->'", PatternLocGet(6));
            }
            if (!has_arrow && has_return_type) {
                throw LogErr(LogStage::Parser, "function return type must follow '->'", PatternLocGet(7));
            }
            
            if (has_return_type) {
                if      (IsPattern(7, AT::IdExpr)) {
                    return_type = std::make_unique<TypeExpr>(
                        Move<IdExpr>(7)->name_, nullptr, false
                    );
                }
                else if (IsPattern(7, AT::TypeExpr)) {
                    return_type = Move<TypeExpr>(7);
                }
                else if (IsPattern(7, AT::PathExpr)) {
                    return_type = std::make_unique<TypeExpr>(
                        PathGet(Move<PathExpr>(7)), nullptr, false
                    );
                }
            }

            return std::make_unique<FnExpr>(
                name,
                std::move(return_type),
                std::move(params),
                Move<BlockExpr>(8)
            );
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

#### 表达式列表

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr , Expr` | Exprs | 构建表达式列表 |
| `Exprs , Expr` | Exprs | 扩展表达式列表 |

#### 路径

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `IdExpr :: IdExpr` | PathExpr | 构建路径 |
| `PathExpr :: IdExpr` | PathExpr | 扩展路径 |

#### use 语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `use IdExpr` | UseExpr | 引入模块 |
| `use PathExpr` | UseExpr | 引入含路径的模块 |

#### 声明与赋值

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `IdExpr &` | TypeExpr | 引用类型表达式 |
| `IdExpr [= Exprs? =]` | TypeExpr | 参数化类型表达式 |
| `IdExpr [= Exprs? =] &` | TypeExpr | 参数化引用类型表达式 |
| `PathExpr &` | TypeExpr | 含路径的引用类型表达式 |
| `PathExpr [= Exprs? =]` | TypeExpr | 含路径的参数化类型表达式 |
| `PathExpr [= Exprs? =] &` | TypeExpr | 含路径的参数化引用类型表达式 |
| `IdExpr : IdExpr` | DeclExpr | 变量声明（无初始值） |
| `IdExpr : TypeExpr` | DeclExpr | 变量声明（无初始值） |
| `IdExpr : PathExpr` | DeclExpr | 含路径的变量声明（无初始值） |
| `DeclExpr = Expr` | DeclExpr | 变量声明（附加初始值） |
| `const DeclExpr ;` | DeclExpr | 常量声明 |
| `Expr AssignOper Expr ;` | AssignStmt | 变量赋值与复合赋值 |
| `Struct IdExpr BlockExpr` | StructDeclExpr | 结构体声明 |
| `Enum IdExpr BlockExpr` | EnumDeclExpr | 枚举声明 |
| `<IdExpr, PathExpr> BlockExpr` | StructLitExpr | 结构体字面量 |

#### 函数与方法

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr . Id` | FieldAccessExpr | 字段访问 |
| `IdExpr = Expr` | FieldInitExpr | 字段初始化项 |
| `FieldAccessExpr ( Exprs? )` | MethodCallExpr | 方法调用（零或无限多参数） |
| `Id ( Exprs? )` | FnCallExpr | 函数调用（零或无限多参数） |

函数调用和方法调用作为独立语句时，会先归约为 `ExprStmt` 再参与执行。

#### 函数

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `fn Id? ( Exprs? ) ->? <Id, TypeExpr, PathExpr>? BlockExpr` | FnExpr | 函数表达式，返回类型可省略 |
| `return Expr? ;` | ReturnSignalStmt | 返回语句 |

Parser 会校验参数必须是 `DeclExpr`；`->` 之后必须有返回类型，返回类型也不能脱离 `->` 单独出现。

#### 引用

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `& Expr` | RefExpr | 对变量取得引用 |

#### 表达式

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `( Expr )` | Expr | 括号表达式 |

#### 运算符

运算符统一归约为 `OperExpr` 节点，通过 `OperType` 区分具体运算：

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr [ Expr ]` | OperExpr | 二元选择运算（`Pick`） |
| `Expr <*, /> Expr` | OperExpr | 二元运算乘除（`Star` / `Slash`） |
| `Expr <%, %%> Expr` | OperExpr | 二元运算取模（`ModT` / `ModF`） |
| `Expr <+, -> Expr` | OperExpr | 二元运算加减（`Plus` / `Minus`） |
| `Expr <RelationOper> Expr` | OperExpr | 二元关系运算（`Gt` / `Lt` / `Ge` / `Le` / `Eq` / `Neq`） |
| `Expr <LogicalOper> Expr` | OperExpr | 二元逻辑运算（`And` / `Or`） |
| `- Expr` | OperExpr | 一元运算取负（`Neg`） |
| `! Expr` | OperExpr | 一元逻辑非（`Not`） |

上表按运算符分类列举；实际实现中，所有二元运算由一条规则统一匹配，一元 `-` / `!` 由另一条规则匹配，再依运算符选择 `OperType`。

#### 数组

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `[ Exprs? ]` | ArrayLitExpr | 数组字面量（零或无限多元素） |

#### 范围

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr .. Expr .. Expr` | RangeExpr | `[)` 左闭右开含步长范围表达式 |
| `Expr .. Expr ..= Expr` | RangeExpr | `[]` 双闭含步长范围表达式 |
| `Expr .. Expr` | RangeExpr | `[)` 左闭右开范围表达式 |
| `Expr ..= Expr` | RangeExpr | `[]` 双闭范围表达式 |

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
| `break ;` | LoopSignalStmt | 跳出整个循环 |
| `continue ;` | LoopSignalStmt | 跳过本次循环 |
| `for ( Id In Expr ) Stmt` | ForStmt | 遍历语句 |
| `while ( Expr ) Stmt` | WhileStmt | 条件循环语句 |

`if`、`elif`、`else`、`for`、`while` 接受任意 `Stmt` 或 `BlockExpr`，当不是 `BlockExpr` 时会被包装为 `BlockExpr`。

#### 匹配语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `match ( Expr ) BlockExpr` | MatchStmt | 模式匹配语句 |
| `Expr => BlockExpr` | MatchBranchExpr | 分支；左侧表达式转换为模式 |
| `else => BlockExpr` | MatchBranchExpr | 通配分支 |

`Expr => BlockExpr` 的左侧先按普通表达式解析，再由 `Pack2Pattern` 转换：`_` 转为 `WildcardPattern`，结构体字面量转为 `StructPattern`，其余转为 `ConstPattern`。

#### 表达式语句

| 模式 | 产生节点 | 说明 |
| - | - | - |
| `Expr ;` | ExprStmt | 以语句形式出现的表达式 |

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

- **前缀延迟规约 `prefix_delay`**：待规约序列之前的符号命中集合时，延迟规约；
- **前缀准许规约 `prefix_allow`**：待规约序列之前的符号不在集合中时，延迟规约；
- **后缀延迟规约 `suffix_delay`**：下一个 `Token` 命中集合时，延迟规约；
- **后缀准许规约 `suffix_allow`**：下一个 `Token` 不在集合中时，延迟规约；

例如 `( Expr )` 拆括号规则在 `if`/`elif`/`for` 等关键字之后会延迟规约，保留括号以构成结构作用；此外在下一个 `Token` 为 `{` 或 `->` 时也会延迟。

一元运算符（`-` `!`）在前一个符号是表达式时会延迟规约，避免 `x - y` 被错误解析为 `x -y`。

### Token 重写

分析开始前，Parser 会先将 `Token` 流中的标识符重写为对应的关键字类型，使关键字更早地以正确的 `TokenType` 进入符号栈。

### 收尾

处理完所有 `Token` 后，Parser 把符号栈中剩余的 `Ast` 节点折叠为根节点 `Program`。若存在无法规约的符号则报错。

## 模式匹配

模式匹配使用动态规划算法，判断一组 SymbolPattern 能否匹配符号栈上的符号序列。

DP 匹配支持可选模式、多选模式和变长栈位置，具有很高的灵活性。

`SymbolPattern` 支持层级类型检查。例如，期望 `Expr` 的模式可以匹配 `NumConst`、`OperExpr` 或其他任何表达式子类。
