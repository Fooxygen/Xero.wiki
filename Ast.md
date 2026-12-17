抽象语法树 Ast 是 Parser 输出的中间表示。它将 Xero 程序的语法结构组织成树形节点，每个节点描述一种语法构造。

## 节点继承体系

抽象语法树节点使用继承组织，基类按功能类别划分：

```
AstNode
├── Expr                    (表达式基类)
│   ├── Const               (字面量基类)
│   │   ├── NumConst        (数字字面量)
│   │   ├── BoolConst       (布尔字面量)
│   │   ├── CharConst       (字符字面量)
│   │   └── StringConst     (字符串字面量)
│   ├── Pattern             (模式基类)
│   │   ├── AnyPattern      (其他模式)
│   │   ├── ConstPattern    (常量模式)
│   │   └── StructPattern   (结构体模式)
│   ├── BlockExpr           (块表达式)
│   │   └── Program         (根节点表达式)
│   ├── TypeExpr            (类型表达式)
│   ├── DeclExpr            (变量与常量声明表达式)
│   ├── IdExpr              (标识符表达式)
│   ├── RefExpr             (引用表达式)
│   ├── OperExpr            (运算表达式)
│   ├── RangeExpr           (范围表达式)
│   ├── ArrayLitExpr        (数组字面量表达式)
│   ├── FnExpr              (函数表达式)
│   ├── FnCallExpr          (函数调用表达式)
│   ├── MethodCallExpr      (方法调用表达式)
│   ├── StructDeclExpr      (结构体声明表达式)
│   ├── StructLitExpr       (结构体字面量表达式)
│   ├── FieldInitExpr       (字段初始化表达式)
│   ├── FieldAccessExpr     (字段访问表达式)
│   ├── EnumDeclExpr        (枚举声明表达式)
│   ├── TupleLitExpr        (元组字面量表达式)
│   ├── MatchBranchExpr     (匹配分支表达式)
│   ├── PathExpr            (路径表达式)
│   └── UseExpr             (模块引入表达式)
├── Stmt                    (语句基类)
│   ├── ExprStmt            (表达式语句)
│   ├── AssignStmt          (赋值语句)
│   ├── CondStmt            (条件语句)
│   ├── MatchStmt           (匹配语句)
│   ├── LoopSignalStmt      (循环信号语句)
│   ├── ReturnSignalStmt    (返回信号语句)
│   ├── ForStmt             (遍历语句)
│   └── WhileStmt           (循环语句)
└── Exprs                   (逗号分隔的表达式列表)
```

## 节点说明

每个节点都带有如下的固定语义信息：

- `resolved_type`：节点解析出的最终类型；
- `loc`：节点在源代码中的行列位置；

额外语义信息将在下方给出。

### 表达式基类 Expr

#### 字面量基类 Const

##### 数字字面量 NumConst

- `value_`：原始文本；
- `resolved_value_`：解析后的数值；

##### 布尔字面量 BoolConst

- `value_`：布尔值；

##### 字符字面量 CharConst

- `codepoint_`：Unicode 码点；
- `format_`：原始文本；

##### 字符串字面量 StringConst

- `value_`：原始文本；

#### 模式基类 Pattern

##### 其他模式 AnyPattern

##### 常量模式 ConstPattern

- `value_`：常量表达式；

##### 结构体模式 StructPattern

- `lit_type_`：结构体类型；
- `fields_`：结构体字段模式列表；

#### 块表达式 BlockExpr

- `children_`：子节点列表；

##### 根节点表达式 Program

#### 类型表达式 TypeExpr

- `basic_type_`：基本类型；
- `tuple_types_`：元组元素类型列表；
- `params_`：类型参数列表；
- `is_referred_`：是否为引用类型；

#### 变量与常量声明表达式 DeclExpr

- `id_`：声明目标；
- `tuple_ids_`：元组解构的声明目标列表；
- `decl_type_`：声明类型；
- `value_`：声明初值；
- `modifier_`：变量修饰符；

#### 标识符表达式 IdExpr

- `module_const_decl_`：引用的模块常量声明；

#### 引用表达式 RefExpr

- `target_`：被引用的表达式；

#### 运算表达式 OperExpr

