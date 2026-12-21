<img src="https://cdn.jsdelivr.net/gh/Fooxygen/Xero@main/docs/images/brand_xero.svg" style="margin=0">

# 欢迎来到 Xero

Xero 是一门静态类型编程语言。仓库主要包含其编译器。

> [!note]
> - 关于发展方向，请参阅 [技术路线](./Roadmap)；
> - 关于各类术语，请参阅 [全文术语](./Glossary)；

> [!important]
> Wiki 所展示的语言特性与实现，将紧随 Xero 最新的未发行变更而变化，可能与你所运行的版本有不同。

## 版本规则

Xero 的版本号以日历化版本规范 `YYYY.MINOR.MICRO` 为基础，并附加通道标识。

| 通道 | 标识 | 示例 | 定义 | 最新版本 |
| - | - | - | - | - |
| Snapshot | Snapshot (`BuildDate`) | 2026.0.0 Snapshot (Jun 21 2026) | 主线即时状态，体验最新变更 | |
| Beta | Beta `BuildNumber` | 2026.0.0 Beta 0 | 功能预览反馈，阶段功能实现 | [2027.0.0 Beta 1](./Release-Notes-2027.0.0-beta1)
| RC | RC `BuildNumber` | 2026.0.0 RC 1 | 版本趋于成熟，持续提升稳定性 | [2026.2.0 RC 1](./Release-Notes-2026.2.0-rc1)
| Release | - | 2026.0.0 | 正式发行版本 | [2026.2.0](./Release-Notes-2026.2.0)

你可查看 [版本发行日志](./Release-Notes) 来获取版本动态。

## 一段 Xero 代码

**示例程序**
```
use xero::math

fn main() {
    r: i32 = 3;

    for (x in -r..=r) {
        s: i32 = r - math::abs(x);
        
        for (y in 0..s) print(' ');
        print('O');

        if (x != 0) {
            for (y in 0..(2 * r + 1 - 2 * s - 2)) print(' ');
            print('O');
        }

        print('\n');
    }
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

## 相关链接

- [GitHub 仓库](https://github.com/Fooxygen/Xero)
- [报告漏洞或请求特性](https://github.com/Fooxygen/Xero/issues)

## 许可证

Copyright (c) 2026 Fooxygen. Licensed under the [MIT License](https://github.com/Fooxygen/Xero/blob/main/LICENSE).
