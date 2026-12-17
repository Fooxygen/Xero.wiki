## 2026.2.0 Beta 1

[« 2026.1.0](./Release-Notes-2026.1.0) | [2026.2.0 Beta 2 »](./Release-Notes-2026.2.0-beta2)

> [!note]
> 查看 [Github 上的原始文档](https://github.com/Fooxygen/Xero/releases/tag/2026.2.0-beta1)

> [!caution]
> Beta 版本用于功能预览与反馈收集，可能包含未完成的功能与已知缺陷。本文档描述的语法与行为可能随后续 Beta 版本调整，请以最新版本的发行说明为准。

2026.2.0 Beta 1 是 2026.2.0 的首个 Beta 版本，发布于 **2026 年 11 月 7 日**。此次发布引入标准库、命名空间访问与结构体类型，并补全临时值的内存回收。

| 发行阶段 | 迭代序号 | 发行时间 | 归属版本 | 下载 |
| - | - | - | - | - |
| Beta | 1 | 2026 年 11 月 7 日 | 2026.2.0 | Windows x64 [(.zip)](https://github.com/Fooxygen/Xero/releases/download/2026.2.0-beta1/xero-windows-x64.zip) [(.tar.gz)](https://github.com/Fooxygen/Xero/releases/download/2026.2.0-beta1/xero-windows-x64.tar.gz) |

## 标准库

### 包与命名空间

- 项目配置文件新增 `packages` 字段，记录包的相对路径；
- 包的根目录存放包配置文件，子目录表示命名空间；
- 通过 `::` 访问包内的命名空间与模块，调用外部函数；
- `use` 语句为命名空间提供别名，使用其末段作为别名；

### xero::str

- 查找：`find_first` / `find_last` / `find_first_in` / `find_first_out` / `find_last_in` / `find_last_out`；
- 判断：`is_empty` / `has` / `has_prefix` / `has_suffix`；
- 截取：`take_prefix` / `take_suffix`；
- 修剪与分割：`trim` / `trim_start` / `trim_end` / `split` / `join`；

### xero::char

- `is_digit` / `is_alpha` / `is_upper` / `is_lower` / `is_space` / `is_punct`；

### xero::math

- `abs` / `min` / `max` / `clamp`；
- `trunc` / `floor` / `ceil` / `round` / `fract`；

## 语言

### 结构体

- 新增 `struct` 关键字与声明，仅允许在模块顶层；
- 字段按声明顺序布局，拒绝重名、未知类型与按值包含自身，允许按引用包含自身；
- 支持字段访问与结构体字面量，字面量支持嵌套，未列出的字段取零值；
- 支持结构体方法，`self` 为结构体引用且隐式存在于签名中；

### 函数

- 重载匹配按参数等级决定，不再依赖签名声明顺序；

## 内存管理

- 临时值在离开作用域时随变量一同释放；
- 变量初始化、赋值、返回与聚合元素取得独立副本，不再与源共享缓冲区；

## 修复

- 修复多段路径类型名无法解析的问题；
- 修复构造、赋值时未正确对引用变量取值的问题；
- 修复引用参数化类型规约失败的问题；