- `oper_type_`：运算类型；
- `lexpr_`：左操作数；
- `rexpr_`：右操作数；

#### 范围表达式 RangeExpr

- `lexpr_`：左端点；
- `rexpr_`：右端点；
- `step_`：步长；
- `is_closed_`：是否为双闭区间；
- `iter_type_`：迭代元素类型；

#### 数组字面量表达式 ArrayLitExpr

- `elems_`：元素列表；
- `elem_type_`：元素类型；

#### 函数表达式 FnExpr

- `return_type_`：返回类型；
- `params_`：形参列表；
- `body_`：函数体；
- `return_resolved_type_`：解析后的返回类型；
- `overload_`：解析后的函数重载；

#### 函数调用表达式 FnCallExpr

- `callee_`：被调函数；
- `args_`：实参列表；
- `callee_overload_`：解析后的函数重载；
- `cast_type_`：用于显式转换时的目标类型；

#### 方法调用表达式 MethodCallExpr

- `caller_`：调用方；
- `callee_`：被调方法；
- `args_`：实参列表；
- `callee_overload_`：解析后的方法重载；

#### 结构体声明表达式 StructDeclExpr

- `body_`：结构体成员；

#### 结构体字面量表达式 StructLitExpr

- `lit_type_`：结构体类型；
- `body_`：结构体字段初始化项；

#### 字段初始化表达式 FieldInitExpr

- `id_`：字段名；
- `value_`：字段值；

#### 字段访问表达式 FieldAccessExpr

- `base_`：访问对象；
- `field_`：字段名；
- `field_index_`：字段下标；

#### 枚举声明表达式 EnumDeclExpr

- `body_`：枚举成员；

#### 元组字面量表达式 TupleLitExpr

- `elems_`：元素列表；

#### 匹配分支表达式 MatchBranchExpr

- `pattern_`：分支模式；
- `body_`：分支体；

#### 路径表达式 PathExpr

- `segments_`：路径段列表；
- `resolved_target_`：解析目标；

#### 模块引入表达式 UseExpr

- `path_`：引用路径；
- `alias_`：命名空间别名；

### 语句基类 Stmt

#### 表达式语句 ExprStmt

- `expr_`：表达式；

#### 赋值语句 AssignStmt

- `target_`：赋值目标；
- `value_`：赋值结果；

#### 条件语句 CondStmt

- `cond_`：条件表达式；
- `then_`：条件成立分支；
- `next_`：后续条件分支；

#### 匹配语句 MatchStmt

- `target_`：匹配目标；
- `body_`：分支列表；

#### 循环信号语句 LoopSignalStmt

- `signal_`：`break` 或 `continue`；

#### 返回信号语句 ReturnSignalStmt

- `value_`：返回值；

#### 遍历语句 ForStmt

- `iter_`：迭代变量；
- `data_`：迭代对象；
- `body_`：循环体；

#### 循环语句 WhileStmt

- `cond_`：循环条件；
- `body_`：循环体；

### 逗号分隔的表达式列表 Exprs

- `exprs_`：表达式列表；

## 类型兼容

抽象语法树节点通过 `AstNode::IsTypeCompatible` 支持层级类型判断。这使得 Parser 的模式匹配可以使用宽泛的类别匹配，同时保留具体的节点类型信息。

## 可视化输出

Xero 可以按缩进树形格式输出 Ast，带标签和颜色标注。每个节点打印自己的类型名称和子节点信息，便于调试 Parser 的输出结果。

**示例程序**

```
fn main() {
    x: i32 = 2;
    y: f64 = 3.14;

    if (x < y) {
        println(x + y);
    }
    else {
        println(x - y);
    }
}
```

**示例结果**

```
Program
    └── FnExpr
        └── [name] main
        └── [body] BlockExpr
                   └── ExprStmt
                       └── [expr] DeclExpr
                                  └── [id] x
                                  └── [decl_type] TypeExpr
                                                  └── [basic_type] i32
                                                  └── [is_referred] false
                                  └── [value] NumConst
                                              └── [value] 2
                   └── ExprStmt
                       └── [expr] DeclExpr
                                  └── [id] y
                                  └── [decl_type] TypeExpr
                                                  └── [basic_type] f64
                                                  └── [is_referred] false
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
