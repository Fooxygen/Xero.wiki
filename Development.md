## 构建

Xero 使用 CMake 配合 MinGW-w64 作为编译工具链。

### 前置依赖

| 类别 | 技术 | 版本 |
| - | - | - |
| 开发语言 | C++ | 23 |
| 构建系统 | CMake | 3.21+ |
| 构建工具 | Ninja | 1.13.2 |
| 编译工具 | MinGW-w64 | 16.1.0 |

## 编译与启动

> 暂只提供 Visual Studio Code 环境的参考步骤。

### 编译

Debug 与 Release 使用不同的 CMake 配置：

- **Debug**：输出到 `build-debug/`；
- **Release**：输出到 `build-release/`；

使用任务 ``CMake: Build`` 编译；

使用任务 ``CMake: Clean Rebuild`` 清理并重编译；

### 启动

Release 版本使用任务 ``Run Xero`` 启动；
```json
{
    "label": "Run Xero",
    "type": "shell",
    "command": "${workspaceFolder}/build-release/bin/xero.exe",
    "args": ["example/main.xe"]
}
```

需要输出 Token 流与抽象语法树时使用 ``Run Xero with options``：
```json
{
    "label": "Run Xero with options",
    "type": "shell",
    "command": "${workspaceFolder}/build-release/bin/xero.exe",
    "args": ["example/main.xe", "--ast", "--tok"]
}
```

Debug 版本对应 ``Debug Xero`` 与 ``Debug Xero with options`` 任务，可执行文件位于 `build-debug/bin/xero.exe`。

编译后的程序输出到 `build-release/bin/xero.exe`（Release）或 `build-debug/bin/xero.exe`（Debug）。
