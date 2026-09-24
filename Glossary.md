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
