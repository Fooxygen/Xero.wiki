<img src="images/brand_xero.png" style="margin=0">

# 欢迎来到 Xero

Xero 是一门正在孵化中的静态类型编程语言。工具链包含词法分析、语法分析、语义分析，并提供**编译器**与**解释器**两种执行后端。

关于项目的发展方向，请参阅 [技术路线](./Roadmap)。

> [!WARNING]
> Wiki 所展示的语言特性与实现，将尽可能紧跟着 Xero 最新未发行的变更而变更，可能与你所运行的版本有不同。

## 版本规则

Xero 的版本号遵循语义化版本规范，并附加通道标识。

| 通道 | 标识 | 示例 | 定义 |
| - | - | - | - |
| Snapshot | Snapshot (`BuildDate`) | 2026.0.0 Snapshot (Jun 21 2026) | 主线的即时状态，用于提前体验最新进展与变化 |
| Beta | Beta `BuildNumber` | 2026.0.0 Beta 0 | 功能趋于收束，重点转向稳定性与问题修正 |
| RC | RC `BuildNumber` | 2026.0.0 RC 1 | 版本趋于成熟，只进行必要的缺陷修复 |
| Release | - | 2026.0.0 | 面向所有用户的正式版本，提供完整、可靠的使用体验 |

你可查看 [版本发行日志](./Release-Notes) 来获取版本动态。

## 一段 Xero 代码

> [!NOTE]
> 可运行于 **Xero 2026.0.0 RC 1** 上。 

**示例程序**
```
fn abs(x: i32) -> i32 {
    if (x < 0) return -x;
    return x;
}

r: i32 = 3;

for (x in -r..=r) {
    s: i32 = r - abs(x);
    
    for (y in 0..s) print(' ');
    print('O');

    if (x != 0) {
        for (y in 0..(2 * r + 1 - 2 * s - 2)) print(' ');
        print('O');
    }

    print('\n');
}
```
**示例结果**
```
O     O
 O   O
  O O
   O
  O O
 O   O
O     O
```

这段代码最终在解释器里执行并输出了以 `r` 为半径的字母 `X`。

## 相关链接

- [GitHub 仓库](https://github.com/Fooxygen/Xero)
- [报告 Bug 或提建议](https://github.com/Fooxygen/Xero/issues)

## 许可证

Copyright (c) 2026 Fooxygen. Licensed under the [MIT License](https://github.com/Fooxygen/Xero/blob/main/LICENSE).
