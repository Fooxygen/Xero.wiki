Lexer（词法分析器）是 Xero 工具链的第一阶段。它将源代码文本转换为 `Token` 流，供 Parser（语法分析器） 使用。

## 工作方式

Lexer 逐字符扫描源码，将字符序列组合成有意义的 Token。每个 `Token` 记录其所在的源码位置（行号和列号），用于精确的错误报告。

## Token 类型体系

Xero 的每个 `Token` 携带三个信息：

- 类型；
- 词素；
- 源代码位置；

Xero 的 `Token` 类型采用层级结构，便于灵活的模式匹配：

```
Undefined
├── Unsemantic      (标点)
│   ├── Colon       (:)
│   ├── Semicolon   (;)
│   ├── LParen      (()
│   ├── RParen      ())
│   ├── LBrace      ({)
│   ├── RBrace      (})
│   ├── LBkt        ([)
│   ├── RBkt        (])
│   ├── LEBkt       ([=)
│   ├── REBkt       (=])
│   ├── Dot         (.)
│   ├── DotDot      (..)
│   ├── DotDotEq    (..=)
│   ├── Comma       (,)
│   ├── Quote       (")
│   ├── QuoteSingle (')
│   ├── Amper       (&)
│   └── Arrow       (->)
├── Semantic        (字面量)
│   ├── Id          (标识符)
│   ├── Number      (数字字面量)
│   ├── Char        (字符字面量)
│   └── String      (字符串字面量)
├── ArithOper       (算术运算符)
│   ├── Plus        (+)
│   ├── Minus       (-)
│   ├── Star        (*)
│   ├── Slash       (/)
│   ├── ModT        (%)
│   └── ModF        (%%)
├── RelationOper    (关系运算符)
│   ├── Gt          (>)
│   ├── Lt          (<)
│   ├── Ge          (>=)
│   ├── Le          (<=)
│   ├── Eq          (==)
│   └── Neq         (!=)
├── LogicalOper     (逻辑运算符)
│   ├── And         (&&)
│   ├── Or          (||)
│   └── Not         (!)
├── AssignOper      (赋值运算符)
│   ├── Assign      (=)
│   ├── PlusAssign  (+=)
│   ├── MinusAssign (-=)
│   ├── StarAssign  (*=)
│   ├── SlashAssign (/=)
│   ├── ModTAssign  (%=)
│   └── ModFAssign  (%%=)
└── Keyword         (关键字)
    ├── True        (true)
    ├── False       (false)
    ├── If          (if)
    ├── Elif        (elif)
    ├── Else        (else)
    ├── For         (for)
    ├── In          (in)
    ├── While       (while)
    ├── Break       (break)
    ├── Continue    (continue)
    ├── Return      (return)
    └── Fn          (fn)
```
