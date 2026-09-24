# 全文术语

全文术语汇总 Wiki 各页面出现的术语。

## 语言

### 语言规范 Language-Specification

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 语句 | Statement | `Stmt` |
| 行注释 | Line Comment | `Lexer::TokenScanSingleComment` |
| 块注释 | Block Comment | `Lexer::TokenScanMultiComment` |
| 变量声明 | Variable Declaration | `DeclExpr` |
| 变量赋值 | Variable Assignment | `AssignStmt` |
| 函数调用 | Function Call | `FnCallExpr` |
| 方法调用 | Method Call | `MethodCallExpr` |
| 表达式语句 | Expression Statement | `ExprStmt` |
| 块语句 | Block Statement | `BlockExpr` |
| 条件语句 | Conditional Statement | `CondStmt` |
| 遍历语句 | For Statement | `ForStmt` |
| 循环语句 | Loop Control | `LoopSignalStmt` |
| 跳出整个循环 | Break | `LoopSignal::Break` |
| 跳过本次循环 | Continue | `LoopSignal::Continue` |
| 函数 | Function | `Fn` |
| 函数表达式 | Function Expression | `FnExpr` |
| 返回语句 | Return Statement | `ReturnSignalStmt` |
| 类型 | Type | `sema::Type` |
| 字面量 | Literal | `Const` |
| 运算符 | Operator | `OperType` |
| 算术运算符 | Arithmetic Operator | `ArithOper` |
| 关系运算符 | Relational Operator | `RelationOper` |
| 逻辑运算符 | Logical Operator | `LogicalOper` |
| 范围运算符 | Range Operator | `RangeExpr` |
| 选择运算符 | Selection Operator | `Pick` |
| 隐式类型提升 | Implicit Type Promotion | `TypeTable::Common` |
| 标识符 | Identifier | `IdExpr` |
| 作用域 | Scope | `VarTable` |
| 迭代对象 | Iterable | `ForStmt::data_` |

### 类型

#### 类型系统 Type

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 类型语义层 | Type Semantic Layer | `sema::Type` |
| 类型实现层 | Type Implementation Layer | `xcompiler::TypeImpl` |
| 基本类型 | Basic Type | `sema::BasicType` |
| 参数化类型 | Parametric Type | `sema::ParametricType` |
| 引用类型 | Reference Type | `sema::ReferenceType` |
| 绑定类型 | Binding Type | `sema::BindingType` |
| 类型名称 | Type Name | `Type::name_` |
| 类型参数 | Type Parameter | `ParametricType::params_` |
| 类型转换集合 | Type Cast Set | `Type::casts_` |
| 类型转换方法签名 | Type Cast Method Signature | `Type::casts_fnsign_` |
| 类型转换图 | Type Cast Graph | `TypeTable::CastRecompute` |
| 类型方法表 | Type Method Table | `FnTable` |
| 类型允许的参数数量 | Type Allowed Parameter Count | `BasicType::params_cnt_` |
| 类型的参数绑定列表 | Type Parameter Binding List | `BasicType::params_binding_` |
| 类型定义表 | Type Definition Table | `TypeTable` |
| 类型实现表 | Type Implementation Table | `TypeImplTable` |
| 引用类型解包 | Reference Unwrap | `Type::ReferenceUnwrap` |
| 内存方法 | Memory Method | `@copy` / `@release` |
| 打印方法 | Print Method | `@print` |
| 转换方法 | Cast Method | `@cast` |
| 赋值方法 | Assign Method | `@assign` |
| 内部方法标记 | Internal Method Marker | `@` |

#### 内存管理 Memory

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 内存方法 | Memory Method | `@copy` / `@release` |
| 拷贝方法 | Copy Method | `@copy` |
| 释放方法 | Release Method | `@release` |
| 右值 | Right Value | 无 |
| 左值 | Left Value | 无 |

### 函数与方法 Fn-and-Method

| 中文命名 | 英文命名 | 代码命名 |
| - | - | - |
| 函数 | Function | `sema::Fn` |
| 函数签名 | Function Signature | `sema::FnSign` |
| 函数表 | Function Table | `sema::FnTable` |
| 函数调用方类型 | Function Caller Type | `FnSign::caller_type_` |
| 函数返回类型 | Function Return Type | `FnSign::return_type_` |
| 函数定长参数段 | Function Fixed Parameter Segment | `FnSign::params_type_fix_` |
| 函数变长参数段 | Function Variadic Parameter Segment | `FnSign::params_type_var_` |
| 函数修饰符 | Function Modifier | `FnModifier` |
| 函数重载 | Function Overload | `Fn::SignAdd` / `Fn::SignLookup` |
| 函数参数 | Function Argument | `Arg` |
| 函数实现 | Function Implementation | `FnImpl` |
| 原生函数实现 | Native Function Implementation | `NativeFnImpl` |
| 语言函数实现 | Language Function Implementation | `LangFnImpl` |
| 函数实现表 | Function Implementation Table | `FnImplTable` |
| 方法 | Method | `MethodCallExpr` |
| 方法调用 | Method Call | `MethodCallExpr` |
| 方法签名 | Method Signature | `FnSign` |
| 方法实现 | Method Implementation | `FnImpl` |
