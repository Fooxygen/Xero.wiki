# Getting Started

本指南将带你完成 Xero 的构建并运行第一个程序。

## 构建项目

按照 [Development](./Development) 中的步骤编译 Xero。构建完成后可执行文件位于 `build/bin/xero.exe`。

## 编写第一个程序

创建一个 `.xe` 后缀的 Xero 源代码文件：

```
x: i32 = 1;
y: i32 = 2;

println(x, y, x + y);
```

## 运行

启动 Xero 并输入 Xero 源代码文件的路径：

```
./build/bin/xero.exe
```

程序会依次输出三部分内容：

- Lexer 生成的 ``Token`` 流；
- Parser 生成的抽象语法树；
- Runtime 执行的结果；

### 预期输出

```
Xero 2026.0.0 Nightly (...)
[lexer] output tokens
...
[parser] output ast
...
[rt][start] program
1 2 3
[rt][finish] program
```

## 源代码执行流程

分为三个独立阶段：

- **Lexer**：读取源代码文件，生成 ``Token`` 流；
- **Parser**：消费 ``Token`` 流，构建 ``Ast``；
- **Runtime**：遍历 ``Ast`` 并执行；

每个阶段都可以通过调试输出独立观察。
