## 2026.1.0 RC 1

[« 2026.1.0 Beta 2](./Release-Notes-2026.1.0-beta2) | [2026.1.0 »](./Release-Notes-2026.1.0)

> [!note]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.1.0-rc1)

> [!warning]
> RC 版本仅关注漏洞修复，不再引入功能变更。本文档描述的语法与行为可能与最终 Release 版本存在细微差异，请以最新版本的发行说明为准。

2026.1.0 RC 1 是 2026.1.0 的第一个候选发布版本，发布于 **2026 年 10 月 22 日**。此次发布修复了少量的漏洞。

| 发行阶段 | 迭代序号 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| RC | 1 | 2026 年 10 月 22 日 | 2026.1.0 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.1.0-rc1/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.1.0-rc1/xero-windows-x64.tar.gz) |

## 修复

- 补全作用域释放时值类型变量释放；
- 修复短路求值时 PHI 节点来源漏洞；
- 修复方法调用未与函数调用同构的漏洞；
