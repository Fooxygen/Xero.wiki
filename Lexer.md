词法分析 Lexer 是 Xero 工具链的第一阶段。它将源代码文本转换为 `Token` 流，供语法分析 Parser 使用。

## 工作方式

Lexer 逐字符扫描源码，将字符序列组合成有意义的 Token。每个 `Token` 记录其所在的源码位置（行号和列号），用于精确的错误报告。

## Token 类型体系

Xero 的每个 `Token` 携带三个信息：

- 类型；
- 词素；
- 源码位置；

Xero 的 `Token` 类型采用层级结构，便于灵活的模式匹配：

```
Undefined
├── Unsemantic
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
│   ├── Arrow       (->)
│   ├── FatArrow    (=>)
│   ├── Amper       (&)
│   └── ColonColon  (::)
├── Semantic
│   ├── Id
│   ├── Number
│   ├── Char
│   └── String
├── ArithOper
│   ├── Plus        (+)
│   ├── Minus       (-)
│   ├── Star        (*)
│   ├── Slash       (/)
│   ├── ModT        (%)
│   └── ModF        (%%)
├── RelationOper
│   ├── Gt          (>)
│   ├── Lt          (<)
│   ├── Ge          (>=)
│   ├── Le          (<=)
│   ├── Eq          (==)
│   └── Neq         (!=)
├── LogicalOper
│   ├── And         (&&)
│   ├── Or          (||)
│   └── Not         (!)
├── AssignOper
│   ├── Assign      (=)
│   ├── PlusAssign  (+=)
│   ├── MinusAssign (-=)
│   ├── StarAssign  (*=)
│   ├── SlashAssign (/=)
│   ├── ModTAssign  (%=)
│   └── ModFAssign  (%%=)
└── Keyword
    ├── Use         (use)
    ├── As          (as)
    ├── True        (true)
    ├── False       (false)
    ├── If          (if)
    ├── Elif        (elif)
    ├── Else        (else)
    ├── Match       (match)
    ├── In          (in)
    ├── For         (for)
    ├── While       (while)
    ├── Break       (break)
    ├── Continue    (continue)
    ├── Return      (return)
    ├── Fn          (fn)
    ├── Struct      (struct)
    ├── Enum        (enum)
    └── Const       (const)
```
