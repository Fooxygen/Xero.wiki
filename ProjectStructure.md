Xero 以一个项目作为一个编译单位。目录包含源代码、配置文件与构建产物。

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

## 目录解析

### `{proj}/`

| 名称 | 说明 |
| - | - |
| `main.xe` | 示例源代码 |
| `xero.project.toml` | 项目配置文件 |
| `build/` | 构建产物 |

### `{proj}/build/`

| 名称 | 说明 |
| - | - |
| `debug/` | `debug` 预设的产物 |
| `release/` | `release` 预设的产物 |

### `{proj}/build/{proj-profile}/`

| 名称 | 说明 |
| - | - |
| `ir/` | 中间文件 |
| `obj/` | 目标文件 |
| `{proj}.exe` | 可执行程序 |

### `{proj}/build/{proj-profile}/ir/`

| 名称 | 说明 |
| - | - |
| `{proj}.ll` | 中间文件 |

### `{proj}/build/{proj-profile}/obj/`

| 名称 | 说明 |
| - | - |
| `{proj}.o` | 目标文件 |
