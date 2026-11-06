抽象语法树 Ast 是 Parser 输出的中间表示。它将 Xero 程序的语法结构组织成树形节点，每个节点描述一种语法构造。

## 节点继承体系

抽象语法树节点使用 C++ 类继承组织，基类按功能类别划分：

```
AstNode
├── Expr                 (表达式基类)
│   ├── Const            (字面量基类)
│   │   ├── NumConst     (数字字面量)
│   │   ├── BoolConst    (布尔字面量)
│   │   ├── CharConst    (字符字面量)
│   │   └── StringConst  (字符串字面量)
│   ├── BlockExpr        (块表达式)
│   │   └── Program      (根节点)
│   ├── IdExpr           (变量引用)
│   ├── RefExpr          (引用表达式)
│   ├── TypeExpr         (类型表达式)
│   ├── DeclExpr         (变量声明)
│   ├── OperExpr         (运算表达式)
│   ├── RangeExpr        (范围表达式)
│   ├── ArrayLitExpr     (数组字面量)
│   ├── FnExpr           (函数表达式)
│   ├── FnCallExpr       (函数调用)
│   ├── MethodCallExpr   (方法调用)
│   ├── StructDeclExpr   (结构体声明)
│   ├── FieldAccessExpr  (字段访问)
│   ├── StructLitExpr    (结构体字面量)
│   ├── FieldInitExpr    (字段初始化项)
│   ├── PathExpr         (路径表达式)
│   └── UseExpr          (use 表达式)
├── Stmt                 (语句基类)
│   ├── ExprStmt         (表达式语句)
│   ├── AssignStmt       (变量赋值)
│   ├── CondStmt         (条件语句)
│   ├── LoopSignalStmt   (循环控制信号)
│   ├── ReturnSignalStmt (返回信号)
│   ├── ForStmt          (遍历语句)
│   └── WhileStmt        (循环语句)
└── Exprs                (逗号分隔的表达式列表)
```

## 节点说明

| 抽象语法树节点类型 | 字段 | 说明 | 示例 |
| - | - | - | - |
| Program | children | 根节点 | |
| NumConst | value, resolved_value | 数字字面量，及解析后的数值（整型/浮点联合） | 42, 3.14 |
| BoolConst | value | 布尔字面量 | true |
| CharConst | codepoint, format | 字符字面量 | 'a' |
| StringConst | value | 字符串字面量 | "hello" |
| BlockExpr | children | 块表达式，作为函数体、条件和遍历主体 | |
| IdExpr | name | 按名称引用变量 | x |
| RefExpr | target | 对变量取得引用 | &x |
| TypeExpr | basic_type, params, isReferred | 类型表达式 | array[=i32=] |
| DeclExpr | id, bind_type, value | 带类型标注的变量声明 | x: i32 = 3 |
| OperExpr | oper_type, lexpr, rexpr | 运算表达式 | x + y, -x, arr[0] |
| RangeExpr | lexpr, rexpr, step, is_closed, iter_type | 范围表达式 | 0..3.2..5 |
| ArrayLitExpr | elems, elem_type | 数组字面量，及推断的元素类型 | [1, 2, 3] |
| FnExpr | name, return_type, params, body, ret_resolved_type, fnsign | 函数表达式，及返回类型与签名 | fn (x: i32) {} |
| FnCallExpr | callee, args, callee_fnsign | 函数调用，及解析出的签名 | println(x) |
| MethodCallExpr | caller, callee, args, callee_fnsign | 方法调用，及解析出的签名 | str.len() |
| StructDeclExpr | name, body | 结构体声明 | struct point { x: i32; } |
| FieldAccessExpr | base, field, field_index | 字段访问，及解析出的字段下标 | p.x |
| StructLitExpr | lit_type, body | 结构体字面量 | point { x = 1 } |
| FieldInitExpr | id, value | 字段初始化项 | x = 1 |
| PathExpr | segments | 路径 | a::b::c |
| UseExpr | path, alias | use 表达式 | use a::b |
| ExprStmt | expr | 以语句形式出现的表达式 | s.len(); |
| AssignStmt | target, value | 变量赋值 | x = 2, x += 1 |
| CondStmt | cond, then, next | 条件语句 | if (x > 0) {} else {} |
| LoopSignalStmt | signal | 循环控制信号 | break;, continue; |
| ReturnSignalStmt | value | 返回信号（return 语句） | return x; |
| ForStmt | iter, data, body | 遍历语句 | for (i in 0..5) {} |
| WhileStmt | cond, body | 循环语句 | while (x < 5) {} |
| Exprs | exprs | 逗号分隔的表达式列表 | a, b, c |

## 语义信息

每个抽象语法树节点都携带一些由**后续的 Sema 阶段**填充的信息（详见 [Sema](./Sema)）：

### 统一信息

- 语义类型 resolved_type：表达式解析出的最终类型；
- loc：节点在源代码中的行列位置；

### 部分节点额外信息

| 节点 | 额外信息 |
| - | - |
| TypeExpr | is_referred：是否为引用类型 |
| RangeExpr | iter_type：迭代器类型 |
| ArrayLitExpr | elem_type：元素类型 |
| FnExpr | fnsign：函数签名、ret_resolved_type：返回类型 |
| FnCallExpr / MethodCallExpr | callee_fnsign：解析出的被调函数/方法签名 |
| FieldAccessExpr | field_index：解析出的字段下标 |

本节只说明这些字段的存在；它们如何被填充，由 Sema 阶段完成。

## 类型兼容

抽象语法树节点通过 isAstTypeCompatible 支持层级类型判断。这使得 Parser 的模式匹配可以使用宽泛的类别匹配，同时保留具体的节点类型信息。

## 可视化输出

Xero 可以按缩进树形格式输出 Ast，带标签和颜色标注。每个节点打印自己的类型名称和子节点信息，便于调试 Parser 的输出结果。

**示例程序**

```
x: i32 = 2;
y: f32 = 3.14;

if (x < y) {
    println(x + y);
}
else {
    println(x - y);
}
```

**示例结果**

```
Program
    └── ExprStmt
        └── [expr] DeclExpr
                   └── [id] x
                   └── [bind_type] TypeExpr
                                   └── [basic_type] i32
                                   └── [isReferred] false
                   └── [value] NumConst
                               └── [value] 2
    └── ExprStmt
        └── [expr] DeclExpr
                   └── [id] y
                   └── [bind_type] TypeExpr
                                   └── [basic_type] f32
                                   └── [isReferred] false
                   └── [value] NumConst
                               └── [value] 3.14
    └── CondStmt
        └── [cond] OperExpr
                   └── [type] Lt
                   └── [lexpr] IdExpr
                               └── [name] x
                   └── [rexpr] IdExpr
                               └── [name] y
        └── [then] BlockExpr
                   └── ExprStmt
                       └── [expr] FnCallExpr
                                  └── [callee] IdExpr
                                               └── [name] println
                                  └── [args] Exprs
                                             └── OperExpr
                                                 └── [type] Plus
                                                 └── [lexpr] IdExpr
                                                             └── [name] x
                                                 └── [rexpr] IdExpr
                                                             └── [name] y
        └── [next] CondStmt
                   └── [then] BlockExpr
                              └── ExprStmt
                                  └── [expr] FnCallExpr
                                             └── [callee] IdExpr
                                                          └── [name] println
                                             └── [args] Exprs
                                                        └── OperExpr
                                                            └── [type] Minus
                                                            └── [lexpr] IdExpr
                                                                        └── [name] x
                                                            └── [rexpr] IdExpr
                                                                        └── [name] y
```
