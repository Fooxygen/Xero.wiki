# 全文术语

术语汇总 Wiki 各页面出现的术语、占位符。

## 占位符

- `{xero-profile}`：构建 Xero 工具链所使用的预设；
- `{proj-profile}`：项目配置文件使用的预设；
- `{proj}`：项目名称；

## 项目

### 项目结构 ProjectStructure

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 项目 | Project | `ProjectConfig` |
| 项目根目录 | Project Root | `ProjectConfig::root_` |

### 项目配置 ProjectConfig

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 项目配置 | Config | `Config` |
| 项目配置文件 | Project Config File | `xero.project.toml` |
| 项目配置加载 | Project Config Load | `Config::ProjectConfigLoad` |
| 预设 | Profile | `ProjectConfig::Profile` |
| 构建 | Build | `ProjectConfig::Build` |
| 诊断 | Diagnostic | `ProjectConfig::Diag` |

## 语言

### 命名规范 Naming-Specification

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 单段命名 | Short Name | |
| 多段路径 | Qualified Path | |

### 注释 Comment

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 行注释 | Line Comment | `Lexer::TokenScanSingleComment` |
| 块注释 | Block Comment | `Lexer::TokenScanMultiComment` |

### 表达式与语句 Expression-and-Statement

#### 表达式基础 Expression Basics

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 表达式 | Expression | `Expr` |
| 语句 | Statement | `Stmt` |
| 表达式列表 | Exprs | `Exprs` |
| 块表达式 | Block Expression | `BlockExpr` |
| 表达式语句 | Expression Statement | `ExprStmt` |

#### 表达式形式 Expression Forms

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 标识符表达式 | Identifier Expression | `IdExpr` |
| 引用表达式 | Reference Expression | `RefExpr` |
| 类型表达式 | Type Expression | `TypeExpr` |
| 运算表达式 | Operation Expression | `OperExpr` |
| 范围表达式 | Range Expression | `RangeExpr` |
| 函数表达式 | Function Expression | `FnExpr` |
| 路径表达式 | Path Expression | `PathExpr` |
| 模块引入表达式 | Use Expression | `UseExpr` |

### 变量与常量 Variable-and-Constant

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 变量 | Variable | `sema::Var` |
| 变量声明 | Variable Declaration | `DeclExpr` |
| 推断声明 | Inferred Declaration | `Token::ColonAssign` |
| 元组解构 | Tuple Destructuring | `DeclExpr::tuple_ids_` |
| 变量赋值 | Variable Assignment | `AssignStmt` |
| 常量 | Constant | `VarModifier::Const` |
| 常量声明 | Constant Declaration | `VarModifier::Const` |
| 模块常量 | Module Constant | `ModuleConstantScope` |
| 局部常量 | Local Constant | `VarModifier::Const` |
| 常量表达式 | Constant Expression | `Analyzer::ModuleConstantStructureCheck` |

### 函数与方法 Fn-and-Method

#### 函数 Function

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 函数 | Function | `sema::Fn` |
| 函数作用域 | Function Scope | `sema::FnScope` |
| 函数调用 | Function Call | `FnCallExpr` |
| 函数参数 | Function Argument | `Arg` |
| 函数返回语句 | Function Return Statement | `ReturnSignalStmt` |

#### 函数重载 Function Overload

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 函数重载 | Function Overload | `sema::FnOverload` |
| 函数调用方类型 | Function Caller Type | `FnOverload::caller_type_` |
| 函数返回类型 | Function Return Type | `FnOverload::return_type_` |
| 函数定长参数段 | Function Fixed Parameter Segment | `FnOverload::params_type_fix_` |
| 函数变长参数段 | Function Variadic Parameter Segment | `FnOverload::params_type_var_` |
| 函数修饰符 | Function Modifier | `FnModifier` |
| 函数重载注册 | Function Overload Add | `Fn::OverloadAdd` |

