Ast（抽象语法树）是 Parser 输出的中间表示。它将 Xero 程序的语法结构组织成树形节点，每个节点描述一种语法构造。

## 节点继承体系

Ast 节点使用 C++ 类继承组织，基类按功能类别划分：

```
AstNode
├── Program              -- 根节点，继承自 BlockStmt
├── Expr                 -- 表达式基类
│   ├── Const            -- 常量值基类
│   │   ├── BoolConst    -- 布尔常量（true / false）
│   │   ├── CharConst    -- 字符常量（单引号）
│   │   ├── NumConst     -- 数字常量
│   │   └── StringConst  -- 字符串常量
│   ├── IdExpr           -- 变量引用
│   ├── OperExpr         -- 二元运算
│   ├── PickExpr         -- 选择表达式（目标 + 下标或范围）
│   ├── RangeExpr        -- 范围表达式（起始 + 终点 + 步长）
│   ├── NegExpr          -- 一元取负
│   ├── NotExpr          -- 逻辑非
│   ├── FnCallExpr       -- 函数调用
│   ├── MethodCallExpr   -- 方法调用
│   └── ArrayExpr        -- 数组字面量 [expr, ...]
├── Stmt                 -- 语句基类
│   ├── BlockStmt        -- 块语句
│   ├── DeclStmt         -- 变量声明
│   ├── AssignStmt       -- 变量赋值（支持下标）
│   ├── CondStmt         -- 条件语句
│   └── ForStmt          -- 迭代语句
└── Exprs                -- 逗号分隔的表达式列表
```

## 节点说明

| 节点类型 | 字段 | 说明 | 示例 |
| - | - | - | - |
| Program | ``children`` | Ast 根节点，继承 BlockStmt | |
| BoolConst | ``value`` | 布尔字面量 | ``true`` |
| CharConst | ``value`` | 字符字面量 | ``'a'`` |
| NumConst | ``value`` | 数字字面量 | ``42`` ``3.14`` |
| StringConst | ``value`` | 字符串字面量 | ``"hello"`` |
| IdExpr | ``value`` | 按名称引用变量 | ``x`` |
| OperExpr | ``opertype`` ``lexpr`` ``rexpr`` | 二元运算 | ``x + y`` |
| PickExpr | ``target`` ``pick`` | 下标或范围选择 | ``arr[0]`` ``arr[0..2]`` |
| RangeExpr | ``rangetype`` ``lexpr`` ``rexpr`` ``step`` | 范围表达式 | ``0..3.2..5`` |
| NegExpr | ``expr`` | 一元取负 | ``-x`` |
| NotExpr | ``expr`` | 逻辑非 | ``!x`` |
| FnCallExpr | ``callee`` ``arglist`` | 函数调用 | ``println(x)`` |
| MethodCallExpr | ``target`` ``callee`` ``arglist`` | 方法调用 | ``str.len()`` |
| ArrayExpr | ``exprs`` | 数组字面量 | ``[1, 2, 3]`` |
| BlockStmt | ``children`` | 块语句 | |
| DeclStmt | ``id`` ``value`` ``value_type`` | 带类型标注的变量声明 | ``x: i32 = 3`` |
| AssignStmt | ``target`` ``value`` | 变量赋值（支持下标） | ``x = 2`` ``arr[0] = 42`` |
| CondStmt | ``cond`` ``block`` ``sub`` | 条件语句 | ``if (x > 0) {} else {}`` |
| ForStmt | ``iter`` ``data`` ``block`` | 迭代语句 | ``for (i in 0..5) {}`` |
| Exprs | ``args`` | 逗号分隔的表达式列表 | ``a, b, c`` |

## 类型兼容

Ast 节点通过 `isAstTypeCompatible()` 支持层级类型判断。这使得 Parser 的模式匹配可以使用宽泛的类别匹配，同时保留具体的节点类型信息。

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
    └── DeclStmt
        └── [id] IdExpr
                 └── [value] x
        └── [value] NumConst
                    └── [value] 2
        └── [type] IdExpr
                   └── [value] i32
    └── DeclStmt
        └── [id] IdExpr
                 └── [value] y
        └── [value] NumConst
                    └── [value] 3.14
        └── [type] IdExpr
                   └── [value] f32
    └── CondStmt
        └── [cond] OperExpr
                   └── [type] Lt
                   └── [lexpr] IdExpr
                               └── [value] x
                   └── [rexpr] IdExpr
                               └── [value] y
        └── [block] BlockStmt
                    └── FnCallExpr
                        └── [callee] IdExpr
                                     └── [value] println
                        └── [args] Exprs
                                   └── OperExpr
                                       └── [type] Plus
                                       └── [lexpr] IdExpr
                                                   └── [value] x
                                       └── [rexpr] IdExpr
                                                   └── [value] y
        └── [sub] CondStmt
                  └── [block] BlockStmt
                              └── FnCallExpr
                                  └── [callee] IdExpr
                                               └── [value] println
                                  └── [args] Exprs
                                             └── OperExpr
                                                 └── [type] Minus
                                                 └── [lexpr] IdExpr
                                                             └── [value] x
                                                 └── [rexpr] IdExpr
                                                             └── [value] y
```
