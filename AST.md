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
│   ├── NegExpr          -- 一元取负（包裹一个表达式）
│   ├── NotExpr          -- 逻辑非（包裹一个表达式）
│   ├── FnCallExpr       -- 函数调用（被调函数 + 参数列表）
│   └── MethodCallExpr   -- 方法调用（目标 + 被调函数 + 参数列表）
├── Stmt                 -- 语句基类
│   ├── BlockStmt        -- 块语句，包裹一组子节点
│   ├── DeclStmt         -- 变量声明（名称 + 值 + 类型标注）
│   ├── AssignStmt       -- 变量赋值（名称 + 值）
│   └── CondStmt         -- 条件语句（条件 + 块 + 子条件）
└── ArgList              -- 参数列表容器
```

## 节点说明

| 节点类型 | 字段 | 作用 |
| - | - | - |
| Program | children: ``AstNode[]`` | Ast 根节点，继承 BlockStmt |
| BoolConst | value: ``bool`` | 布尔字面量（``true`` / ``false``） |
| NumConst | value: ``string`` | 数字字面量（如 `42`、`3.14`） |
| StringConst | value: ``string`` | 字符串字面量（如 `"hello"`） |
| IdExpr | value: ``string`` | 按名称引用变量 |
| OperExpr | ``opertype``, ``lexpr``, ``rexpr`` | 二元算术运算 |
| NegExpr | ``expr`` | 一元取负表达式 |
| NotExpr | ``expr`` | 逻辑非表达式 |
| FnCallExpr | ``callee``, ``arglist`` | 函数调用 |
| MethodCallExpr | ``target``, ``callee``, ``arglist`` | 方法调用 |
| BlockStmt | children: ``AstNode[]`` | 块语句，按顺序执行子节点 |
| DeclStmt | ``id``, ``value``, ``value_type`` | 带类型标注的变量声明 |
| AssignStmt | ``id``, ``value`` | 变量赋值 |
| CondStmt | ``cond``, ``block``, ``sub`` | 条件语句，可链接 elif / else |
| ArgList | args: ``Expr[]`` | 参数的有序列表 |

## 类型兼容

Ast 节点通过 `isAstTypeCompatible()` 支持层级类型判断。`NumConst` 类型的节点同时兼容 `Const`、`Expr` 和 `AstNode` 三个层级。这使得 Parser 的模式匹配可以使用宽泛的类别匹配，同时保留具体的节点类型信息。

## 可视化输出

Xero 可以按缩进树形格式输出 Ast，带标签和颜色标注。每个节点打印自己的类型名称和子节点信息，便于调试 Parser 的输出结果。

> [!WARNING]
> 可视化输出仍在输出结构上需要完善。