#### 函数实现 Function Implementation

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 函数实现 | Function Implementation | `FnImpl` |
| 原生函数实现 | Native Function Implementation | `NativeFnImpl` |
| 语言函数实现 | Language Function Implementation | `LangFnImpl` |
| 函数实现表 | Function Implementation Table | `FnImplTable` |

#### 方法 Method

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 方法 | Method | `MethodCallExpr` |
| 方法调用 | Method Call | `MethodCallExpr` |
| 方法重载 | Method Overload | `sema::FnOverload` |
| 方法实现 | Method Implementation | `FnImpl` |

### 条件语句 Condition

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 条件语句 | Conditional Statement | `CondStmt` |

### 匹配语句 Match

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 匹配语句 | Match Statement | `MatchStmt` |
| 匹配分支 | Match Branch | `MatchBranchExpr` |
| 模式 | Pattern | `Pattern` |
| 其他模式 | Any Pattern | `AnyPattern` |
| 常量模式 | Const Pattern | `ConstPattern` |
| 结构体模式 | Struct Pattern | `StructPattern` |

### 循环语句 Loop

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 遍历语句 | For Statement | `ForStmt` |
| 循环语句 | While Statement | `WhileStmt` |
| 循环控制 | Loop Control | `LoopSignalStmt` |
| 迭代对象 | Iterable | `ForStmt::data_` |

### 类型系统 Type

#### 内置类型 Builtin Types

| 中文命名 | 类型名 | 英文命名 | 代码命名 |
| - | - | - | - |
| 无值类型 | `none` | None Type | `sema::TypeTable::none_` |
| 布尔类型 | `bool` | Bool Type | `sema::TypeTable::bool_` |
| 字节类型 | `byte` | Byte Type | `sema::TypeTable::byte_` |
| 32 位整数类型 | `i32` | 32-bit Integer Type | `sema::TypeTable::i32_` |
| 64 位整数类型 | `i64` | 64-bit Integer Type | `sema::TypeTable::i64_` |
| 32 位浮点类型 | `f32` | 32-bit Float Type | `sema::TypeTable::f32_` |
| 64 位浮点类型 | `f64` | 64-bit Float Type | `sema::TypeTable::f64_` |
| 字符类型 | `char` | Character Type | `sema::TypeTable::char_` |
| 字符串类型 | `string` | String Type | `sema::TypeTable::string_` |
| 字符串视图类型 | `stringview` | String View Type | `sema::TypeTable::stringview_` |
| 数组类型 | `array` | Array Type | `sema::TypeTable::array_` |
| 数组视图类型 | `arrayview` | Array View Type | `sema::TypeTable::arrayview_` |
| 范围类型 | `range` | Range Type | `sema::TypeTable::range_` |
| 内存持有类型 | `mem` | Memory Holding Type | `sema::TypeTable::mem_` |
| 内存视图类型 | `memview` | Memory View Type | `sema::TypeTable::memview_` |

#### 类型结构 Type Structure

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 基本类型 | Basic Type | `sema::BasicType` |
| 参数化类型 | Parametric Type | `sema::ParametricType` |
| 引用类型 | Reference Type | `sema::ReferenceType` |
| 绑定类型 | Binding Type | `sema::BindingType` |
| 结构体类型 | Struct Type | `sema::StructType` |
| 枚举类型 | Enum Type | `sema::EnumType` |
| 枚举变体 | Enum Variant | `sema::EnumVariant` |
| 元组类型 | Tuple Type | `sema::TupleType` |
| 内存持有类型 | Memory Holding Type | `sema::TypeTable::mem_` |
| 内存视图类型 | Memory View Type | `sema::TypeTable::memview_` |
| 类型名称 | Type Name | `Type::name_` |
| 类型参数 | Type Parameter | `ParametricType::params_` |

#### 类型定义 Type Definition

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 类型定义 | Type | `sema::Type` |
| 类型定义表 | Type Definition Table | `TypeTable` |
| 类型作用域 | Type Scope | `TypeScope` |
| 引用类型解包 | Reference Unwrap | `Type::ReferenceUnwrap` |

