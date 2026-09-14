## 构建

Xero 使用 CMake 配合 MinGW-w64 进行编译。

### 前置依赖

| 类别 | 技术 | 版本 |
| - | - | - |
| 开发语言 | C++ | 23 |
| 构建系统 | CMake | 3.21+ |
| 构建工具 | Ninja | 1.13.2 |
| 编译工具 | MinGW-w64 | 16.1.0 |

## 编译与启动

> 暂只提供 Visual Studio Code 环境的参考步骤。

Debug 与 Release 使用不同的 CMake 配置，分别输出到 `build-debug/` 与 `build-release/`。

以下任务均以 `example/main.xe` 作为源代码文件，编译成功后自动启动生成的程序。你可以参照这些任务并仿写。

### `Debug Xero`：
```json
{
    "label": "Debug Xero",
    "type": "shell",
    "command": [
        "${workspaceFolder}/build-debug/bin/xero.exe",
        "${workspaceFolder}/example/main.xe",
        "&&",
        "${workspaceFolder}/build-debug/bin/build/main/main.exe"
    ],
    "options": {
        "cwd": "${workspaceFolder}/build-debug/bin",
        "shell": {
            "executable": "cmd.exe",
            "args": ["/d", "/c"]
        }
    }
}
```

### `Debug Xero (Token and Ast)`：

需要输出 Token 流与抽象语法树时使用

```json
{
    "label": "Debug Xero (Token and Ast)",
    "type": "shell",
    "command": [
        "${workspaceFolder}/build-debug/bin/xero.exe",
        "${workspaceFolder}/example/main.xe",
        "--tok",
        "--ast",
        "&&",
        "${workspaceFolder}/build-debug/bin/build/main/main.exe"
    ],
    "options": {
        "cwd": "${workspaceFolder}/build-debug/bin",
        "shell": {
            "executable": "cmd.exe",
            "args": ["/d", "/c"]
        }
    }
}
```

Release 版本对应 `Release Xero` 与 `Release Xero (Token and Ast)` 任务。

### 输出

可执行文件位于 `build-release/bin/xero.exe`。

编译产物输出到 `build-<config>/bin/build/main/main.exe`。
