## 2026.2.1

[« 2026.2.0](./Release-Notes-2026.2.0)

> [!note]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.2.1)

2026.2.1 是 2026.2 系列的首个补丁版本，发布于 **2026 年 12 月 27 日**。此次发布修复 `elif` 条件临时值未随分支释放导致的崩溃。

| 发行阶段 | 迭代序号 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| Release | 1 | 2026 年 12 月 27 日 | 2026.2.1 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.2.1/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.2.1/xero-windows-x64.tar.gz) |

## 修复

- 修复 `elif` 条件临时值未随分支释放导致的崩溃；
  - 原先 `elif` 条件直接挂在 `CondStmt` 链上，未执行分支的临时值也会在函数结束时释放未初始化的临时槽；
  - 现在 `elif` 改写为 `else { if ... }`，条件位于独立作用域内，临时值随分支释放；