#### 类型实现 Type Implementation

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 类型实现 | Type Implementation | `xcompiler::TypeImpl` |
| 类型实现表 | Type Implementation Table | `TypeImplTable` |

#### 类型语法 Type Syntax

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 结构体声明 | Struct Declaration | `StructDeclExpr` |
| 枚举声明 | Enum Declaration | 
| 字段 | Field | `sema::Field` |`EnumDeclExpr` |
| 字段访问 | Field Access | `FieldAccessExpr` |

#### 类型转换 Type Cast

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 隐式类型提升 | Implicit Type Promotion | `TypeTable::Common` |
| 无损转换集合 | Lossless Cast Set | `Type::casts_` |
| 有损转换集合 | Lossy Cast Set | `Type::casts_lossy_` |
| 显式类型转换 | Explicit Type Cast | `FnCallExpr::cast_type_` |
| 类型转换图 | Type Cast Graph | `TypeTable::CastRecompute` |

#### 类型方法 Type Methods

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 类型方法表 | Type Method Table | `FnScope` |
| 类型允许的参数数量 | Type Allowed Parameter Count | `BasicType::params_cnt_` |
| 类型的参数绑定列表 | Type Parameter Binding List | `BasicType::params_binding_` |
| 类型协议方法 | Type Protocol Method | `@` |
| 构造方法 | Make Method | `@make` |
| 打印方法 | Print Method | `@print` |
| 转换方法 | Cast Method | `@cast` |
| 赋值方法 | Assign Method | `@assign` |
| 拷贝方法 | Copy Method | `@copy` |
| 释放方法 | Release Method | `@release` |

### 内存管理 Memory

#### 内存模型 Memory Model

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 作用域释放槽 | Release Slot | `ReleaseSlot` |
| 作用域释放发射 | Release Emit | `ReleaseEmit` |
| 变量释放栈 | Variable Release Stack | `release_var_scopes_` |
| 临时值释放栈 | Value Release Stack | `release_val_scopes_` |
| 生产点 | Production Site | |

#### 所有权 Ownership

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 所有权 | Ownership | |
| 借用 | Borrow | `ValBorrow` |
| 接管 | Own | `ValOwn` |
| 值拷贝 | Value Copy | `ValCopy` |

### 字面量 Literal

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 字面量 | Literal | `Const` |
| 数字字面量 | Number Literal | `NumConst` |
| 布尔字面量 | Boolean Literal | `BoolConst` |
| 字符字面量 | Character Literal | `CharConst` |
| 字符串字面量 | String Literal | `StringConst` |
| 数组字面量 | Array Literal | `ArrayLitExpr` |
| 元组字面量 | Tuple Literal | `TupleLitExpr` |
| 结构体字面量 | Struct Literal | `StructLitExpr` |
| 字段初始化项 | Field Initializer | `FieldInitExpr` |

### 运算符 Operator

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 运算符 | Operator | `OperType` |
| 算术运算符 | Arithmetic Operator | `Token::ArithOper` |
| 关系运算符 | Relational Operator | `Token::RelationOper` |
| 逻辑运算符 | Logical Operator | `Token::LogicalOper` |
| 赋值运算符 | Assignment Operator | `Token::AssignOper` |
| 范围运算符 | Range Operator | `Token::DotDot` / `Token::DotDotEq` |
| 选择运算符 | Selection Operator | `OperType::Pick` |

### 模块 Module

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 模块 | Module | `context::Module` |
| 模块文件 | Module File | |
| 模块名 | Module Name | `Module::name_` |
| 模块全名 | Module Full Name | `Module::name_full_` |

### 包 Package

