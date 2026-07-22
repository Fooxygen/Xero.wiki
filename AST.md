Ast（抽象语法树）是 Parser 输出的中间表示。它将 Xero 程序的语法结构组织成树形节点，每个节点描述一种语法构造。

## 节点继承体系

Ast 节点使用 C++ 类继承组织，基类按功能类别划分：

```
AstNode
├── Program              -- 根节点，继承自 BlockStmt
├── Expr                 -- 表达式基类
│   ├── Const            -- 常量值基类
│   │   ├── BoolConst    -- 布尔常量（true / false）
│   │   ├── NumConst     -- 数字常量（值以字符串形式存储）
│   │   └── StringConst  -- 字符串常量
│   ├── IdExpr           -- 变量引用（存储变量名）
│   ├── OperExpr         -- 二元运算（运算符 + 左/右操作数）
│   ├── RangeExpr        -- 范围表达式（起始 + 终点 + 可选步长）
│   ├── NegExpr          -- 一元取负（包裹一个表达式）
│   ├── NotExpr          -- 逻辑非（包裹一个表达式）
│   ├── PickExpr         -- 选择表达式（目标 + 下标或范围）
│   ├── FnCallExpr       -- 函数调用（被调函数 + 参数列表）
│   └── MethodCallExpr   -- 方法调用（目标 + 被调函数 + 参数列表）
├── Stmt                 -- 语句基类
│   ├── BlockStmt        -- 块语句，包裹一组子节点
│   ├── DeclStmt         -- 变量声明（名称 + 值 + 类型标注）
│   ├── AssignStmt       -- 变量赋值（目标 + 值，支持下标）
│   ├── CondStmt         -- 条件语句（条件 + 块 + 子条件）
│   └── ForStmt          -- 迭代语句（迭代变量 + 范围 + 块）
└── ArgList              -- 参数列表容器
```

## 节点说明

| 节点类型 | 字段 | 作用 | 示例 |
| - | - | - | - |
| Program | ``children`` | Ast 根节点，继承 BlockStmt |
| BoolConst | ``value`` | 布尔字面量 | ``true`` / ``false`` |
| NumConst | ``value`` | 数字字面量 | ``42``、``3.14`` |
| StringConst | ``value`` | 字符串字面量 | ``"hello"`` |
| IdExpr | ``value`` | 按名称引用变量 | ``x`` |
| OperExpr | ``opertype``, ``lexpr``, ``rexpr`` | 二元算术运算 | ``x + y`` |
| RangeExpr | ``rangetype``, ``lexpr``, ``rexpr``, ``step_`` | 范围表达式（步长可选） | ``a..s..b`` |
| NegExpr | ``expr`` | 一元取负表达式 | ``-x`` |
| NotExpr | ``expr`` | 逻辑非表达式 | ``!x`` |
| PickExpr | ``target``, ``pick`` | 下标或范围选择 | ``arr[0]``、``arr[0..2]`` |
| FnCallExpr | ``callee``, ``arglist`` | 函数调用 | ``println(x)`` |
| MethodCallExpr | ``target``, ``callee``, ``arglist`` | 方法调用 | ``str.len()`` |
| BlockStmt | ``children`` | 块语句，按顺序执行子节点 |
| DeclStmt | ``id``, ``value``, ``value_type`` | 带类型标注的变量声明 | ``x: i32 = 3`` |
| AssignStmt | ``target_``, ``value_`` | 变量赋值（支持下标） | ``x = 2``、``arr[0] = 42`` |
| CondStmt | ``cond``, ``block``, ``sub`` | 条件语句，可链接 elif / else | ``if () {} elif {} else {}`` |
| ForStmt | ``iter``, ``data``, ``block`` | 迭代语句，遍历范围对象 | ``for (x in a..b) {}`` |
| ArgList | ``args`` | 参数的有序列表 | ``a, b, c, ...`` |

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
                        └── [arglist] ArgList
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
                                  └── [arglist] ArgList
                                                └── OperExpr
                                                    └── [type] Minus
                                                    └── [lexpr] IdExpr
                                                                └── [value] x
                                                    └── [rexpr] IdExpr
                                                                └── [value] y
```
