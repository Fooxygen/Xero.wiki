# 全文术语

全文术语汇总 Wiki 各页面出现的术语、占位符。

## 占位符

- `{xero-profile}`：构建 Xero 工具链所使用的预设；
- `{proj-profile}`：项目配置文件使用的预设；
- `{proj}`：项目名称；

## 项目

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 项目 | Project | `ProjectConfig` |
| 项目配置文件 | Project Config File | `xero.project.toml` |
| 项目配置加载 | Project Config Load | `Config::ProjectConfigLoad` |
| 项目根目录 | Project Root | `ProjectConfig::root_` |
| 预设 | Profile | `ProjectConfig::Profile` |
| 构建 | Build | `ProjectConfig::Build` |
| 诊断 | Diagnostic | `ProjectConfig::Diag` |

## 语言

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 行注释 | Line Comment | `Lexer::TokenScanSingleComment` |
| 块注释 | Block Comment | `Lexer::TokenScanMultiComment` |
| 关键字 | Keyword | `Token::Keyword` |
| 标识符 | Identifier | `Token::Id` |
| 类型定义 | Type | `sema::Type` |
| 函数定义 | Function | `sema::Fn` |
| 运算符 | Operator | `OperType` |
| 算术运算符 | Arithmetic Operator | `Token::ArithOper` |
| 关系运算符 | Relational Operator | `Token::RelationOper` |
| 逻辑运算符 | Logical Operator | `Token::LogicalOper` |
| 赋值运算符 | Assignment Operator | `Token::AssignOper` |
| 范围运算符 | Range Operator | `Token::DotDot` / `Token::DotDotEq` |
| 选择运算符 | Selection Operator | `OperType::Pick` |
| 隐式类型提升 | Implicit Type Promotion | `TypeTable::Common` |
| 匿名作用域 | Anonymous Scope | `Scope` |
| 具名作用域 | Named Scope | `Namespace` |
| 单段短名 | Short Name | |
| 多段路径 | Qualified Path | |
| 迭代对象 | Iterable | `ForStmt::data_` |
| 表达式 | Expression | `Expr` |
| 字面量 | Literal | `Const` |
| 语句 | Statement | `Stmt` |
| 表达式列表 | Expression List | `Exprs` |
| 块表达式 | Block Expression | `BlockExpr` |
| 标识符表达式 | Identifier Expression | `IdExpr` |
| 引用表达式 | Reference Expression | `RefExpr` |
| 类型表达式 | Type Expression | `TypeExpr` |
| 变量声明 | Variable Declaration | `DeclExpr` |
| 推断声明 | Inferred Declaration | `Token::ColonAssign` |
| 元组解构 | Tuple Destructuring | `DeclExpr::tuple_ids_` |
| 常量声明 | Constant Declaration | `VarModifier::Const` |
| 常量 | Constant | `VarModifier::Const` |
| 模块常量 | Module Constant | `ModuleConstantScope` |
| 局部常量 | Local Constant | `VarModifier::Const` |
| 常量表达式 | Constant Expression | `Analyzer::ModuleConstantStructureCheck` |
| 运算表达式 | Operation Expression | `OperExpr` |
| 范围表达式 | Range Expression | `RangeExpr` |
| 数组字面量 | Array Literal | `ArrayLitExpr` |
| 元组字面量 | Tuple Literal | `TupleLitExpr` |
| 函数调用 | Function Call | `FnCallExpr` |
| 方法调用 | Method Call | `MethodCallExpr` |
| 函数表达式 | Function Expression | `FnExpr` |
| 路径表达式 | Path Expression | `PathExpr` |
| use 表达式 | Use Expression | `UseExpr` |
| 结构体声明 | Struct Declaration | `StructDeclExpr` |
| 结构体字面量 | Struct Literal | `StructLitExpr` |
| 字段初始化项 | Field Initializer | `FieldInitExpr` |
| 字段访问 | Field Access | `FieldAccessExpr` |
| 枚举声明 | Enum Declaration | `EnumDeclExpr` |
| 匹配分支 | Match Branch | `MatchBranchExpr` |
| 模式 | Pattern | `Pattern` |
| 其他模式 | Any Pattern | `AnyPattern` |
| 常量模式 | Const Pattern | `ConstPattern` |
| 结构体模式 | Struct Pattern | `StructPattern` |
| 数字字面量 | Number Literal | `NumConst` |
| 布尔字面量 | Boolean Literal | `BoolConst` |
| 字符字面量 | Character Literal | `CharConst` |
| 字符串字面量 | String Literal | `StringConst` |
| 表达式语句 | Expression Statement | `ExprStmt` |
| 变量赋值 | Variable Assignment | `AssignStmt` |
| 条件语句 | Conditional Statement | `CondStmt` |
| 匹配语句 | Match Statement | `MatchStmt` |
| 循环控制 | Loop Control | `LoopSignalStmt` |
| 返回语句 | Return Statement | `ReturnSignalStmt` |
| 遍历语句 | For Statement | `ForStmt` |
| 循环语句 | While Statement | `WhileStmt` |
| 根节点 | Program | `Program` |

