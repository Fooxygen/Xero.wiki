Xero 以项目为编译单位。一个项目目录包含源代码、配置文件与构建产物。

## 目录树

```
{proj}/
├── main.xe                     # 源代码
├── xero.project.toml           # 项目配置文件
└── build/                      # 构建产物
    ├── debug/                  # debug 预设的产物
    │   ├── ir/
    │   │   └── {proj}.ll       # 中间文件
    │   ├── obj/
    │   │   └── {proj}.o        # 目标文件
    │   └── {proj}.exe          # 可执行程序
    └── release/                # release 预设的产物
        ├── ir/
        │   └── {proj}.ll
        ├── obj/
        │   └── {proj}.o
        └── {proj}.exe
```
