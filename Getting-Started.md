本指南将带你构建 Xero 工具链，并创建一个 Xero 项目。

## 编译

按照 [Development](./Development) 中的步骤构建 Xero 工具链。

## 项目结构

```
{proj}/
├── main.xe                     # 源代码
├── xero.project.toml           # 项目配置文件
└── build/                      # 构建产物
    └── {proj-profile}/
        ├── ir/
        │   └── {proj}.ll       # 中间文件
        ├── obj/
        │   └── {proj}.o        # 目标文件
        └── {proj}.exe          # 可执行程序
```

## 编写一个程序

编写以 `.xe` 为后缀的 Xero 源代码文件：

```
fn main() {
    x: i32 = 1;
    y: i32 = 2;

    println(x, y, x + y);
}
```

## 运行

以命令行参数传入项目配置文件的路径：

```
./build-{xero-profile}/bin/xero.exe <xero.project.toml>
```
