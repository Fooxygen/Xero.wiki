# 欢迎来到 Xero

Xero 是一门正在孵化中的静态类型编程语言，目前已具备完整的词法分析、语法分析能力，并且可以通过内置的解释器直接运行代码。

## 版本规则

Xero 的版本号遵循语义化版本规范，并附加通道标识。

| 通道 | 标识 | 示例 |
| - | - | - |
| Nightly | Nightly (构建日期) | 2026.0.0 Nightly (Jul 14 2026) |
| Beta | Beta + 迭代号 | 2026.0.0 Beta 0 |
| RC | RC + 迭代号 | 2026.0.0 RC 1 |
| Release | - | 2026.0.0 |

## 一段 Xero 代码

**示例程序**
```
x: i32 = 1;
y: i32 = -2;
z: f32 = 3.14;
s: string = "Hello";
t: string = "Xero!";

x = x + y;
z = y + z;

println(x, y, z, s, t, (s + t).len());
```
**示例结果**
```
-1 -2 1.140000 Hello Xero! 10
```

这段代码展示了 Xero 的少量特性，如变量声明与类型标注、算术运算、函数调用，以及字符串操作和方法调用。

## 相关链接

- [GitHub 仓库](https://github.com/Fooxygen/Xero)
- [报告 Bug 或提建议](https://github.com/Fooxygen/Xero/issues)

## 许可证

Copyright (c) 2026 Fooxygen. Licensed under the [MIT License](https://github.com/Fooxygen/Xero/blob/main/LICENSE).
