本指南将带你完成 Xero 的构建并运行第一个程序（以 Release 模式为例）。

## 构建项目

按照 [Development](./Development) 中的步骤编译 Xero。构建完成后可执行文件位于 ``build-release/bin/xero.exe``。

## 编写第一个程序

创建一个 `.xe` 后缀的 Xero 源代码文件：

```
x: i32 = 1;
y: i32 = 2;

println(x, y, x + y);
```

## 运行

运行 Xero 时以命令行参数传入源代码文件路径：

```
./build-release/bin/xero.exe <path> [options]
```

默认使用 Xengine 解释器执行程序。可通过选项选择执行方式或输出调试信息：

- ``-t`` / ``--tok``：输出 Lexer 生成的 ``Token`` 流；
- ``-a`` / ``--ast``：输出 Parser 生成的抽象语法树；
- ``--comp`` / ``-cp``：使用编译器生成 LLVM IR；
- ``--xeng`` / ``-xe``：使用解释器执行（默认）；

## 源代码执行流程

- **Lexer 词法分析**：读取源代码文件，生成 ``Token`` 流；
- **Parser 语法分析**：消费 ``Token`` 流，构建 ``Ast``；
- **Sema 语义分析**：遍历 ``Ast``，进行编译期检查；
- **Compiler 编译器**：与 LLVM 配合生成 LLVM IR，中间文件，链接生成可执行文件；
- **Xengine 解释器**：递归遍历 `Ast` 并执行；

每个阶段都可以通过调试输出独立观察。
