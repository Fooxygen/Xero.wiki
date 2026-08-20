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

默认只执行程序并输出 Runtime 结果。可通过选项输出调试信息：

- ``-t`` / ``--tok``：输出 Lexer 生成的 ``Token`` 流；
- ``-a`` / ``--ast``：输出 Parser 生成的抽象语法树；

## 源代码执行流程

分为四个独立阶段：

- **Lexer**：读取源代码文件，生成 ``Token`` 流；
- **Parser**：消费 ``Token`` 流，构建 ``Ast``；
- **Sema**：遍历 ``Ast``，进行编译期检查；
- **Runtime**：遍历 ``Ast`` 进行运行时执行；

每个阶段都可以通过调试输出独立观察。