### 模块与包 Module-and-Package

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 模块 | Module | `context::Module` |
| 模块文件 | Module File |  |
| 模块名 | Module Name | `Module::name_` |
| 模块全名 | Module Full Name | `Module::name_full_` |
| 包 | Package |  |
| 包文件夹 | Package Folder |  |
| 包配置文件 | Package Config File | `xero.package.toml` |
| 包名 | Package Name |  |
| 命名空间 | Namespace | `Module::namespaces_` |
| 命名空间文件夹 | Namespace Folder |  |
| 访问路径 | Access Path | `Path` |
| 命名空间别名 | Namespace Alias | `Module::namespaces_alias_` |
| 模块集合 | Module Set | `ProjectConfig::modules_` / `Context::modules_` |
| 包集合 | Package Set | `ProjectConfig::packages_` |
| 依赖 | Dependency | `context::Deps` |

### 类型

#### 类型系统 Type

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 类型语义层 | Type Semantic Layer | `sema::Type` |
| 类型实现层 | Type Implementation Layer | `xcompiler::TypeImpl` |
| 基本类型 | Basic Type | `sema::BasicType` |
| 字段 | Field | `sema::Field` |
| 结构体类型 | Struct Type | `sema::StructType` |
| 枚举类型 | Enum Type | `sema::EnumType` |
| 枚举变体 | Enum Variant | `sema::EnumVariant` |
| 元组类型 | Tuple Type | `sema::TupleType` |
| 参数化类型 | Parametric Type | `sema::ParametricType` |
| 引用类型 | Reference Type | `sema::ReferenceType` |
| 绑定类型 | Binding Type | `sema::BindingType` |
| 类型名称 | Type Name | `Type::name_` |
| 类型参数 | Type Parameter | `ParametricType::params_` |
| 无损转换集合 | Lossless Cast Set | `Type::casts_` |
| 有损转换集合 | Lossy Cast Set | `Type::casts_lossy_` |
| 显式类型转换 | Explicit Type Cast | `FnCallExpr::cast_type_` |
| 类型转换图 | Type Cast Graph | `TypeTable::CastRecompute` |
| 类型方法表 | Type Method Table | `FnScope` |
| 类型允许的参数数量 | Type Allowed Parameter Count | `BasicType::params_cnt_` |
| 类型的参数绑定列表 | Type Parameter Binding List | `BasicType::params_binding_` |
| 类型定义表 | Type Definition Table | `TypeTable` |
| 类型作用域 | Type Scope | `TypeScope` |
| 类型实现表 | Type Implementation Table | `TypeImplTable` |
| 引用类型解包 | Reference Unwrap | `Type::ReferenceUnwrap` |
| 内存方法 | Memory Method | `@copy` / `@release` |
| 打印方法 | Print Method | `@print` |
| 转换方法 | Cast Method | `@cast` |
| 赋值方法 | Assign Method | `@assign` |
| 类型协议方法 | Type Protocol Method | `@` |

#### 内存管理 Memory

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 内存方法 | Memory Method | `@copy` / `@release` |
| 拷贝方法 | Copy Method | `@copy` |
| 释放方法 | Release Method | `@release` |
| 作用域释放槽 | Release Slot | `ReleaseSlot` |
| 变量释放栈 | Variable Release Stack | `release_var_scopes_` |
| 临时值释放栈 | Value Release Stack | `release_val_scopes_` |
| 作用域释放发射 | Release Emit | `ReleaseEmit` |
| 生产点 | Production Site |  |
| 所有权 | Ownership |  |
| 借用 | Borrow | `ValBorrow` |
| 接管 | Own | `ValOwn` |
| 值拷贝 | Value Copy | `ValCopy` |
| 右值 | Right Value |  |
| 左值 | Left Value |  |

### 函数与方法 Fn-and-Method

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 函数 | Function | `sema::Fn` |
| 函数重载 | Function Overload | `sema::FnOverload` |
| 函数作用域 | Function Scope | `sema::FnScope` |
| 函数调用方类型 | Function Caller Type | `FnOverload::caller_type_` |
| 函数返回类型 | Function Return Type | `FnOverload::return_type_` |
| 函数定长参数段 | Function Fixed Parameter Segment | `FnOverload::params_type_fix_` |
| 函数变长参数段 | Function Variadic Parameter Segment | `FnOverload::params_type_var_` |
| 函数修饰符 | Function Modifier | `FnModifier` |
| 重载注册 | Overload Add | `Fn::OverloadAdd` |
| 函数参数 | Function Argument | `Arg` |
| 函数实现 | Function Implementation | `FnImpl` |
| 原生函数实现 | Native Function Implementation | `NativeFnImpl` |
| 语言函数实现 | Language Function Implementation | `LangFnImpl` |
| 函数实现表 | Function Implementation Table | `FnImplTable` |
| 方法 | Method | `MethodCallExpr` |
| 方法调用 | Method Call | `MethodCallExpr` |
| 方法重载 | Method Overload | `sema::FnOverload` |
| 方法实现 | Method Implementation | `FnImpl` |

