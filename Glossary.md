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