#### 包与命名空间 Packages and Namespaces

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 包 | Package | |
| 包文件夹 | Package Folder | |
| 包配置文件 | Package Config File | `xero.package.toml` |
| 包名 | Package Name | |
| 命名空间 | Namespace | `Module::namespaces_` |
| 命名空间文件夹 | Namespace Folder | |
| 访问路径 | Access Path | `Path` |
| 命名空间别名 | Namespace Alias | `Module::namespaces_alias_` |

#### 作用域 Scopes

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 匿名作用域 | Anonymous Scope | `Scope` |
| 具名作用域 | Named Scope | `Namespace` |

#### 集合与依赖 Collections and Dependencies

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 模块集合 | Module Set | `ProjectConfig::modules_` / `Context::modules_` |
| 包集合 | Package Set | `ProjectConfig::packages_` |
| 依赖 | Dependency | `context::Deps` |

## 工具链

### 上下文 Context

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 上下文 | Context | `context::Context` |
| 项目模块加载 | Project Modules Load | `Context::ModulesProjectLoad` |
| 模块依赖加载 | Dependency Load | `Context::ModuleDependencyLoad` |

### 词法分析 Lexer

#### 词法单元 Tokens

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 词法分析 | Lexical Analysis | `lexer::Lexer` |
| 关键字 | Keyword | `Token::Keyword` |
| 标识符 | Identifier | `Token::Id` |
|  | Token | `Token` |
|  | Token Stream | `Lexer::tokens_` |
|  | Token Type | `Token::Type` |
|  | Lexeme | `Token::lexeme_` |
|  | Token Scan | `Lexer::TokenNext` |
|  | Token Generation | `Lexer::TokenGen` / `Lexer::TokensGen` |

#### 源码位置 Source Location

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 源码位置 | Source Location | `Loc` |
| 行号 | Line | `Loc::line_` |
| 列号 | Column | `Loc::col_` |

### 语法分析 Parser

#### 解析流程 Parse Flow

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 语法分析 | Syntax Analysis | `parser::Parser` |
| 移入 | Shift | `Parser::Shift` |
| 规约 | Reduce | `Parser::ReduceTry` |
| 符号 | Symbol | `parser::Symbol` |
| 符号栈 | Symbol Stack | `Parser::symbols_` |
| 语法规则 | Grammar Rule | `parser::Rule` |
| 规约回调 | Reduce Callback | `Rule::ReduceCallback` |

#### 模式规则 Pattern Rules

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 符号模式 | Symbol Pattern | `parser::SymbolPattern` |
| 多选模式 | Alternative Pattern | `SymbolPattern({})` |
| 可选模式 | Optional Pattern | `SymbolPattern::Opt({})` |
| 前缀延迟规约 | Prefix Delay | `Rule::prefix_delay_` |
| 前缀准许规约 | Prefix Allow | `Rule::prefix_allow_` |
| 后缀延迟规约 | Suffix Delay | `Rule::suffix_delay_` |
| 后缀准许规约 | Suffix Allow | `Rule::suffix_allow_` |
| Token 转符号 | Token to Symbol | `Parser::Token2Symbol` |
| 模式匹配 | Pattern Matching | `Rule::PatternsMatchTry` |

#### 解析状态 Parser State

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 移入位置 | Move Position | `Parser::move_positions_` |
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
| 根节点 | Program | `Program` / `Parser::root_` |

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

#### 编译后端 Compiler Backend

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 代码生成 | Xcompiler | `xcompiler::Xcompiler` |
| 后端 | Backend | `xcompiler::Backend` |
| 槽位作用域 | Slot Scope | `xcompiler::SlotScope` |

#### 中间表示 Intermediate Representation

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 中间表示 | Intermediate Representation | `llvm::Module` |
| IR 生成 | IR Generation | `IRGen::Process` |
| IR 输出 | IR Output | `Backend::IROutput` |
| IR 优化 | IR Optimization | `Optimizer::Run` |

#### 目标与链接 Targets and Linking

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 目标代码 | Object Code | `Backend::ObjectCodeOutput` |
| 目标文件 | Object File | |
| 链接 | Link | `Xcompiler::Run` |