## 工具链

### 上下文 Context

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 上下文 | Context | `context::Context` |
| 项目配置 | Config | `Config` |
| 项目模块加载 | Project Modules Load | `Context::ModulesProjectLoad` |
| 模块依赖加载 | Dependency Load | `Context::ModuleDependencyLoad` |
| 函数作用域 | Function Scope | `Context::fn_scope_` |

### 词法分析 Lexer

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 词法分析 | Lexical Analysis | `lexer::Lexer` |
|  | Token | `Token` |
|  | Token Stream | `Lexer::tokens_` |
|  | Token Type | `Token::Type` |
|  | Lexeme | `Token::lexeme_` |
| 源码位置 | Source Location | `Loc` |
| 行号 | Line | `Loc::line_` |
| 列号 | Column | `Loc::col_` |
|  | Token Scan | `Lexer::TokenNext` |
|  | Token Generation | `Lexer::TokenGen` / `Lexer::TokensGen` |

### 语法分析 Parser

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 语法分析 | Syntax Analysis | `parser::Parser` |
| 移入 | Shift | `Parser::Shift` |
| 规约 | Reduce | `Parser::ReduceTry` |
| 符号 | Symbol | `parser::Symbol` |
| 符号栈 | Symbol Stack | `Parser::symbols_` |
| 符号模式 | Symbol Pattern | `parser::SymbolPattern` |
| 语法规则 | Grammar Rule | `parser::Rule` |
| 规约回调 | Reduce Callback | `Rule::ReduceCallback` |
| 多选模式 | Alternative Pattern | `SymbolPattern({})` |
| 可选模式 | Optional Pattern | `SymbolPattern::Opt({})` |
| 前缀延迟规约 | Prefix Delay | `Rule::prefix_delay_` |
| 前缀准许规约 | Prefix Allow | `Rule::prefix_allow_` |
| 后缀延迟规约 | Suffix Delay | `Rule::suffix_delay_` |
| 后缀准许规约 | Suffix Allow | `Rule::suffix_allow_` |
| Token 转符号 | Token to Symbol | `Parser::Token2Symbol` |
| 模式匹配 | Pattern Matching | `Rule::PatternsMatchTry` |
| 移入位置 | Move Position | `Parser::move_positions_` |
| 根节点 | Root Node | `Parser::root_` |
| 块作用域 | Brace Scope | `Parser::scopes_brace_` |

### 抽象语法树 Ast

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 抽象语法树节点 | Abstract Syntax Tree | `AstNode` |
| 抽象语法树节点类型 | Node Type | `AstNode::Type` |
| 表达式基类 | Expression Base | `Expr` |
| 语句基类 | Statement Base | `Stmt` |
| 字面量基类 | Literal Base | `Const` |
| 语义类型 | Resolved Type | `resolved_type_` |
| 类型兼容 | Type Compatibility | `AstNode::IsTypeCompatible` |
| 可视化输出 | Visualized Output | `AstNode::Print` |

### 语义分析 Sema

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 语义分析 | Semantic Analysis | `sema::Analyzer` |
| 语义分析器 | Analyzer | `sema::Analyzer` |
| 变量作用域 | Variable Scope | `sema::VarScope` |
| 内置函数注册 | Builtin Function Registration | `Analyzer::BuiltinFnRegister` |
| 类型推断 | Type Inference | `Analyzer::Process` |
| 重载查找 | Overload Lookup | `Fn::OverloadLookup` |

### 代码生成 Xcompiler

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 代码生成 | Xcompiler | `xcompiler::Xcompiler` |
| 后端 | Backend | `xcompiler::Backend` |
| 槽位作用域 | Slot Scope | `xcompiler::SlotScope` |
| 中间表示 | Intermediate Representation | `llvm::Module` |
| IR 生成 | IR Generation | `IRGen::Process` |
| IR 输出 | IR Output | `Backend::IROutput` |
| IR 优化 | IR Optimization | `Optimizer::Run` |
| 目标代码 | Object Code | `Backend::ObjectCodeOutput` |
| 目标文件 | Object File |  |
| 链接 | Link | `Xcompiler::Run` |
