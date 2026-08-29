本指南将带你完成 Xero 的构建并运行第一个程序（以编译为 Release 为例）。

## 构建项目

按照 [Development](./Development) 中的步骤编译 Xero。构建完成后可执行文件位于 `build-release/bin/xero.exe`。

## 编写第一个程序

创建一个 `.xe` 后缀的 Xero 源代码文件：

```
fn main() {
    x: i32 = 1;
    y: i32 = 2;

    println(x, y, x + y);
}
```

## 运行

运行 Xero 时以命令行参数传入源代码文件路径：

```
./build-release/bin/xero.exe <path> [options]
```

程序将完整执行 `Lexer -> Parser -> Sema -> Xcompiler` 编译管线并链接生成可执行文件。可通过选项输出调试信息：

- `-t` / `--tok`：输出 Lexer 词法解析生成的 `Token` 流；
- `-a` / `--ast`：输出 Parser 语法解析生成的抽象语法树；
